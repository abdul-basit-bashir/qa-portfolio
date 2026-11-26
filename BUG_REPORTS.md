# Bug Report Template and Samples (fictional Demo Shop)

All reports below are **sample reports for a fictional demo web shop**. They show how I write defects. The problems are **typical examples of defect types that are common in web applications** (a silent save failure, inconsistent validation between screens, text that does not fit). The shop, the names and the details are made up, and no client data is used.

---

## Template

| Field | Content |
|-------|---------|
| ID | DEF-000 |
| Title | Short, clear, one line |
| Page / area | Where the problem happens |
| Severity | High / Medium / Low |
| Steps to reproduce | Numbered steps that another person can repeat |
| Expected result | What should happen |
| Actual result | What happens (include exact messages) |
| Evidence | Screenshot or short video (no personal or private data) |
| Environment | Browser, test user, build or date |
| Status | Open / Fixed / Verified / Reopened / Deferred |

**Severity guide:** High = a main function is blocked or data is lost. Medium = wrong behavior, a workaround exists. Low = cosmetic or small usability problem.

---

## Sample 1 - DEF-001 (High)

**Title:** "Upload Product" does not create the product and shows no message

**Page:** Add Product

**Steps to reproduce:**
1. Open the Add Product page.
2. Fill Product Name, Price 6.50, Stock 5, Condition "New", Department and Category.
3. Click "Upload Product".
4. Open the Products list and refresh the page.

**Expected result:** The product is created, a success message is shown and the product appears in the list. If something is wrong, a clear error is shown.

**Actual result:** The page jumps to the top. There is no success message and no error message. The product is not in the list after refresh.

**Notes:** The same result with and without photos, and with different shipping field values. Validation messages for empty required fields work, so only the final save fails.

**Status:** Fixed in the next build, then Verified (product is created with correct values).

---

## Sample 2 - DEF-002 (Medium)

**Title:** The quick-edit popup accepts a price of 0, but the full Edit page rejects it

**Page:** Products list (quick update)

**Steps to reproduce:**
1. Open the Products list.
2. Click the quick-update icon on a product.
3. Change Price to 0 and click Save.
4. Refresh the page.

**Expected result:** The price 0 is rejected with a clear message, in the same way as on the full Edit page.

**Actual result:** The popup closes without a message and the price is saved as 0.00. Until the page is refreshed, the list still shows the old price.

**Status:** Open

---

## Sample 3 - DEF-003 (Low)

**Title:** A very long product name runs out of the Delete popup

**Page:** Products list (Delete confirmation)

**Steps to reproduce:**
1. Create a product with a 255-character name.
2. Click the Delete icon on this product.

**Expected result:** The name wraps (or is shortened) and fits inside the popup.

**Actual result:** The name stays on one line, runs out of the popup and a horizontal scrollbar appears inside the popup.

**Status:** Open
