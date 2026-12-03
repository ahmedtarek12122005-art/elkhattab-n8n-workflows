# رز الخطاب — المخزون والداخل والخارج

سير عمل صغير في n8n يحسب حركة مخزون الأرز: أدخل كود الصنف والكمية والاتجاه (داخل أو خارج)، فيعيد الرصيد قبل الحركة وبعدها، وقيمة المخزون، والصف الجاهز للتسجيل.

## مخطط سير العمل

![مخطط سير العمل](diagram.png)

## ماذا يقدّم سير العمل

- يستقبل طلبًا يتضمن كود الصنف (مثل `RICE-001`) أو اسم الصنف، والكمية، والاتجاه (داخل أو خارج).
- يبحث عن الصنف في جدول المخزون (10 أصناف أرز مصري: عريض ورفيع وعادي وكسر بنسب مختلفة)، ويحسب الرصيد قبل الحركة وبعدها.
- يعيد سعر الكيلو للصنف، وقيمة المخزون بعد الحركة (الرصيد × سعر الكيلو)، والكميات الداخلة والخارجة.
- يعيد صفًا جاهزًا للتسجيل في الشيت (الكود، والاسم، والداخل، والخارج، والرصيد، والسعر، والقيمة) مع معرّف الشيت واسم التبويب.

## كيف يعمل — `POST /webhook/elkhattab-stock`

1. **Stock Webhook** يستقبل الطلب بصيغة JSON، مثل: `{"code": "RICE-001", "direction": "خارج", "qty": 50}`. يمكن إرسال اسم الصنف بدل الكود، ويمكن كتابة الاتجاه "داخل"/"خارج" أو "in"/"add" للداخل.
2. **Build Stock Movement** يجد الصنف في الجدول (بالكود أو بالاسم)، ويحسب: الرصيد قبل الحركة، والرصيد بعدها (يزيد عند الدخول، وينقص عند الخروج)، وقيمة المخزون بعد الحركة، ويجهّز صف التسجيل.
3. **Respond Stock** يرد بالنتيجة بصيغة JSON. وعند عدم وجود الصنف، يرد بخطأ يفيد بأن الصنف غير موجود في المخزون.

## ما يحتاجه للتشغيل

- **n8n** يعمل على خادم بنطاق عام (HTTPS).
- لا توجد بيانات اعتماد مطلوبة — سير العمل لا يتصل بأي خدمة خارجية.

## ملاحظات مهمة

- **سير العمل هذا لا يكتب في الشيت بنفسه** — فهو يحسب الحركة ويعيد الصف الجاهز، والجهة التي تستدعيه هي المسؤولة عن تسجيل الصف في الشيت وتحديث الكمية الحالية للصنف.
- جدول المخزون (الكميات والأسعار) مكتوب داخل عقدة Build Stock Movement كنسخة ثابتة من 21 نوفمبر 2026 — يجب تحديث هذه الأرقام من الشيت الحقيقي قبل الاعتماد عليها، لأن أي حركة تتم خارج سير العمل لن تظهر فيه.
- أسعار الكيلو في الجدول (28.50 إلى 40 جنيهًا للأصناف المصرية) تختلف عن أسعار البيع في سير عمل الطلبات — فهذه أسعار المخزون/التكلفة، وليست أسعار البيع.
- هذا الملف مصدَّر من سير العمل العامل على الخادم (المعرّف `MYgMO88qSjaUYLyj`)، نسخة 21 نوفمبر 2026، ومعرّف الشيت فيه مستبدل بمكان مؤقت (`YOUR_GOOGLE_SHEET_ID`) — استبدله بمعرّف الشيت الحقيقي عند استخدام قيمة `googleSheetId` التي يعيدها.
- سير العمل مصدَّر وهو متوقف (`active: false`) — بعد الاستيراد، فعّله من محرر n8n.

## مثال

طلب:

