# رز الخطاب — الطلبات وقائمة الأسعار

سير عمل في n8n يقدّم خدمتين لرز الخطاب على شكل ويبهوكات عامة: استقبال الطلبات من الموقع أو أي نظام آخر، وعرض قائمة أسعار الأرز لحظيًا.

## مخطط سير العمل

![مخطط سير العمل](diagram.png)

## ماذا يقدّم سير العمل

- يستقبل الطلبات (الصنف والكمية وبيانات العميل) ويحسب الإجمالي، ويخصم 12% تلقائيًا عند التعامل مع تاجر جملة، ويصدر رقم طلب بصيغة `ELK-YYYYMMDD-XXXX`.
- يسجّل كل طلب في Google Sheets في تبويب "الطلبات"، ويرسل إشعارًا فوريًا لصاحب المحل على تيليجرام بجميع تفاصيل الطلب.
- يرد على من يطلب قائمة الأسعار بالأصناف الستة كاملة (بسمتي ذهبي 98، بسمتي أبيض 79، بسمتي عنبر 59، مصري حبة عريضة 24، مصري حبة رفيعة 21، مصري عادي 17 جنيهًا للكيلو)، مع العبوات المتاحة (5 و10 كجم وشيكارة 25 كجم) ونسبة خصم التجار ورابط الموقع.
- يربط كل صنف مصري بكود المخزون الخاص به (حبة عريضة RICE-001، حبة رفيعة RICE-002، عادي RICE-006) واتجاه الحركة (خارج) لتتبع المخزون.

## كيف يعمل

### استقبال طلب — `POST /webhook/elkhattab-order`

1. **Order Webhook** يستقبل الطلب (الأصناف والكميات واسم العميل والهاتف ونوع العميل ومصدر الطلب).
2. **Build Order** يحسب كل سطر (الكمية × سعر الكيلو)، والمجموع الفرعي، وخصم التاجر 12% عند التعامل مع تاجر، والإجمالي، ورقم الطلب، ورسالة عربية بملخص الطلب.
3. **Respond Order** يرد على مرسل الطلب برقم الطلب والإجمالي.
4. بالتوازي: **Log Order to Sheet** يسجّل الطلب في تبويب "الطلبات" في الشيت، و**Notify Telegram** يرسل رسالة لصاحب المحل على تيليجرام بتفاصيل الطلب.

### قائمة الأسعار — `GET /webhook/elkhattab-menu`

1. **Menu Webhook** يستقبل الطلب.
2. **Build Menu** يعيد قائمة الأسعار الستة مع صور الأصناف والعبوات وخصم التجار ورابط الموقع، مع ملاحظة أن الأسعار استرشادية.
3. **Respond Menu** يرد بالقائمة بصيغة JSON.

سير عمل النظام الموحد الخاص بالبوت يقرأ الأسعار من هذا الويبهوك لحظيًا، فأي تعديل هنا يظهر فورًا في ردود البوت.

## ما يحتاجه للتشغيل

- **n8n** يعمل على خادم بنطاق عام (HTTPS).
- **حساب Google Sheets:** اربط بيانات اعتماد Google Sheets، وضع معرّف الشيت مكان `YOUR_GOOGLE_SHEET_ID` في عقدة Log Order to Sheet (التبويب المستخدم: "الطلبات").
- **توكن بوت تيليجرام:** ضعه مكان `YOUR_TELEGRAM_BOT_TOKEN` في عقدة Notify Telegram.
- **رقم محادثة تيليجرام الخاص بصاحب المحل:** ضعه مكان `YOUR_TELEGRAM_CHAT_ID` في عقدة Notify Telegram لتصل إليه إشعارات الطلبات.

## ملاحظات

