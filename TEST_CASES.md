# Sample Test Cases - "Add Product" form (fictional Demo Shop)

These are sample test cases for a product form with these fields: Product Name (required, max 255), Price (required, minimum 0.01), Stock quantity (required, minimum 0), Condition (required, dropdown), Department and Category (required), optional description, optional photos, optional barcode.

| ID | Title | Steps | Expected result | Priority | Type |
|----|-------|-------|-----------------|----------|------|
| TC-01 | Create a product with only the required fields | Fill Name, Price, Stock, Condition, Department, Category. Click Upload. | Product is created, a success message is shown, product appears in the list with correct values. | High | Functional |
| TC-02 | Submit an empty form | Leave all fields empty. Click Upload. | The form is not submitted. The first required field shows a clear message. | High | Validation |
| TC-03 | Each required field is checked on its own | Fill all required fields except one. Click Upload. Repeat for every required field. | A clear message points to the missing field each time. | High | Validation |
| TC-04 | Product name with 255 characters | Enter exactly 255 characters in Name. Fill the rest. Upload. | Product is created. Name is saved completely. | Medium | Boundary |
| TC-05 | Product name with 256 characters | Enter 256 characters in Name. Upload. | A clear error says that the name is too long (maximum 255). Nothing is saved. | Medium | Boundary |
| TC-06 | Price 0 | Enter 0 in Price. Upload. | Rejected with a clear message (minimum 0.01). | High | Boundary |
| TC-07 | Negative price | Enter -5 in Price. Upload. | Rejected with a clear message. | High | Validation |
| TC-08 | Price with many decimals | Enter 3.999 in Price. Upload. | Either rounded to 2 decimals or rejected with a clear message. The list shows the same value that was saved. | Medium | Boundary |
| TC-09 | Negative stock | Enter -3 in Stock. Upload. | Rejected with a clear message (minimum 0). | High | Validation |
| TC-10 | Stock 0 | Enter 0 in Stock. Upload. | Product is created and shown as out of stock. | Medium | Boundary |
| TC-11 | Letters in number fields | Try to type letters in Price and Stock. | Letters are not accepted, or a clear message is shown. | Low | Validation |
| TC-12 | Special characters in the name | Enter a name with quotes, ampersand, percent sign, accented letters and HTML tags such as `<b>Test</b>`. Upload. | The name is saved and shown exactly as typed (no bold text, no broken page). | Medium | Security / Edge |
| TC-13 | Emoji in the name | Enter a name with emoji. Upload. | Saved and shown correctly in the list, view page and delete popup. | Low | Edge |
| TC-14 | Double click on Upload | Fill the form. Double-click Upload quickly. | Only one product is created. | High | Edge |
| TC-15 | Clear button | Fill several fields. Click Clear. | A confirmation is shown. After confirming, all fields and the preview are reset. | Medium | Functional |
| TC-16 | Photo upload (valid) | Add a JPEG and a PNG under the size limit. Upload. | The product is created. The photos are shown in the list, the view page and the edit page. | High | Functional |
| TC-17 | Photo upload (invalid type or too large) | Try a PDF, then a file larger than the limit. | A clear message explains why the file is rejected. | Medium | Validation |
| TC-18 | Image URL | Enter a valid image URL, click Preview, upload. | The preview shows the image. The saved product shows the same image. | Medium | Functional |
| TC-19 | Shipping size fields (all or none) | Fill only 2 of 4 shipping fields. Upload. Then fill all 4. Then none. | Partial input shows a clear message (or is accepted according to the requirement). All 4 and none are accepted. Saved values are shown on the edit page. | Medium | Validation |
| TC-20 | Same rules on every screen | Repeat the price and stock tests on the Edit page and in the quick-update popup. | The same values are rejected on every screen, with similar clear messages. | High | Consistency |
