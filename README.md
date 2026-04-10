# E-commerce Automation Scripts

**Case study:** Automated product uploads, inventory updates, and pricing sync across Shopify and Amazon platforms, saving 10+ hours of manual work per week.

---

## Business Problem

Managing product listings across Shopify and multiple Amazon marketplace accounts (UAE, Saudi Arabia) required significant manual effort. Product uploads, inventory adjustments, and price updates were done by hand or via slow manual import/export cycles. This was time-consuming, error-prone, and didn't scale as the catalog grew.

## Objective

Automate the core operational tasks: bulk product upload, inventory synchronization, and pricing updates — across Shopify and Amazon platforms — from a single Google Sheets-based control layer.

---

## Tools & Platforms

| Layer | Tools |
|---|---|
| Control / Data layer | Google Sheets |
| Scripting | Google Apps Script, VBScript |
| Platforms | Shopify (Admin API), Amazon (MWS / SP-API) |
| Scheduling | Apps Script time-driven triggers |

---

## Architecture Overview

```
[Product data in Google Sheets — master catalog]
         ↓
[Google Apps Script — reads rows, prepares payloads]
         ↓
         ├──→ [Shopify Admin API — product create/update]
         ├──→ [Amazon SP-API — listings, inventory feeds]
         └──→ [Error log sheet — failed records flagged]
```

---

## What Was Automated

### 1. Bulk Product Upload
- Script reads product rows from Google Sheets (title, description, price, images, variants)
- Constructs API-compatible payload for Shopify and Amazon
- Creates or updates listings via platform APIs
- Logs success/failure per product row

### 2. Inventory Sync
- Inventory quantities updated from a master stock sheet
- Shopify inventory levels updated via Inventory API
- Amazon inventory feed generated and submitted via SP-API
- Low-stock threshold alerts written to a notification column

### 3. Price Update Automation
- Pricing rules defined in the sheet (base price, platform markup, promo override)
- Script calculates final price per platform per SKU
- Pushes updates without requiring manual re-import

### 4. VBScript (Local Utility)
- Legacy VBScript used for local bulk operations where a desktop-side transformation step was needed before API submission

---

## What Was Kept Private

- Platform API credentials and store identifiers
- Actual product data, pricing structures, and margins
- Client-specific Amazon account configurations
- Full script source code (available on request with context)

---

## Outcome

- Saved 10+ hours of manual product management work per week
- Reduced listing errors caused by manual data entry
- Made it possible to update prices across platforms simultaneously in minutes
- Enabled catalog scaling without proportional increase in operations headcount

---

## What I Learned

- Amazon SP-API is significantly more complex than Shopify's Admin API — feed-based submissions have asynchronous confirmation cycles that require polling
- Google Sheets as a control layer is practical for small-to-mid catalog sizes, but degrades past a few thousand SKUs — a proper database is needed at scale
- Batch size matters on both platforms — oversized payloads get rejected silently on Amazon; Shopify has explicit rate limits that need exponential backoff
- Separating "transform" logic (calculating prices, formatting descriptions) from "write" logic (API calls) makes debugging dramatically faster

---

## Screenshots / Artifacts

*[Add sanitized screenshots of the Google Sheets control layer and script output logs here — no pricing data or credentials visible]*

---

*Sumit Bansal — sumit.mft@gmail.com | [LinkedIn](https://linkedin.com/in/imsumitbansal)*