- الأسعار في سير العمل استرشادية، وليست أسعار المحل النهائية — عند تغيير الأسعار، عدّلها في عقدتي Build Order وBuild Menu معًا.
- هذا الملف مصدَّر من سير العمل العامل على الخادم (المعرّف `KJml74h21Stsphk9`)، نسخة 22 نوفمبر 2026، وجميع الأسرار فيه مستبدلة بأماكن مؤقتة — يجب تعبئتها قبل التشغيل.
- سير العمل مصدَّر وهو متوقف (`active: false`) — بعد الاستيراد وتعبئة البيانات، فعّله من محرر n8n.
- عند عدم ضبط بيانات اعتماد Google Sheets، ستكتمل الطلبات وتُرسل لصاحب المحل بشكل طبيعي، لكنها لن تُسجَّل في الشيت.

## الاستيراد

من محرر n8n: Workflows ← Import from File ← اختر `workflow.json`، ثم استبدل كل قيمة تبدأ بـ `YOUR_` بالقيم الحقيقية الخاصة بك، وفعّل سير العمل.

---

# ElKhattab Rice — Orders and Price List

An n8n workflow that provides two public webhook services for ElKhattab Rice: receiving orders from the website or any other system, and showing the live rice price list.

## Workflow Diagram

![Workflow diagram](diagram.png)

## What This Workflow Does

- Receives orders (items, quantities, and customer details), calculates the total, applies a 12% discount automatically for wholesale traders, and issues an order number in the format `ELK-YYYYMMDD-XXXX`.
- Records every order in Google Sheets in the "الطلبات" (Orders) tab, and sends an instant notification to the shop owner on Telegram with all order details.
- Replies to anyone who asks for the price list with all six items (Golden Basmati 98, White Basmati 79, Amber Basmati 59, Egyptian wide grain 24, Egyptian thin grain 21, Egyptian regular 17 EGP per kg), the available packs (5 and 10 kg, and 25 kg sacks), the wholesale discount rate, and the website link.
- Links each Egyptian item to its inventory code (wide grain RICE-001, thin grain RICE-002, regular RICE-006) and the movement direction (out) for inventory tracking.

## How It Works

### Receiving an order — `POST /webhook/elkhattab-order`

1. **Order Webhook** receives the order (items, quantities, customer name, phone, customer type, and order source).
2. **Build Order** calculates each line (quantity × price per kg), the subtotal, the 12% wholesale discount when the customer is a trader, the total, the order number, and an Arabic order summary message.
3. **Respond Order** replies to the sender with the order number and the total.
4. In parallel: **Log Order to Sheet** records the order in the "الطلبات" (Orders) tab of the sheet, and **Notify Telegram** sends a message to the shop owner on Telegram with the order details.

### Price list — `GET /webhook/elkhattab-menu`

1. **Menu Webhook** receives the request.
2. **Build Menu** returns the six prices with item photos, pack sizes, the wholesale discount, and the website link, noting that prices are indicative.
3. **Respond Menu** replies with the list as JSON.

The bot's unified system workflow reads prices from this webhook live, so any change here appears immediately in the bot's replies.

## Requirements

- **n8n** running on a server with a public domain (HTTPS).
- **Google Sheets account:** connect Google Sheets credentials, and put the sheet ID in place of `YOUR_GOOGLE_SHEET_ID` in the Log Order to Sheet node (tab used: "الطلبات").
- **Telegram bot token:** put it in place of `YOUR_TELEGRAM_BOT_TOKEN` in the Notify Telegram node.
- **The shop owner's Telegram chat ID:** put it in place of `YOUR_TELEGRAM_CHAT_ID` in the Notify Telegram node so order notifications reach him.

## Notes

- Prices in the workflow are indicative, not the shop's final prices — when prices change, update them in both the Build Order and Build Menu nodes.
- This file is exported from the workflow running on the server (ID `KJml74h21Stsphk9`), version of 22 November 2026, and all secrets in it are replaced with placeholders — fill them in before running.
- The workflow is exported while inactive (`active: false`) — after importing and filling in the data, activate it from the n8n editor.
- If the Google Sheets credentials are not configured, orders will still complete and be sent to the shop owner normally, but they will not be recorded in the sheet.

## Import

In the n8n editor: Workflows ← Import from File ← choose `workflow.json`, then replace every value starting with `YOUR_` with your real values, and activate the workflow.
