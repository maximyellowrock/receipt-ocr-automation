# 🧾 Receipt OCR to Google Sheets

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

---

## The Problem

Small businesses and bookkeepers type receipts into a spreadsheet by hand.
It is slow, and it is easy to make mistakes with dates, totals and VAT.

This workflow does it automatically.
You upload a receipt, AI reads it, and a new row appears in Google Sheets.

---

## How It Works

![Workflow](screenshots/workflow.png)

```
1. Form Trigger     upload a receipt (image or PDF)
      │
      ▼
2. Google Gemini    read the receipt and return JSON
      │
      ▼
3. Code (JS)        clean the AI answer and split it into fields
      │
      ▼
4. Google Sheets    add a new row
```

**Fields extracted:** vendor, date, net amount, VAT amount, total, currency, payment method

---

## Results

I tested the workflow on 5 UK receipts (café, supermarket, fuel station, office supplies, pizza shop).
I compared every field with an answer key (`answer_keys/answer_key.csv`).

**35 / 35 fields were correct.**

![Google Sheets result](screenshots/sheets_result.png)

### The VAT test

In the UK, most food in a supermarket is **zero-rated** (0% VAT).
I added a supermarket receipt on purpose to check this.
The AI did not add 20% VAT. It returned `vat_amount: 0`, which is correct.

---

## Details

### The prompt

The prompt gives the AI clear rules:

- Return **only JSON**, so the next step can read it.
- Amounts are **numbers only**, without the £ sign.
- If a value is missing, use `null`. **Do not guess.** In accounting, an empty cell is safer than a wrong number.
- UK dates are DD/MM/YYYY. The output must be **YYYY-MM-DD**, so Google Sheets, SQL and Python read it as a date.

### The code step

Gemini returns the JSON as one text field.
This step removes extra characters (like ```` ```json ````) and turns the text into separate fields.

![Code step](screenshots/code_output.png)

### Error handling

- **Retry on fail:** Sometimes the Gemini API is busy (error 503). The node tries again 3 times, with 5 seconds between tries.
- **Model change:** During the project, one Gemini model was closed for new users. The model name is in one place, so it is easy to change.

---

## Setup

**You need:** n8n (I run it in Docker), a Gemini API key (free tier), a Google account

1. Import `json/receipt_ocr_workflow.json` into n8n.
2. Add your Gemini API key as a credential.
3. Create a Google Cloud OAuth client for Google Sheets and connect it in n8n.
4. Create a Google Sheet with these headers in row 1:
   `vendor, date, net_amount, vat_amount, total, currency, payment_method`
5. Select your sheet in the last node.
6. Click **Execute workflow** and upload a receipt from `Receipts/`.

---

## Sample Data

The receipts in `Receipts/` are **fake**. I made them for testing.
They are not from real shops.
I did not use real receipts in this repo because they contain personal data.

---

## Next Steps

- Make vendor names consistent (for example `THE CORNER CAFE` → `The Corner Cafe`).
- Add a check: `net_amount + vat_amount = total`. If not, mark the row for review.
- Build the same project in **Python**, to compare a no-code and a code solution.
- Add a monthly expense dashboard on top of the sheet.

---

## 🐧 Environment

Built and tested on **Kubuntu Linux** with n8n running in a **Docker** container.

## Author

**Maxim Irinov**
