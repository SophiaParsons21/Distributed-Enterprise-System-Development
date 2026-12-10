## 1. Purpose

Task 1 and Task 2 are really one project split into two stages. In Task 1, we built and automated the core processes. Task 2 turns them into a full enterprise product. This document walks through what carries over, what each piece turns into, how the final product plugs into it, and what's still missing.

---

## 2. What we're carrying forward

| Task 1 component | Where it is | What it does in Task 2 |
| :--- | :--- | :--- |
| Two executable BPMN processes | `Product Registration.bpmn`, `Inventory Management.bpmn` | These run the workflow. The app doesn't hard-code the steps for listing a product or updating stock. It just starts these processes, so the business flow stays visible in Camunda and is easy to change there. |
| Five Camunda Forms | `Submit Product Information.form`, `Correct Product Information.form`, `Correct Certification Details.form`, `Submit Inventory Update.form`, `Correct Inventory Details.form` | These are the screens producers fill in. We can keep using them in Camunda Tasklist, or rebuild them in the Task 2 front end. As long as the field keys stay the same, the processes don't need touching. |
| FEEL script tasks | Validate Product Information, Validate Inventory Update, Check Seasonal Availability, Publish Product, Record Pending Verification, Set Product Available / Out of Stock / Out of Season | These hold the business rules. Each one stands on its own, so they could later move into a DMN decision table. That would let non-developers tweak validation rules without opening the process. |
| Service tasks with job types | `verify-certification`, `notify-producer`, `save-inventory` | Each job type is effectively a promise that a separate service will do the work. The three services are a certification registry client, an email notification service and a service that saves product and inventory data. |
| Error event | `CERTIFICATION_SERVICE_UNAVAILABLE` on Verify Organic Certification | If the certification registry is down, the real client has to throw exactly this error code. The process already knows how to handle it by sending the product down the "pending verification" path. |
| Process variables | Set by forms and script tasks | These define what data the Task 2 database and API need to handle (see section 3). |
| Saved Camunda test cases | R1–R5 (Product Registration), I1–I4 (Inventory Management) | A ready-made regression suite. Whenever a process changes in Task 2, we re-run these to make sure nothing has broken. |

---

## 3. The data the system relies on

The forms, script tasks and gateways all use the same variable names. Those names are effectively the agreed "shape" of the data, and the Task 2 API and database should follow them.

| Variable | Type | Set by | Used by |
| :--- | :--- | :--- | :--- |
| `productName`, `description`, `category`, `farmOrigin`, `allergens` | string | Submit / Correct Product Information form | Validation, catalogue display |
| `price`, `quantity` | number | Product forms | Validation |
| `availableFrom`, `availableUntil`, `harvestDate`, `bestBefore` | date (`YYYY-MM-DD`) | Product and inventory forms | Validation, seasonal check |
| `organicClaimed` | boolean | Product form | Organic Certification Claimed? gateway |
| `certificationNumber` | string | Product / certification forms | `verify-certification` service |
| `certificationValid` | boolean | `verify-certification` service | Certification Valid? gateway |
| `isValid` | boolean | Validate Product Information | Product Details Valid? gateway |
| `productId`, `stockQuantity` | string, number | Inventory forms | Inventory validation, Stock Available? gateway |
| `updateValid`, `withinSeason` | boolean | Inventory script tasks | Inventory gateways |
| `productStatus` | string: `PUBLISHED`, `PENDING_VERIFICATION`, `AVAILABLE`, `OUT_OF_STOCK`, `OUT_OF_SEASON` | Status script tasks | Buyer catalogue visibility |

---

## 4. How it all fits together in Task 2

- **Kicking things off:** when a producer clicks "List a product" or "Update stock" in the marketplace, the front end calls the Camunda REST API to start the right process. What they typed is passed in as process variables.
- **Producer tasks:** anything a producer needs to do, such as fixing a mistake, shows up in Camunda Tasklist or directly in the marketplace app through the Tasklist API. Either way, it uses the existing forms or the same field keys.
- **Background workers:** small services listen for the three job types. They do the real work, which means checking the certification registry, sending emails and saving to the database. Then they send results such as `certificationValid` back to the process.
- **What buyers see:** the catalogue checks `productStatus` to decide whether a product is shown. This ties back to *Display Product Catalogue* and the *Inventory Available?* decision in the strategic BPMN.

---

## 5. What still needs doing

- **The workers don't exist yet.** The three service tasks are set up with job types, but in testing we just completed them by hand in Camunda's Test tab. Task 2 needs real code for each one.
- **The two processes aren't connected.** Inventory Management expects a `productId`, but Product Registration never creates one. In Task 2, *Publish Product* should save the product to a database and hand back its ID, so stock updates point to a product that actually exists.
- **Some names are inconsistent.** Validation results are called `isValid` in one place and `updateValid` in another. A few category values also came out oddly, such as `valuevegetables` and `value3dairy`. We should tidy these up before building the database and API.
- **No compliance review yet (TR-04).** The i* models include a Compliance Officer, but at the moment a failed certification just stops at *Verification Pending*. Task 2 should add a review step for that role.
- **Seasonal status can go stale (TR-08).** Right now, a product's seasonal status only updates when the producer submits something. Task 2 should add a process that runs on a timer and re-checks availability every day.
- **We don't know who started a process.** There's no login yet, so the processes can't record which producer is behind them. Task 2 needs producer login, with the producer's ID passed in as a variable.

---

## 6. Why this will be easy to maintain

- Names match the business. Processes, tasks and variables are named for what they mean, so it's easy to trace them back to the i* and strategic models (see `sprint3_consistency_traceability.md`).
- Each part has one job. Forms handle input, script tasks handle rules and job types handle anything external. You can change one without rewriting the others.
- Changes are safe to make. Processes and forms are versioned in both Camunda and this repository. The saved tests also cover every main path and every exception path, so any change in Task 2 can be checked against how things work today.

---
