# رز الخطاب — النظام الموحد

سير عمل واحد في n8n يشغّل بوت خدمة العملاء الخاص بمحل رز الخطاب على تيليجرام وفيسبوك ماسنجر معًا، ويستقبل الطلبات ويسجّلها ويُشعر صاحب المحل بها لحظيًا.

## مخطط سير العمل

![مخطط سير العمل](diagram.png)

## ماذا يقدّم سير العمل

- يستقبل رسائل العملاء من تيليجرام وماسنجر في مكان واحد، ويوحّد صيغتها، ويرد على القناة نفسها التي وصلت منها الرسالة.
- يجيب عن كل سؤال على حدة: السعر عند السؤال عن السعر، والعنوان عند السؤال عن العنوان — لا رسالة واحدة ثابتة لكل شيء.
- تُقرأ قائمة الأسعار لحظيًا من سير عمل الأسعار، فالبوت لا يخترع سعرًا ولا عرضًا.
- يستقبل الطلب كاملًا (الصنف والكمية والاسم ورقم الهاتف والعنوان التفصيلي)، ويؤكده مع العميل قبل التسجيل، ثم يسجّله في Google Sheets ويرسل إشعارًا فوريًا لصاحب المحل على تيليجرام.
- يتضمن وكيل ذكاء اصطناعي (Gemini) يرد باللهجة المصرية أو الإنجليزية وفقًا للغة العميل، ويفهم الأخطاء الإملائية والكلام المختلط، ويتذكر آخر 6 رسائل مع كل عميل. وعندما يكون العميل مستاءً أو يشتكي من طلب متأخر أو خاطئ، يعتذر أولًا، ويأخذ رقمه وتفاصيل الطلب، ويؤكد له أن المشرف سيتابع الأمر فورًا.
- عند فشل الذكاء الاصطناعي لأي سبب، يرد سير العمل بالرد القاعدي المحدد للسؤال — دون إرسال القائمة كاملة أو رد عام.

## كيف يعمل

1. **الاستقبال:** عقدة Telegram Trigger تستقبل تحديثات تيليجرام من الويبهوك `elkhattab-unified`، وعقدتا Messenger Webhook (GET للتحقق من الويبهوك، وPOST لاستقبال الرسائل) تستقبلان رسائل ماسنجر من `elkhattab-messenger-unified`. عقدة Verify Messenger تتحقق من توكن التحقق قبل الرد على طلبات التحقق.
2. **التوحيد:** عقدة Normalize تحوّل رسالة تيليجرام أو ماسنجر إلى صيغة واحدة (المنصة، واسم العميل، ونص الرسالة، ورقم المحادثة)، وتتجاهل رسائل البوت نفسه والرسائل الفارغة ورسائل الصدى الخاصة بماسنجر. عقدة Valid Message? تمرّر الرسائل الصحيحة فقط.
3. **الأسعار:** عقدة Get Menu تجلب قائمة الأسعار لحظيًا من سير عمل الطلبات والأسعار.
4. **الرد:** عقدة Build Reply تحتوي على محرك قواعد يجيب عن الأسئلة المباشرة أولًا (الأسعار، والطلبات، وصنف معين، ومجموعة البسمتي أو المصري، والموقع، والصور)، ثم يقرر: هل الرد القاعدي كافٍ، أم أن السؤال يحتاج وكيل الذكاء الاصطناعي.
5. **الطلبات:** عند وصول طلب، تحوّله عقدة Is Booking? إلى عقدة Log Order to Sheet التي تسجّل الطلب في تبويب Orders في الشيت، وعقدة Notify Telegram التي ترسل تفاصيل الطلب لصاحب المحل على تيليجرام.
6. **الذكاء الاصطناعي:** عند حاجة السؤال إلى رد حر، تحوّله عقدة Needs AI? إلى عقدة Ask AI التي تتواصل مع Gemini 2.5 Flash، وتنقّح عقدة Format AI Reply الرد، وعند غياب رد من الذكاء الاصطناعي تستخدم الرد القاعدي الخاص بالسؤال نفسه.
7. **الذاكرة:** عقدة Save Memory تحفظ آخر 6 تبادلات مع كل عميل في البيانات الثابتة الخاصة بسير العمل.
8. **الإرسال:** عقدة Is Telegram? توجّه الرد إلى عقدة Send Telegram Reply (تيليجرام) أو Send on Messenger (ماسنجر)، ثم تغلق عقدتا الرد على الويبهوك التنفيذ.