```json
{"code": "RICE-001", "direction": "خارج", "qty": 50}
```

الرد:

```json
{
  "ok": true,
  "code": "RICE-001",
  "product": "أرز مصري عريض الحبة ممتاز",
  "direction": "خارج",
  "inQty": 0,
  "outQty": 50,
  "stockBefore": 124304,
  "stockAfter": 124254,
  "pricePerKg": 34.5,
  "stockValue": 4286763,
  "sheetRow": ["RICE-001", "أرز مصري عريض الحبة ممتاز", 0, 50, 124254, 34.5, 4286763]
}
```

## الاستيراد

من محرر n8n: Workflows ← Import from File ← اختر `workflow.json`، وفعّل سير العمل.

---

# ElKhattab Rice — Inventory In and Out

A small n8n workflow that calculates rice inventory movements: enter the item code, quantity, and direction (in or out), and it returns the balance before and after the movement, the inventory value, and the row ready for logging.

## Workflow Diagram

![Workflow diagram](diagram.png)

## What This Workflow Does

- Receives a request containing the item code (e.g. `RICE-001`) or the item name, the quantity, and the direction (in or out).
- Finds the item in the inventory table (10 Egyptian rice items: wide, thin, regular, and broken grain in different ratios), and calculates the balance before and after the movement.
- Returns the price per kg for the item, the inventory value after the movement (balance × price per kg), and the incoming and outgoing quantities.
- Returns a row ready for logging in the sheet (code, name, in, out, balance, price, value) with the sheet ID and tab name.

## How It Works — `POST /webhook/elkhattab-stock`

1. **Stock Webhook** receives the request as JSON, for example: `{"code": "RICE-001", "direction": "خارج", "qty": 50}`. You can send the item name instead of the code, and the direction can be written as "داخل"/"خارج" or "in"/"add" for incoming stock.
2. **Build Stock Movement** finds the item in the table (by code or name), and calculates: the balance before, the balance after (increases for incoming, decreases for outgoing), the inventory value after the movement, and prepares the logging row.
3. **Respond Stock** replies with the result as JSON. If the item does not exist, it replies with an error stating that the item is not in the inventory.

## Requirements

- **n8n** running on a server with a public domain (HTTPS).
- No credentials are required — the workflow does not connect to any external service.

## Important Notes

- **This workflow does not write to the sheet itself** — it calculates the movement and returns the ready row; the caller is responsible for recording the row in the sheet and updating the item's current quantity.
- The inventory table (quantities and prices) is written inside the Build Stock Movement node as a fixed snapshot from 21 November 2026 — update these numbers from the real sheet before relying on them, because any movement that happens outside the workflow will not appear in it.
- The per-kg prices in the table (28.50 to 40 EGP for Egyptian items) differ from the selling prices in the orders workflow — these are inventory/cost prices, not selling prices.
- This file is exported from the workflow running on the server (ID `MYgMO88qSjaUYLyj`), version of 21 November 2026, and the sheet ID in it is replaced with a placeholder (`YOUR_GOOGLE_SHEET_ID`) — replace it with the real sheet ID if you use the returned `googleSheetId` value.
- The workflow is exported while inactive (`active: false`) — after importing, activate it from the n8n editor.

## Example

Request:

```json
{"code": "RICE-001", "direction": "خارج", "qty": 50}
```

Response:

```json
{
  "ok": true,
  "code": "RICE-001",
  "product": "أرز مصري عريض الحبة ممتاز",
  "direction": "خارج",
  "inQty": 0,
  "outQty": 50,
  "stockBefore": 124304,
  "stockAfter": 124254,
  "pricePerKg": 34.5,
  "stockValue": 4286763,
  "sheetRow": ["RICE-001", "أرز مصري عريض الحبة ممتاز", 0, 50, 124254, 34.5, 4286763]
}
```

## Import

In the n8n editor: Workflows ← Import from File ← choose `workflow.json`, and activate the workflow.
