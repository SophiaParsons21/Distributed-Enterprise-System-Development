# Sprint 3: Cross-Model Consistency — i*, Strategic BPMN, Operational BPMN and Implementation

| | |
| :--- | :--- |
| **Module** | UFCFTR-30-3 Distributed and Enterprise Software Development |
| **Use Case** | Use Case 1: Producer Product Listing and Inventory Management |
| **Author** | Tauhid Adhikari |
| **Student ID** | 24054998 |
| **Sprint** | Sprint 3 |
| **Related Artefacts** | `SD_MODEL.svg`, `SR_MODEL.svg`, `Strategic-level BPMN.png`, `Product Registration.bpmn`, `Inventory Management.bpmn`, `Traceability.md`, `*.form`, `01`–`05` execution screenshots |

---

## 1. Purpose

This document checks consistency across all four modelling and implementation layers produced for Use Case 1: the i* Strategic Dependency and Strategic Rationale models (`SD_MODEL.svg`, `SR_MODEL.svg`), the Sprint 1 strategic process (`Strategic-level BPMN.png`), the two Sprint 2 operational BPMN models (`Product Registration.bpmn`, `Inventory Management.bpmn`), and the Camunda 8 (Zeebe) implementation artefacts in the repository. It builds on `Traceability.md` by adding the implementation layer required for Sprint 3 criterion 8.

---

## 2. Actor and Boundary Consistency

| i* Actor | Strategic BPMN | Operational BPMN Pool / Lane | Implementation Realisation |
| :--- | :--- | :--- | :--- |
| **Producer** (`Role`) | Producer pool | `Producer Interaction` lane in both BPMN models | Camunda Tasklist user forms (`Form_1jj2m3p`, `Form_9wsjj3w`, `Form_1el9ivm`, `Form_1ha0oc0`, `Form_ukp2ll5`). |
| **Marketplace Platform** (`Agent`) | Marketplace System pool | `Marketplace System` lane in both BPMN models | Zeebe engine FEEL script tasks and service task workers (`notify-producer`, `save-inventory`). |
| **Organic Certification Body** (`Agent`) | External Verification | `Organic Certification Service` black-box pool (`Participant_144tysd`) | Zeebe service task `Verify Organic Certification` (`verify-certification`) with error boundary `Error_1n83990`. |
| **Compliance Officer** (`Role`) | Not shown | Not modelled in `Product Registration.bpmn` | Deferred beyond `Verification Pending` (`PENDING_VERIFICATION`), as recorded in `Sprint 2 Remaining Tasks`. |
| **Buyer** (`Role`) | Downstream customer | Outside Use Case 1 lanes | Consumes resulting `productStatus` (`PUBLISHED`, `AVAILABLE`, `OUT_OF_STOCK`, `OUT_OF_SEASON`). |
| **Payment Gateway** (`Agent`) | Outside Use Case 1 | Not included | Belongs to order/checkout (Use Case 2). |

---

## 3. End-to-End Consistency Matrix (TR-01 to TR-10)

