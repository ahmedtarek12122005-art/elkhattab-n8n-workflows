# رز الخطاب — بوت فيسبوك ماسنجر

سير عمل مستقل في n8n لبوت ماسنجر الخاص بمحل رز الخطاب: يستقبل رسائل العملاء من صفحة فيسبوك، ويرد عليهم بقائمة الأسعار أو يستقبل طلبهم.

## مخطط سير العمل

![مخطط سير العمل](diagram.png)

## ماذا يقدّم سير العمل

- يستقبل رسائل ماسنجر من صفحة رز الخطاب ويرد عليها.
- يرسل قائمة الأسعار الستة بالكيلو (بسمتي ذهبي 98، بسمتي أبيض 79، بسمتي عنبر 59، مصري حبة عريضة 24، مصري حبة رفيعة 21، مصري عادي 17 جنيهًا) مع العبوات المتاحة (5 و10 كجم وشيكارة 25 كجم) وخصم 12% لتجار الجملة.
- عند كتابة العميل طلبًا (الصنف والكمية)، يحسب الإجمالي ويطلب منه الاسم ورقم الهاتف والعنوان وطريقة الدفع والاستلام لتأكيد الطلب.
- يتجاهل رسائل الصدى (الرسائل التي أرسلها البوت نفسه) وطلبات التحقق الخاصة بفيسبوك.

## كيف يعمل — `POST /webhook/elkhattab-messenger`

1. **Messenger Webhook** يستقبل رسائل ماسنجر.
2. **Extract Message** يستخرج من الرسالة رقم المرسل ونص الرسالة، ويمرّر طلبات التحقق الخاصة بفيسبوك، ويتجاهل رسائل الصدى.
3. **Build Reply** يجهّز الرد: القائمة كاملة عند السؤال العام، أو ملخص الطلب بالإجمالي عند إرسال طلب بالصنف والكمية.
4. **Send on Messenger** يرسل الرد للعميل عبر Facebook Graph API.
5. **Respond to Webhook** يرد على فيسبوك بحالة ok.

## ما يحتاجه للتشغيل

- **n8n** يعمل على خادم بنطاق عام (HTTPS).
- **توكن صفحة فيسبوك (Page Access Token):** ضعه مكان `YOUR_FACEBOOK_PAGE_ACCESS_TOKEN` في عقدة Send on Messenger.
- **اشتراك الويبهوك في تطبيق فيسبوك:** فعّل الاشتراك على هذا الويبهوك من إعدادات التطبيق، مع التحقق من التوكن.

## ملاحظات مهمة

- **هذا الملف نسخة من 21 نوفمبر 2026، وعقدة الإرسال فيه غير مكتملة:** عقدة Send on Messenger تحتوي على مكان مؤقت للتوكن ولا تتضمن جسم الرسالة (jsonBody) — يجب إضافة توكن صفحة حقيقي وجسم يتضمن المستلم ونص الرسالة قبل التشغيل، وإلا لن يتم الإرسال.
- النسخة العاملة على الخادم (المعرّف `3FkxDNW1YoUZmSOx`) تتضمن أيضًا نقطة تحقق GET لفيسبوك — هذه النسخة POST فقط، فعند استخدامها وحدها أضف نقطة التحقق.
- الردود المباشرة على ماسنجر تعمل حاليًا عبر ManyChat، لا عبر سير العمل هذا — سير العمل هذا هو النسخة الخاصة بـ n8n من بوت الماسنجر.
- الأسعار في سير العمل استرشادية، مثل باقي النظام.
- سير العمل مصدَّر وهو متوقف (`active: false`) — بعد الاستيراد واستكمال عقدة الإرسال، فعّله من محرر n8n.

## الاستيراد

من محرر n8n: Workflows ← Import from File ← اختر `workflow.json`، ثم أكمل عقدة Send on Messenger بالتوكن وجسم الرسالة، وفعّل سير العمل.

---

# ElKhattab Rice — Facebook Messenger Bot

A standalone n8n workflow for the ElKhattab Rice shop's Messenger bot: it receives customer messages from the Facebook page and replies with the price list or takes their order.

## Workflow Diagram

![Workflow diagram](diagram.png)

## What This Workflow Does

- Receives Messenger messages from the ElKhattab Rice page and replies to them.
- Sends the six-item price list per kg (Golden Basmati 98, White Basmati 79, Amber Basmati 59, Egyptian wide grain 24, Egyptian thin grain 21, Egyptian regular 17 EGP) with the available packs (5 and 10 kg, and 25 kg sacks) and the 12% wholesale discount.
- When a customer writes an order (item and quantity), it calculates the total and asks for the name, phone number, address, payment method, and pickup method to confirm the order.
- Ignores echo messages (messages the bot itself sent) and Facebook verification requests.

## How It Works — `POST /webhook/elkhattab-messenger`

1. **Messenger Webhook** receives Messenger messages.
2. **Extract Message** extracts the sender ID and message text from the message, passes Facebook verification requests, and ignores echo messages.
3. **Build Reply** prepares the reply: the full list for a general question, or an order summary with the total when an order with item and quantity is sent.
4. **Send on Messenger** sends the reply to the customer through the Facebook Graph API.
5. **Respond to Webhook** replies to Facebook with an ok status.

## Requirements

- **n8n** running on a server with a public domain (HTTPS).
- **Facebook Page Access Token:** put it in place of `YOUR_FACEBOOK_PAGE_ACCESS_TOKEN` in the Send on Messenger node.
- **Webhook subscription in the Facebook app:** enable the subscription on this webhook from the app settings, with token verification.

## Important Notes

- **This file is a copy from 21 November 2026, and its send node is incomplete:** the Send on Messenger node contains a placeholder token and no message body (jsonBody) — add a real page token and a body containing the recipient and the message text before running, otherwise sending will not happen.
- The version running on the server (ID `3FkxDNW1YoUZmSOx`) also includes a GET verification endpoint for Facebook — this copy is POST only, so if you use it alone, add the verification endpoint.
- Live Messenger replies currently run through ManyChat, not through this workflow — this workflow is the n8n version of the Messenger bot.
- Prices in the workflow are indicative, like the rest of the system.
- The workflow is exported while inactive (`active: false`) — after importing and completing the send node, activate it from the n8n editor.

## Import

In the n8n editor: Workflows ← Import from File ← choose `workflow.json`, then complete the Send on Messenger node with the token and message body, and activate the workflow.