## ما يحتاجه للتشغيل

- **n8n** يعمل على خادم بنطاق عام (HTTPS) مع ضبط المتغير `WEBHOOK_URL` على النطاق.
- **توكن بوت تيليجرام:** ضع التوكن مكان `YOUR_TELEGRAM_BOT_TOKEN`، واضبط الويبهوك الخاص بالبوت على `https://YOUR_DOMAIN/webhook/elkhattab-unified`.
- **مفتاح Gemini API:** ضعه مكان `YOUR_GEMINI_API_KEY` في عقدة Ask AI.
- **توكن التحقق الخاص بماسنجر:** ضعه مكان `YOUR_MESSENGER_VERIFY_TOKEN` في عقدة Verify Messenger، واشترك في الويبهوك من تطبيق فيسبوك.
- **توكن صفحة فيسبوك (Page Access Token):** ضعه مكان `YOUR_FACEBOOK_PAGE_ACCESS_TOKEN` في عقدة Send on Messenger — بدونه لن تصل الردود على ماسنجر.
- **حساب Google Sheets:** اربط بيانات اعتماد Google Sheets، وضع معرّف الشيت مكان `YOUR_GOOGLE_SHEET_ID` في عقدة Log Order to Sheet (التبويب المستخدم: Orders).
- **رقم محادثة تيليجرام الخاص بصاحب المحل:** ضعه مكان `YOUR_TELEGRAM_CHAT_ID` في عقدة Notify Telegram لتصل إليه إشعارات الطلبات.
- **سير عمل الطلبات والأسعار:** يجب أن يعمل على الخادم نفسه، لأن عقدة Get Menu تقرأ الأسعار منه.

## ملاحظات

- الأسعار في النظام استرشادية (98/79/59 للبسمتي، 24/21/17 للمصري، بالجنيه للكيلو)، ويُحسب خصم 12% للتجار تلقائيًا في سير عمل الطلبات.
- هذا الملف مصدَّر من سير العمل العامل على الخادم (المعرّف `UN1fiedElkhattab01`)، نسخة 28 نوفمبر 2026، وجميع الأسرار فيه مستبدلة بأماكن مؤقتة — يجب تعبئتها قبل التشغيل.
- سير العمل مصدَّر وهو متوقف (`active: false`) — بعد الاستيراد وتعبئة البيانات، فعّله من محرر n8n.
- عند عدم ضبط بيانات اعتماد Google Sheets أو توكن صفحة فيسبوك، سيكمل سير العمل عمله في الرد على العملاء، لكن تسجيل الطلبات في الشيت أو الرد على ماسنجر لن يتم — وستجد الخطأ في تنفيذ سير العمل.

## الاستيراد

من محرر n8n: Workflows ← Import from File ← اختر `workflow.json`، ثم استبدل كل قيمة تبدأ بـ `YOUR_` بالقيم الحقيقية الخاصة بك، وفعّل سير العمل.

---

# ElKhattab Rice — The Unified System

A single n8n workflow that runs the ElKhattab Rice shop's customer-service bot on Telegram and Facebook Messenger together, receives orders, records them, and notifies the shop owner instantly.

## Workflow Diagram

![Workflow diagram](diagram.png)

## What This Workflow Does

- Receives customer messages from Telegram and Messenger in one place, normalizes them into a single format, and replies on the same channel the message came from.
- Answers each question on its own: the price when asked about the price, the address when asked about the address — no single fixed message for everything.
- The price list is read live from the pricing workflow, so the bot never invents a price or an offer.
- Receives the complete order (item, quantity, name, phone number, and detailed address), confirms it with the customer before recording, then records it in Google Sheets and sends an instant notification to the shop owner on Telegram.
- Includes an AI agent (Gemini) that replies in Egyptian dialect or English according to the customer's language, understands spelling mistakes and mixed language, and remembers each customer's last 6 messages. When a customer is upset or complains about a late or wrong order, it apologizes first, takes their number and the order details, and assures them that a supervisor will follow up immediately.
- If the AI fails for any reason, the workflow replies with the rule-based answer specific to the question — without sending the full list or a generic reply.