| ID | i* SD / SR Element | Strategic BPMN | Operational BPMN Element (`ID`) | Camunda Implementation & Evidence | Consistency Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TR-01** | `Submit Product Listing`; `Batch Listing Details` (**D1**) | `Submit Product Information`; `Maintain Product Catalogue` | `Product Registration.bpmn`: `Submit Product Information` (`Activity_0zax1ci`) | `Submit Product Information.form` (`Form_1jj2m3p`) capturing 13 variables (`productName`, `price`, `quantity`, `availableFrom`, `availableUntil`, etc.). Shown in `03-submit-product-information-form.png` and `05-form-input-variables.png`. | **Consistent** |
| **TR-02** | `Validate Listing Data`; `Data Accuracy` | `Maintain Product Catalogue` | `Validate Product Information` (`Activity_17euk4s`) → `Product Details Valid?` (`Gateway_1058w5z`) → `Correct Product Information` (`Activity_1s8l31h`) | FEEL script evaluates `=price > 0 and quantity >= 0 and date(availableUntil) >= date(availableFrom) and (organicClaimed = false or certificationNumber != null)` into `productValid`. Invalid cases open `Correct Product Information.form` (`Form_9wsjj3w`). | **Consistent** |
| **TR-03** | `Declare Licence Reference`; `Query Certification Registry`; `Licence Verified` (**D11**, **D15**) | `Maintain Product Catalogue` | `Organic Certification Claimed?` (`Gateway_0dmhuls`) → `Verify Organic Certification` (`Activity_1vda5is`) → `Certification Valid?` (`Gateway_14obebb`) | Zeebe job type `verify-certification`. Invalid certification routes to `Correct Certification Details.form` (`Form_1el9ivm`). | **Consistent** |
| **TR-04** | `Registry Availability` (**D12**); `Refer to Compliance Review` (**D13**, **D14**) | `Maintain Product Catalogue` | Boundary `Event_0jbvl7c` (`Error_1n83990`) → `Record Pending Verification` (`Activity_06055s9`) → `Notify Producer of Verification Delay` (`Activity_1pck7oj`) → `Verification Pending` (`Event_0vurh5t`) | FEEL script sets `productStatus = "PENDING_VERIFICATION"` and Zeebe worker `notify-producer` runs. Manual Compliance Officer user task is not yet added to the BPMN. | **Partially consistent** (fallback & notification implemented; officer task documented as pending) |
| **TR-05** | `Listing Published` (**D2**); `Index Listing in Catalogue`; `Publish After Validation` | `Maintain Product Catalogue`; `Display Product Catalogue` | `Publish Product` (`Activity_0fyfj8m`) → `Product Published` (`Event_1x8qlse`) | FEEL script sets `productStatus = "PUBLISHED"`. Verified in `01-product-registration-completed.png` and `02-process-variables-published.png`. | **Consistent** |
| **TR-06** | `Manage Stock Levels`; `Set Price & Quantity`; `Current Stock Levels` (**D4**) | `Update Seasonal Inventory`; `Maintain Product Catalogue` | `Inventory Management.bpmn`: `Submit Inventory Update` (`Activity_0dlx58k`) → `Validate Inventory Update` (`Activity_0sswmoe`) → `Update Valid?` (`Gateway_1xj89fe`) → `Save Inventory Changes` (`Activity_1df29fa`) | `Submit Inventory Update.form` (`Form_1ha0oc0`) and `Correct Inventory Details.form` (`Form_ukp2ll5`); FEEL validation sets `updateValid`; Zeebe worker `save-inventory` persists changes. Shown in `04-submit-inventory-update-form.png`. | **Consistent** |
| **TR-07** | `No Overselling`; `Current Stock Levels` (**D4**) | `Update Seasonal Inventory`; `Check Product Availability` | `Stock Available?` (`Gateway_10sarls`) → `Set Product Out of Stock` (`Activity_10vp2if`) | FEEL script sets `productStatus = "OUT_OF_STOCK"` when `stockQuantity = 0`. Atomic order-time stock reservation belongs to buyer checkout outside this workflow. | **Consistent within Use Case 1 scope** |
| **TR-08** | `Run Nightly Seasonal Check`; `Manage Stock Levels` | `Update Seasonal Inventory` | `Check Seasonal Availability` (`Activity_18d7c5b`) → `Within Availability Period?` (`Gateway_1lsj0j5`) → `Set Product Out of Season` (`Activity_184mbx6`) / `Set Product Available` (`Activity_0ivd208`) | FEEL script checks `=today() >= date(availableFrom) and today() <= date(availableUntil)` (`withinSeason`) and sets `productStatus` to `"OUT_OF_SEASON"` or `"AVAILABLE"`. Runs on producer update rather than a scheduled timer start event. | **Partially consistent** (logic implemented; nightly timer trigger noted in `Sprint 2 Remaining Tasks`) |
| **TR-09** | `Fair Catalogue Visibility` (**D3**); `Buyer Trust` (**D7**); `Good Seller Reputation` | `Maintain Product Catalogue`; `Display Product Catalogue` | Validation, verification, and status-setting paths across both BPMNs | Enforced indirectly through mandatory FEEL validation, certification checks before `PUBLISHED`, and accurate `OUT_OF_STOCK` / `OUT_OF_SEASON` statuses. | **Consistent (qualitative)** |
| **TR-10** | `Publish Without Checks` (rejected SR alternative) | Not included | No unvalidated publication path in `Product Registration.bpmn` | Deliberately excluded; `Validate Product Information` runs before every publication path. | **Consistent (rejected design choice)** |

---

## 4. Summary of Known Differences

Across all four layers, the core registration, validation, organic verification, and inventory update flows align directly. Two intentional or documented differences remain between the broader socio-technical design and the executable Sprint 3 processes:

1. **Compliance Officer Review (TR-04):** The i* models include a manual review task (**D13**, **D14**), whereas `Product Registration.bpmn` ends after setting `PENDING_VERIFICATION` and calling `notify-producer`. This keeps the workflow safe during registry outages without blocking execution, while leaving the human review step for future expansion.
2. **Nightly Seasonal Timer (TR-08):** The SR model includes a periodic `Run Nightly Seasonal Check` task. In `Inventory Management.bpmn`, the same `withinSeason` FEEL rule is executed whenever a producer submits an inventory update rather than on a daily timer trigger.
