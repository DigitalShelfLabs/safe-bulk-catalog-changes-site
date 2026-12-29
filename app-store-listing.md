# Shopify App Store listing: Safe Bulk Catalog Changes

Draft for review. Nothing has been submitted. Developer: DigitalShelf Labs.

## App name (max 30 characters)

Safe Bulk Catalog Changes

(25 characters)

## Tagline (max 62 characters)

Preview every bulk edit and roll it back with a verified check

(62 characters)

## App card subtitle

Bulk edit prices, metafields, tags and SKUs with a dry-run diff and verified rollback.

## Key benefits

1. **See every change before it happens.** Every job starts with a mandatory before/after dry-run diff, with counts of what will change, stay the same, or be skipped and why.
2. **Verified writes, not a blanket "success".** After each job the app re-reads the affected products and variants and reports any mismatches.
3. **Verified rollback with conflict reporting.** Roll back from a snapshot, then see "restored X of Y, Z conflicts". Fields edited after the job are flagged, never silently overwritten.

## Full description

Bulk edits are easy to start and hard to undo. Safe Bulk Catalog Changes is an admin-only app for merchants, operations teams and agencies that change prices, metafields, tags and SKUs in bulk and need to know exactly what happened.

**Preview first, always.** Every job begins with a row-level before/after dry-run. You see the current value, the new value, and which rows will change, stay the same or be skipped, with the reason. Nothing is written until you click Apply.

**Snapshot before writing.** Before a job writes, the app stores the previous value of every affected field. Snapshots are kept for 30 days on Starter and 60 days on Growth.

**Verified writes.** When a job finishes, the app re-reads the affected records from Shopify and compares them with the intended values. If something did not change as planned, the report says so.

**Verified rollback.** Roll back a job and the app restores the snapshot, re-reads every affected field, and reports how many were restored and which are conflicts. A conflict means the field was edited after the job ran; the rollback shows it instead of silently overwriting the newer value.

**No doubled discounts.** Percentage and amount changes are calculated from the snapshot, and a job cannot be applied twice.

**What you can edit**

- Price, compare-at price, cost, SKU, barcode, tags, vendor and product status
- Variant metafields in the custom namespace (text, number, list of text, boolean, date)

**How you select products**

- Filters: collection, tag, vendor, SKU prefix or variant metafield value
- CSV list matched by SKU, handle or variant ID

**Operations:** set, increase or decrease by amount or percent, append or remove tags, find and replace, clear.

**Scheduling:** schedule one-off future jobs on either plan and sale start/end pairs on Growth, and check each job's status in the app.

**Records:** export a CSV change log for every job.

The app never creates or deletes variants, and it does not touch your theme, storefront or checkout.

## Pricing plans

**Starter: $29/month, 14-day free trial**

- Up to 500 variants per job
- Mandatory before/after dry-run diff
- Snapshots kept for 30 days
- Verified writes and verified rollback with conflict reporting
- Prices, compare-at price, cost, SKU, barcode, tags, vendor, status
- Variant metafields (custom namespace)
- Scheduled one-off jobs

**Growth: $79/month, 14-day free trial**

- Everything in Starter
- Unlimited variants per job
- Snapshots kept for 60 days
- Scheduled sale start/end pairs
- CSV change log export per job

## Search keywords

bulk edit, bulk price editor, undo bulk edit, rollback, price change preview, dry run, bulk metafields, variant metafields, bulk tags, SKU edit, sale scheduler, change history

## Screenshot storyboard (1600 x 900)

| # | Screen | Headline overlay | What it shows |
|---|---|---|---|
| 1 | Dry-run diff | See every change before it happens | Before/after table for a "-20% summer sale" job with "Will change", "Unchanged" and "Skipped" counts and the Apply button not yet clicked. |
| 2 | Job setup | Pick products by filter or CSV | Filters for collection, tag, vendor and SKU prefix, plus the CSV list option and the operation selector (decrease by %). |
| 3 | Verified write report | Know the write really happened | Post-job report with matched and mismatched counts after re-reading records from Shopify. |
| 4 | Verified rollback report | A rollback that proves it worked | "Restored 248 / 250; 2 conflicts" with the conflict rows marked "edited later". |
| 5 | Scheduling | Plan sales ahead of time | Sale start/end pair scheduled on the Growth plan. |
| 6 | Job history and change log | Snapshots kept for rollback | Job history list with rollback availability and CSV change log download. |

Use sample catalog data only. Do not show real merchant names, customer data or personal information.

## App icon

- `assets/icon-1200.png` (1200 x 1200 PNG)
- `assets/icon.svg` (vector source)

## URLs to fill in before submission

- App URL, privacy policy URL, support URL and terms URL: add once the launch site is published on GitHub Pages.
- Privacy policy: `privacy.html`
- Support: `support.html`
- Terms: `terms.html`
