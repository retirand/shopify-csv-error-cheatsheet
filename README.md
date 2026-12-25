# Shopify Product CSV Import Error Cheat Sheet

Find the error Shopify showed, then apply the two-step fix. Each entry lists the message, why it happens, and what to change in the file.

To scan a file before you import it, use the free [Shopify CSV Import Error Checker](https://csv-import-checker.apps.grok.bot). Your file stays 100% in the browser. Nothing is uploaded to a server.

## 1. Invalid CSV Header: Missing headers Title

**Exact error:** `Invalid CSV Header: Missing headers Title` (also shown as `Invalid CSV Header: Missing headers: Title`, and `Invalid CSV Header: Missing headers Handle`)

**Why it happens:** Shopify cannot find a required column name on the first row. The header may be renamed, misspelled, or preceded by a hidden byte order mark, or the file may use semicolons so the whole header row is read as one column.

**2-step fix:**
1. Open the file in a text editor and compare row 1 with Shopify's product CSV headers. `Title` and `Handle` must match exactly, with no extra spaces. If the columns are separated by semicolons, open the file in Google Sheets and download it again as a comma-separated CSV.
2. In Excel, use Save As and choose CSV UTF-8 (Comma delimited). If the error still names Handle, re-save from Google Sheets so a byte order mark is not left in front of the first header, then import again.

## 2. Validation failed: The variant already exists

**Exact error:** `Validation failed: The variant '...' already exists` (often `Validation failed: The variant 'Default Title' already exists`) and `Validation failed: Option value already exists`

**Why it happens:** Two rows for the same product describe the same variant. This happens when option values are blank, so Shopify treats each row as `Default Title`, or when two rows repeat the same option combination, such as two Medium / Black rows.

**2-step fix:**
1. Sort the sheet by `Handle`. For every product with more than one row, fill `Option1 Name` on the first row and give each variant row a distinct `Option1 Value` (and `Option2 Value` if the product has a second option).
2. Remove or correct any row that repeats the same option combination under the same handle. A product with no variants should have only one row, with `Option1 Name` set to `Title` and `Option1 Value` set to `Default Title`.

## 3. Validation failed: Option value provided for unknown options

**Exact error:** `Validation failed: Option value provided for unknown options`

**Why it happens:** A row has an option value, but the matching option name was never declared on the first row of that product. A common case is `Option2 Value` filled in while `Option2 Name` is blank on the product's first row.

**2-step fix:**
1. Go to the first row of the handle. Enter every option name the product uses, such as `Size` in `Option1 Name` and `Color` in `Option2 Name`.
2. On each variant row, fill the matching value for every option name, and clear any option value that has no option name. Leave `Option2` and `Option3` blank when the product does not use them.

## 4. Validation failed: Title can't be blank

**Exact error:** `Validation failed: Title can't be blank`

**Why it happens:** Shopify treats the first row of each handle as the product, and that row needs a `Title`. A typo in `Handle`, a different spelling, or variant rows separated from their product makes a later row look like a new product with no title.

**2-step fix:**
1. Sort by `Handle` so every row for one product sits together. Make the handle identical on those rows: lowercase, words joined by hyphens, no spaces.
2. Put the product `Title` on the first row of each handle. Leave `Title` blank on the extra variant rows under that same handle, then import again.

## 5. Validation failed: Price is not a number

**Exact error:** `Validation failed: Price is not a number`

**Why it happens:** `Variant Price` contains something other than a plain number. Currency symbols, currency codes, thousands separators, and spaces are the usual causes, such as `$129.00`, `USD 129.00`, or `1,250.00`.

**2-step fix:**
1. In Excel or Google Sheets, select the `Variant Price` column and remove `$`, currency codes, commas, and spaces. Find and replace works for a single symbol.
2. Format the column as a number with two decimal places, so the cell reads `129.00` or `1250.00`. Apply the same cleanup to `Variant Compare At Price`, and leave that column blank if the item is not on sale.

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
1. In Excel or Google Sheets, select the `Variant SKU` column and use conditional formatting to highlight duplicate values. You can also sort by `Variant SKU` so matching values sit together.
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
