# سير عمل رز الخطاب — n8n

أربعة سير عمل في n8n تعمل معًا كمنظومة أتمتة متكاملة لمحل رز الخطاب (محل جملة أرز في المقطم، القاهرة): بوت خدمة عملاء يرد على تيليجرام وفيسبوك ماسنجر، ونظام طلبات وأسعار ومخزون مرتبط به.

هذه السير مصدَّرة من النظام العامل على الخادم، وجميع الأسرار فيها مستبدلة بأماكن مؤقتة — يجب تعبئتها بالقيم الخاصة بك قبل التشغيل (التفاصيل أدناه).

## سير العمل

| سير العمل | العقد | ماذا يقدّم | الملفات |
|---|---|---|---|
| [النظام الموحد](workflows/elkhattab-unified) | 22 | بوت خدمة عملاء على تيليجرام وماسنجر معًا: يجيب عن كل سؤال على حدة، ويستقبل الطلبات ويسجّلها في Google Sheets، ويُشعر صاحب المحل لحظيًا. يتضمن وكيل ذكاء اصطناعي (Gemini) يرد باللهجة المصرية أو الإنجليزية وفقًا للغة العميل، ويتذكر آخر 6 رسائل مع كل عميل. | [workflow.json](workflows/elkhattab-unified/workflow.json) · [README](workflows/elkhattab-unified/README.md) |
| [الطلبات وقائمة الأسعار](workflows/elkhattab-orders-menu) | 8 | واجهتا ويبهوك: استقبال الطلبات من الموقع أو أي نظام آخر (حساب الإجمالي، وخصم 12% للتجار، ورقم الطلب، والتسجيل في الشيت، وإشعار تيليجرام)، وقائمة أسعار لحظية بالأصناف الستة. | [workflow.json](workflows/elkhattab-orders-menu/workflow.json) · [README](workflows/elkhattab-orders-menu/README.md) |
| [المخزون والداخل والخارج](workflows/elkhattab-stock) | 3 | يحسب حركة المخزون: أدخل كود الصنف والكمية والاتجاه (داخل/خارج)، فيعيد الرصيد قبل الحركة وبعدها، وقيمة المخزون، والصف الجاهز للتسجيل. | [workflow.json](workflows/elkhattab-stock/workflow.json) · [README](workflows/elkhattab-stock/README.md) |
| [بوت فيسبوك ماسنجر](workflows/elkhattab-messenger) | 5 | النسخة المستقلة في n8n من بوت الماسنجر: استقبال رسائل الصفحة والرد بقائمة الأسعار أو ملخص الطلب. | [workflow.json](workflows/elkhattab-messenger/workflow.json) · [README](workflows/elkhattab-messenger/README.md) |

لكل سير عمل ملف README خاص يشرح خطواته بالتفصيل وما يحتاجه للتشغيل — اقرأه قبل الاستيراد.

## متطلبات التشغيل

- **n8n ‏2.x** يعمل على خادم بنطاق عام (HTTPS)، مع ضبط المتغير `WEBHOOK_URL` على النطاق.
- **توكن بوت تيليجرام** — ضعه مكان `YOUR_TELEGRAM_BOT_TOKEN`، واضبط ويبهوك البوت على `https://YOUR_DOMAIN/webhook/elkhattab-unified`.
- **مفتاح Gemini API** — ضعه مكان `YOUR_GEMINI_API_KEY` في عقدة Ask AI في النظام الموحد.
- **حساب Google Sheets** — اربط بيانات اعتماد Google Sheets، وضع معرّف الشيت مكان `YOUR_GOOGLE_SHEET_ID`.
- **توكن صفحة فيسبوك (Page Access Token)** — ضعه مكان `YOUR_FACEBOOK_PAGE_ACCESS_TOKEN` في عقدة الرد على ماسنجر.
- **توكن التحقق الخاص بماسنجر** — ضعه مكان `YOUR_MESSENGER_VERIFY_TOKEN`.
- **رقم محادثة تيليجرام الخاص بصاحب المحل** — ضعه مكان `YOUR_TELEGRAM_CHAT_ID` لتصل إليه إشعارات الطلبات.

سير عمل المخزون لا يحتاج أي بيانات اعتماد — فهو لا يتصل بأي خدمة خارجية.

## الاستيراد

1. من محرر n8n: Workflows ← Import from File ← اختر ملف `workflow.json` الخاص بسير العمل.
2. استبدل كل قيمة تبدأ بـ `YOUR_` بالقيم الحقيقية الخاصة بك (التوكنات والمفاتيح ومعرّف الشيت ورقم المحادثة).
3. فعّل سير العمل من محرر n8n — جميع الملفات مصدَّرة وهي متوقفة (`active: false`)، فالاستيراد وحده لا يشغّل أي شيء.
4. النظام الموحد يقرأ الأسعار لحظيًا من سير عمل الطلبات والأسعار، لذا يجب أن يعمل الاثنان على الخادم نفسه.

## ملاحظات

