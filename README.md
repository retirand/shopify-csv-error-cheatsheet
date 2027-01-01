# Shopify Product CSV Import Error Cheat Sheet

**Shopify says the variant already exists?** Two rows can share the same product handle and option values even when their SKUs differ.

**Fictional example** · The supplier sheet confirms SKU `002` is Blue/L. Correct its size in a copy and keep both identifiers intact.

| Product handle | SKU | Before | After checking the supplier sheet |
| --- | --- | --- | --- |
| tee | `001` | Blue / M | Blue / M |
| tee | `002` | Blue / M | Blue / L |

Recheck the file in your browser with our [free Shopify CSV checker](https://saturn-csv.marinecacao512.chatgpt.site/?from=guide). The file stays on your device.

Find your error below. Work on a copy of a fresh export and keep the original. Don't sort the rows. Sorting can separate products from their images.

Before importing, review the changes. Leave **Overwrite products with matching handles** off unless you intend to update existing products. With it off, Shopify skips matching products. With it on, blank cells can erase saved values.

## 1. Invalid CSV Header: Missing headers Title

**Example message:** `Invalid CSV Header: Missing headers Title` (also shown as `Invalid CSV Header: Missing headers: Title`, and `Invalid CSV Header: Missing headers Handle`)

**Why it happens:** Shopify can't find a required header. A misspelling or the wrong column separator can cause this.

**2-step fix:**
1. Compare row 1 with a fresh Shopify export. New products need `Title`. Updates and products with variants also need `URL handle` (called `Handle` in older templates). Keep any option columns your variant data depends on.
2. Match the spelling and case in your template. Save a UTF-8 CSV with commas between columns, then reopen the copy to check the headers.

## 2. Validation failed: The variant already exists

**Example message:** `Validation failed: The variant '...' already exists` (often `Validation failed: The variant 'Default Title' already exists`) and `Validation failed: Option value already exists`

**Why it happens:** Two variants of the same product can share one value, like Medium, but their full combinations must differ. The same product might also appear twice in the file.

**2-step fix:**
1. Find every row with that product's handle. Compare the full set of options for each variant, such as Medium / Black and Medium / Blue. Skip rows used only for images.
2. Check any repeated combination against your catalog. Restore missing details from the source. If two rows still look identical, confirm what each represents before removing anything.

## 3. Validation failed: Option value provided for unknown options

**Example message:** `Validation failed: Option value provided for unknown options`

**Why it happens:** An option value might have no matching name. For example, `Option2 value` might contain Blue while `Option2 name` is missing from the product's first row.

**2-step fix:**
1. Compare the first product row with the original catalog. Check that each option name, such as Size or Color, is in the correct position.
2. Match each variant's values to those names in the same order. Leave image-only rows alone. Changing existing option values can replace variant IDs and break connected apps.

## 4. Validation failed: Title can't be blank

**Example message:** `Validation failed: Title can't be blank`

**Why it happens:** A product's first row might be missing its title, or a mistyped handle might make a later row look like a separate product.

**2-step fix:**
1. Locate the product's first row in the original export. Check the handle on each related row against that export.
2. Restore the title on the first product row from your catalog. Leave the title blank on additional variant and image rows.

## 5. Validation failed: Price is not a number

**Example message:** `Validation failed: Price is not a number`

**Why it happens:** The price field might contain a currency symbol, a currency code or a thousands separator.

**2-step fix:**
1. Check the amount, currency and decimal separator against your source. Removing the comma from a decimal price like `12,50` would change the amount to `1250`.
2. Enter the verified amount in `Price` (older files use `Variant Price`) as a plain number such as `12.50`. Check any compare-at price separately. Avoid replacing punctuation across the column.

## 6. Validation failed: Compare at price must be greater than price

**Exact error:** `Validation failed: Compare at price must be greater than price`

**Why it happens:** `Variant Compare At Price` is the original price shown with a strikethrough, so it has to be higher than `Variant Price`. The error appears when compare-at is equal to the selling price, lower than it, or the two columns were swapped.

**2-step fix:**
1. Compare the two columns on the rows named in the error. The compare-at value must be strictly greater than the selling price, for example price `39.00` and compare-at `49.00`.
2. If the product is not on sale, clear `Variant Compare At Price`. Do not enter `0` or the same amount as the price.

## 7. Validation failed: Grams is not a number

**Exact error:** `Validation failed: Grams is not a number`

**Why it happens:** `Variant Grams` must be a number of grams, with no unit. Values such as `1.2 kg`, `2 lb`, `450 g`, or `1,200` are not accepted as a plain number.

**2-step fix:**
1. Convert each weight to grams and remove the unit. For example, 1.2 kg becomes `1200`, and 2 lb becomes `907`.
2. Remove thousands separators and extra text so the cell contains digits only. If you do not use weight, enter `0` or leave the cell blank.

## 8. Validation failed: Status is not included in the list

**Exact error:** `Validation failed: Status is not included in the list`

**Why it happens:** `Status` accepts only `active`, `draft`, or `archived`, in lowercase. Values such as `Active`, `published`, `TRUE`, or a custom label are rejected. If the `Status` column is present, the first row of each product needs one of those three values.

**2-step fix:**
1. Filter the `Status` column and replace every other value with `active`, `draft`, or `archived`. Match the spelling and use lowercase.
2. On extra variant rows for the same handle, leave `Status` blank. Keep the value only on the first row of the product.

## 9. Inventory policy and fulfillment service

**Exact error:** `Validation failed: Inventory policy is not included in the list` and `Fulfillment service can't be blank`

**Why it happens:** `Variant Inventory Policy` must be `deny` or `continue`. `Variant Fulfillment Service` cannot be blank when that column is in the file. Spreadsheet edits often leave `yes`, `no`, `Deny`, or an empty fulfillment cell.

**2-step fix:**
1. Set `Variant Inventory Policy` to `deny` if customers cannot buy when stock is 0, or `continue` if they can. Use lowercase, and replace values such as `yes` or `no`.
2. Set `Variant Fulfillment Service` to `manual` unless you use a custom fulfillment service that is already set up in Shopify. Then enter that service name in lowercase, with hyphens instead of spaces.

## 10. Illegal quoting or an unclosed quoted field

**Exact error:** `Illegal quoting in line X` (also shown as `Illegal quoting on line`) and `Unclosed quoted field on line X`

**Why it happens:** A quote is missing, extra, or curly, so the CSV parser cannot tell where a field ends. This often starts in `Body (HTML)`, where a description contains a comma, a line break, or a quotation mark. Wrapping the whole line in quotes causes the same failure.

**2-step fix:**
1. Open the file in VS Code or another text editor and go to the line number in the error. Look for a stray quote, a curly quote, or a field that starts with a quote and never closes. Replace curly quotes with straight quotes.
2. Quote only the field that needs it, not the whole line. Inside a quoted field, write a literal quote as two quotes (`""`). Save as UTF-8, then import again.

## 11. Invalid byte sequence in UTF-8

**Exact error:** `Invalid byte sequence in UTF-8`

**Why it happens:** The file is not saved as UTF-8. Excel's plain CSV (Comma delimited) or CSV (MS-DOS) option can save Windows ANSI instead. Accented letters, smart apostrophes, and degree signs then fail the import, or they import as garbled symbols around those characters. A UTF-8 byte order mark can also stick to the first header.

**2-step fix:**
1. Open the file in Google Sheets, or in Excel use Save As and choose CSV UTF-8 (Comma delimited). Do not use plain CSV (Comma delimited).
2. Open the saved file in a text editor and check a few accented product names. If you see garbled symbols around accented letters, smart apostrophes, or degree signs, the file is still in the wrong encoding. Save it again as UTF-8 before importing.

## 12. Image failed to download

**Exact error:** `Image failed to download` (also shown when an image URL cannot be downloaded). Related symptom: images import in the wrong order when `Image Position` is not sequential.

**Why it happens:** `Image Src` is not a public, direct link to an image file. The URL may be missing `https://`, point to a local file, sit behind a login, or redirect to a preview page. Gaps or repeated numbers in `Image Position` put the gallery out of order even when the download succeeds.

**2-step fix:**
1. Paste each `Image Src` into a private browser window. The image file itself should open, with no login and no preview page. Use a full URL that starts with `https://`, and replace links from cloud drives that only share a folder or a preview.
2. For each handle, number `Image Position` as `1`, `2`, `3`, and so on, with no gaps and no repeats. Put position `1` on the first image for that product.

## 13. Duplicate Variant SKU values

**Exact error:** Silent import trap: the same `Variant SKU` appears on more than one row. Shopify may finish the import without a clear error, and inventory or order matching can then point at the wrong variant.

**Why it happens:** A SKU was copied down a column, reused across sizes or colors, or left identical after a product was duplicated. Each variant needs its own SKU.

**2-step fix:**
1. In Excel or Google Sheets, select the `Variant SKU` column and use conditional formatting to highlight duplicate values.
2. Give each variant a unique SKU. Leave a SKU blank only if you do not use SKUs, and do not copy one SKU onto another variant.

## 14. Booleans that are not TRUE or FALSE, and semicolon-separated tags

### Booleans that are not TRUE or FALSE

**Exact error:** Silent import trap: `Published`, `Variant Requires Shipping`, or `Variant Taxable` is not `TRUE` or `FALSE`.

**Why it happens:** These columns expect `TRUE` or `FALSE`. Values such as `yes`, `no`, `1`, `0`, or `Y` can be ignored or read the wrong way, so a product is published, shipped, or taxed differently than intended.

**2-step fix:**
1. Filter `Published`, `Variant Requires Shipping`, and `Variant Taxable`, and replace `yes`, `no`, `1`, `0`, and `Y` with `TRUE` or `FALSE`.
2. On extra variant rows, `Published` can stay blank. Set `Variant Requires Shipping` and `Variant Taxable` to `TRUE` or `FALSE` on every variant row.

### Semicolon-separated tags

**Exact error:** Silent import trap: `Tags` uses semicolons, so several tags import as one tag.

**Why it happens:** Shopify splits `Tags` on commas, not semicolons. A cell such as `sale; cotton; new` is stored as a single tag, so filters and collections that depend on those tags miss the product.

**2-step fix:**
1. In the `Tags` column, replace each semicolon with a comma, for example `sale, cotton, new`.
2. Remove duplicate tags in the same cell, and keep tags on the first row of each product. Leave `Tags` blank on extra variant rows.
