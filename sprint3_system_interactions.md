# Sprint 3: System Interactions — Users, Internal Components and External Services

| | |
| :--- | :--- |
| **Module** | UFCFTR-30-3 Distributed and Enterprise Software Development |
| **Use Case** | Use Case 1: Producer Product Listing and Inventory Management |
| **Author** | Tauhid Adhikari |
| **Student ID** | 24054998 |
| **Sprint** | Sprint 3 |
| **Related Artefacts** | `Product Registration.bpmn`, `Inventory Management.bpmn`, Camunda Forms (`*.form`), `SD_MODEL.svg`, `SR_MODEL.svg` |

---

## 1. Overview

This document sets out how users, internal platform components, and external services interact across Use Case 1 (*Producer Product Listing and Inventory Management*). Each interaction listed below corresponds to the pools, lanes, user forms, FEEL script tasks, and Zeebe job definitions committed in `Product Registration.bpmn` and `Inventory Management.bpmn`.

---

## 2. User Interactions

All direct user input is captured through Camunda Tasklist forms inside the **Producer Interaction** lane of each process.

### 2.1 Producer

| Process | User Task | Form File (`formId`) | Process Variables Captured | Role in Workflow |
| :--- | :--- | :--- | :--- | :--- |
| **Product Registration** | `Submit Product Information` | `Submit Product Information.form` (`Form_1jj2m3p`) | `productName`, `description`, `category`, `price`, `quantity`, `availableFrom`, `availableUntil`, `farmOrigin`, `harvestDate`, `bestBefore`, `allergens`, `organicClaimed`, `certificationNumber` | Captures initial batch details from the producer (i* dependency **D1**). |
| **Product Registration** | `Correct Product Information` | `Correct Product Information.form` (`Form_9wsjj3w`) | Same 13 listing variables | Lets the producer amend invalid entries when `productValid` is `false`. |
| **Product Registration** | `Correct Certification Details` | `Correct Certification Details.form` (`Form_1el9ivm`) | `productName`, `certificationNumber` | Allows the producer to fix an invalid licence number without re-entering the full product form. |
| **Inventory Management** | `Submit Inventory Update` | `Submit Inventory Update.form` (`Form_1ha0oc0`) | `productId`, `stockQuantity`, `availableFrom`, `availableUntil` | Submits updated stock counts and availability dates (i* dependency **D4**). |
| **Inventory Management** | `Correct Inventory Details` | `Correct Inventory Details.form` (`Form_ukp2ll5`) | Same 4 inventory variables | Lets the producer fix negative stock or invalid date ranges when `updateValid` is `false`. |

### 2.2 Compliance Officer and Buyer

* **Compliance Officer:** In the i* SD and SR models (**D13**, **D14**), a Compliance Officer handles cases where automated certification checks fail or remain inconclusive. In the current `Product Registration.bpmn`, service failures stop at `Verification Pending` (`productStatus = "PENDING_VERIFICATION"`) after notifying the producer, so the manual officer task remains an unimplemented extension noted in `Sprint 2 Remaining Tasks`.
* **Buyer:** Buyers have no interactive tasks in Use Case 1. They view the resulting catalogue state (`productStatus` values `PUBLISHED`, `AVAILABLE`, `OUT_OF_STOCK`, or `OUT_OF_SEASON`), which supports **D6** and **D7**.

---

## 3. Internal Component Interactions

Within the **Marketplace System** lanes, the Camunda 8 (Zeebe) engine delegates work to two kinds of internal components: in-engine FEEL script tasks for validation and state updates, and Zeebe service task workers for externalised actions.

### 3.1 FEEL Script Tasks (In-Engine Logic)

| Process | Script Task (`ID`) | FEEL Expression | Output Variable | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Product Registration** | `Validate Product Information` (`Activity_17euk4s`) | `=price > 0 and quantity >= 0 and date(availableUntil) >= date(availableFrom) and (organicClaimed = false or certificationNumber != null)` | `productValid` | Checks mandatory pricing, stock, date order, and licence presence before publication. |
| **Product Registration** | `Record Pending Verification` (`Activity_06055s9`) | `="PENDING_VERIFICATION"` | `productStatus` | Records a held status when the external certification check raises an error. |
| **Product Registration** | `Publish Product` (`Activity_0fyfj8m`) | `="PUBLISHED"` | `productStatus` | Marks validated listings as published (**D2**). |
| **Inventory Management** | `Validate Inventory Update` (`Activity_0sswmoe`) | `=stockQuantity >= 0 and date(availableUntil) >= date(availableFrom)` | `updateValid` | Rejects negative stock figures and inverted availability dates. |
| **Inventory Management** | `Check Seasonal Availability` (`Activity_18d7c5b`) | `=today() >= date(availableFrom) and today() <= date(availableUntil)` | `withinSeason` | Evaluates whether the current date falls inside the product's seasonal window. |
| **Inventory Management** | `Set Product Available` / `Set Product Out of Stock` / `Set Product Out of Season` | `="AVAILABLE"` / `"OUT_OF_STOCK"` / `"OUT_OF_SEASON"` | `productStatus` | Updates availability status after checking stock and seasonal dates. |

### 3.2 Zeebe Service Task Workers

| Service Task (`ID`) | Job Type (`taskDefinition`) | Input Variables Read | Action Performed |
| :--- | :--- | :--- | :--- |
| `Notify Producer of Verification Delay` (`Activity_1pck7oj`) | `notify-producer` | `productName`, `certificationNumber`, `productStatus` | Sends a delay notice to the producer when external verification fails, so the submission is not lost. |
| `Save Inventory Changes` (`Activity_1df29fa`) | `save-inventory` | `productId`, `stockQuantity`, `availableFrom`, `availableUntil` | Persists validated inventory updates before status routing takes place. |

---

## 4. External Service Interactions

When a producer claims organic certification (`organicClaimed = true` at gateway `Gateway_0dmhuls`), the process interacts with the external **Organic Certification Service** pool (`Participant_144tysd` in `Product Registration.bpmn`), corresponding to i* dependencies **D11** and **D12**.

1. **Verification Call:** The service task `Verify Organic Certification` (`Activity_1vda5is`) creates a Zeebe job of type `verify-certification` containing `certificationNumber` and `productName`.
2. **Normal Outcomes:** The worker checks the external or simulated registry and routes through `Certification Valid?` (`Gateway_14obebb`):
   * If valid, the process moves to `Publish Product` (`productStatus = "PUBLISHED"`).
   * If invalid, the process returns to `Correct Certification Details` (`Form_1el9ivm`).
3. **Failure Handling:** If the external service is unavailable or times out, the worker raises BPMN error `Error_1n83990`, which is caught by the attached error boundary event (`Event_0jbvl7c`). Instead of failing the process or publishing an unverified organic claim, the workflow runs `Record Pending Verification` (`productStatus = "PENDING_VERIFICATION"`), calls `notify-producer`, and ends at `Verification Pending` (`Event_0vurh5t`).