- الأسعار في النظام استرشادية (بسمتي ذهبي 98، بسمتي أبيض 79، بسمتي عنبر 59، مصري حبة عريضة 24، مصري حبة رفيعة 21، مصري عادي 17 جنيهًا للكيلو)، والخصم 12% للتجار — عند تغيير الأسعار، عدّلها في سير عمل الطلبات، وسيطبّق البوت التعديل فورًا.
- سير عمل المخزون يحسب الحركة ويعيد الصف الجاهز فقط — ولا يكتب في الشيت بنفسه. وجدول المخزون داخله نسخة ثابتة، يجب تحديثها من الشيت الحقيقي قبل الاعتماد عليها.
- سير عمل الماسنجر نسخة من 21 نوفمبر 2026، وعقدة الإرسال فيه غير مكتملة (لا تتضمن جسم الرسالة) — يجب إضافة التوكن وجسم يتضمن المستلم ونص الرسالة قبل التشغيل، والتفاصيل في ملف README الخاص به. الردود المباشرة على ماسنجر تعمل حاليًا عبر ManyChat، لا عبر سير العمل هذا.
- الملفات مصدَّرة من نسخ نوفمبر 2026 — عند تعديل أي شيء على الخادم بعد التصدير، صدّر نسخة جديدة وحدّث المستودع.

## التواصل

- صاحب المشروع: طارق أحمد محمد إسماعيل — [بروفايل GitHub](https://github.com/ahmedtarek12122005-art) · [لينكدإن](https://www.linkedin.com/in/tarek-ahmed-0822a9300) · واتساب: ‎+20 109 674 1376

---

# ElKhattab Rice Workflows — n8n

Four n8n workflows that work together as a complete automation system for ElKhattab Rice (a wholesale rice shop in El Mokattam, Cairo): a customer-service bot that replies on Telegram and Facebook Messenger, plus a connected orders, pricing, and inventory system.

These workflows are exported from the live system running on the server, and all secrets in them are replaced with placeholders — fill them in with your own values before running (details below).

## The Workflows

| Workflow | Nodes | What it does | Files |
|---|---|---|---|
| [The Unified System](workflows/elkhattab-unified) | 22 | Customer-service bot on Telegram and Messenger together: answers each question on its own, receives orders and records them in Google Sheets, and notifies the shop owner instantly. Includes an AI agent (Gemini) that replies in Egyptian dialect or English according to the customer's language, and remembers each customer's last 6 messages. | [workflow.json](workflows/elkhattab-unified/workflow.json) · [README](workflows/elkhattab-unified/README.md) |
| [Orders and Price List](workflows/elkhattab-orders-menu) | 8 | Two webhooks: receiving orders from the website or any other system (total calculation, 12% wholesale discount, order number, sheet logging, and a Telegram notification), and a live price list of the six items. | [workflow.json](workflows/elkhattab-orders-menu/workflow.json) · [README](workflows/elkhattab-orders-menu/README.md) |
| [Inventory In and Out](workflows/elkhattab-stock) | 3 | Calculates inventory movements: enter the item code, quantity, and direction (in/out), and it returns the balance before and after the movement, the inventory value, and the row ready for logging. | [workflow.json](workflows/elkhattab-stock/workflow.json) · [README](workflows/elkhattab-stock/README.md) |
| [Facebook Messenger Bot](workflows/elkhattab-messenger) | 5 | The standalone n8n version of the Messenger bot: receives page messages and replies with the price list or an order summary. | [workflow.json](workflows/elkhattab-messenger/workflow.json) · [README](workflows/elkhattab-messenger/README.md) |

Each workflow has its own README explaining its steps in detail and what it needs to run — read it before importing.

## Requirements

- **n8n 2.x** running on a server with a public domain (HTTPS), with the `WEBHOOK_URL` variable set to the domain.
- **Telegram bot token** — put it in place of `YOUR_TELEGRAM_BOT_TOKEN`, and set the bot webhook to `https://YOUR_DOMAIN/webhook/elkhattab-unified`.
- **Gemini API key** — put it in place of `YOUR_GEMINI_API_KEY` in the Ask AI node of the unified system.
- **Google Sheets account** — connect Google Sheets credentials, and put the sheet ID in place of `YOUR_GOOGLE_SHEET_ID`.
- **Facebook Page Access Token** — put it in place of `YOUR_FACEBOOK_PAGE_ACCESS_TOKEN` in the Messenger reply node.
- **Messenger verify token** — put it in place of `YOUR_MESSENGER_VERIFY_TOKEN`.
- **The shop owner's Telegram chat ID** — put it in place of `YOUR_TELEGRAM_CHAT_ID` so order notifications reach him.

The inventory workflow needs no credentials — it does not connect to any external service.

## Import

1. In the n8n editor: Workflows ← Import from File ← choose the workflow's `workflow.json` file.
2. Replace every value starting with `YOUR_` with your real values (tokens, keys, sheet ID, chat ID).
3. Activate the workflow in the n8n editor — all files are exported while inactive (`active: false`), so importing alone runs nothing.
4. The unified system reads prices live from the orders and pricing workflow, so both must run on the same server.

## Notes

- Prices in the system are indicative (Golden Basmati 98, White Basmati 79, Amber Basmati 59, Egyptian wide grain 24, Egyptian thin grain 21, Egyptian regular 17 EGP per kg), with a 12% wholesale discount — when prices change, update them in the orders workflow and the bot will apply the change immediately.
- The inventory workflow only calculates the movement and returns the ready row — it does not write to the sheet itself. Its inventory table is a fixed snapshot that must be updated from the real sheet before relying on it.
- The Messenger workflow is a copy from 21 November 2026, and its send node is incomplete (it has no message body) — add a real token and a body containing the recipient and the message text before running; details are in its README. Live Messenger replies currently run through ManyChat, not through this workflow.
- The files are exported from November 2026 versions — if you change anything on the server after export, export a fresh copy and update the repository.

## Contact

- Project owner: Tarek Ahmed Mohamed Ismail — [GitHub profile](https://github.com/ahmedtarek12122005-art) · [LinkedIn](https://www.linkedin.com/in/tarek-ahmed-0822a9300) · WhatsApp: +20 109 674 1376