## How It Works

1. **Receiving:** the Telegram Trigger node receives Telegram updates from the `elkhattab-unified` webhook, and the Messenger Webhook nodes (GET for webhook verification, POST for receiving messages) receive Messenger messages from `elkhattab-messenger-unified`. The Verify Messenger node checks the verify token before answering verification requests.
2. **Normalization:** the Normalize node converts a Telegram or Messenger message into one format (platform, customer name, message text, chat ID), and ignores the bot's own messages, empty messages, and Messenger echo messages. The Valid Message? node passes only valid messages.
3. **Prices:** the Get Menu node fetches the price list live from the orders and pricing workflow.
4. **Reply:** the Build Reply node contains a rules engine that answers direct questions first (prices, orders, a specific item, the Basmati or Egyptian groups, location, photos), then decides whether the rule-based reply is enough or the question needs the AI agent.
5. **Orders:** when a message is an order, the Is Booking? node routes it to Log Order to Sheet, which records the order in the Orders tab of the sheet, and Notify Telegram, which sends the order details to the shop owner on Telegram.
6. **AI:** when a question needs a free-form reply, the Needs AI? node routes it to Ask AI, which calls Gemini 2.5 Flash, and Format AI Reply cleans the reply; if there is no reply from the AI, it uses the rule-based reply for that same question.
7. **Memory:** the Save Memory node saves the last 6 exchanges with each customer in the workflow's static data.
8. **Sending:** the Is Telegram? node routes the reply to Send Telegram Reply (Telegram) or Send on Messenger (Messenger), and then the webhook response nodes close the execution.

## Requirements

- **n8n** running on a server with a public domain (HTTPS), with the `WEBHOOK_URL` variable set to the domain.
- **Telegram bot token:** put the token in place of `YOUR_TELEGRAM_BOT_TOKEN`, and set the bot webhook to `https://YOUR_DOMAIN/webhook/elkhattab-unified`.
- **Gemini API key:** put it in place of `YOUR_GEMINI_API_KEY` in the Ask AI node.
- **Messenger verify token:** put it in place of `YOUR_MESSENGER_VERIFY_TOKEN` in the Verify Messenger node, and subscribe to the webhook from the Facebook app.
- **Facebook Page Access Token:** put it in place of `YOUR_FACEBOOK_PAGE_ACCESS_TOKEN` in the Send on Messenger node — without it, Messenger replies will not be delivered.
- **Google Sheets account:** connect Google Sheets credentials, and put the sheet ID in place of `YOUR_GOOGLE_SHEET_ID` in the Log Order to Sheet node (tab used: Orders).
- **The shop owner's Telegram chat ID:** put it in place of `YOUR_TELEGRAM_CHAT_ID` in the Notify Telegram node so order notifications reach him.
- **The orders and pricing workflow:** it must run on the same server, because the Get Menu node reads prices from it.

## Notes

- Prices in the system are indicative (98/79/59 for Basmati, 24/21/17 for Egyptian, EGP per kg), and the 12% wholesale discount is calculated automatically in the orders workflow.
- This file is exported from the workflow running on the server (ID `UN1fiedElkhattab01`), version of 28 November 2026, and all secrets in it are replaced with placeholders — fill them in before running.
- The workflow is exported while inactive (`active: false`) — after importing and filling in the data, activate it from the n8n editor.
- If the Google Sheets credentials or the Facebook Page token are not configured, the workflow will keep answering customers, but order logging to the sheet or Messenger replies will not happen — you will find the error in the workflow execution.

## Import

In the n8n editor: Workflows ← Import from File ← choose `workflow.json`, then replace every value starting with `YOUR_` with your real values, and activate the workflow.
