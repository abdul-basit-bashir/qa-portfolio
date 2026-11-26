# Test Plan - Demo Shop (fictional web shop)

## 1. Purpose
Describe how the "Business" side of a fictional web shop (product creation, product list, dashboard and profile pages) is tested.

## 2. Scope
**In scope**
- Add Product page (form fields, validation, photos, categories)
- Products page (list, search, filters, stock buttons, make inactive / active, delete)
- Dashboard (banners, quick actions)
- Profile pages (business details, location, hours, delivery, banking)

**Out of scope**
- Orders page
- Statistical data on the dashboard (sample data)
- Performance and security testing

## 3. Approach
- Manual functional testing in phases (page by page).
- Test case design techniques: required fields, boundary values (for example 255 and 256 characters), negative values, special characters, empty values.
- Exploratory testing after each phase.
- Consistency checks between pages (same rule, same message).
- Regression testing after every new release.

## 4. Environment
- Browser: Chrome (latest)
- Test account: one "Business" user (created for testing)
- Test data: products named with the prefix "QA" so that they can be found and deleted

## 5. Entry criteria
- A build is deployed on the test server.
- The test account can log in.
- Release notes are available (or the developer confirms which items were fixed).

## 6. Exit criteria
- All planned test cases have been run.
- No open defects with High severity.
- Fixed defects have been re-tested and marked as verified.

## 7. Defect handling
- Severity: High (blocks a main function or loses data), Medium (wrong behavior with a workaround), Low (cosmetic or small usability problem).
- Each defect has an ID, steps to reproduce, expected result, actual result, severity, environment and status (Open, Fixed, Verified, Reopened, Deferred).

## 8. Risks
- The build changes often, so tests have to be repeated.
- Features that use paid external services (for example barcode lookup) are limited by credits, so they are tested with a small, planned set of data.
- Features that send data to external AI services are not tested without approval.

## 9. Deliverables
- Test cases, defect list with evidence, a handover document with the current status and the next steps.
