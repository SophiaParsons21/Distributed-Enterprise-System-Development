# Distributed-Enterprise-System-Development

**Module:** UFCFTR-30-3 Distributed and Enterprise Software Development — Task 1
**Case study:** Bristol Regional Food Network – Digital Marketplace
**Use case:** Use Case 1 – Producer Product Listing and Inventory Management
**Team:** Sophia Parsons (24034865), Tauhid Adhikari (24054998), Lalit Dangi (24036158), Adrian Motor (24029831)

---

## Use case

A registered producer wants to list a new product on the marketplace. The producer submits the required product information, including product name, description, category, price, available quantity, availability period, farm origin and any relevant information such as harvest date, allergen details, organic certification and best-before date.

The system validates the submitted information. If mandatory information is missing or invalid, the producer is asked to correct the details. If organic certification is claimed, the certification information should be checked using an external or simulated verification service.

Once all required information has been successfully validated, the product is published and becomes available to customers. The producer can later update the product quantity and seasonal availability.

When stock reaches zero, the product should automatically become unavailable for new orders. If stock is replenished and the product is still within its seasonal availability period, it can become available again.

The flow should also consider what happens if the external verification service is unavailable or validation fails.

---

## Repository contents

### Sprint 1 – Strategic analysis and planning
| File | Description |
| :--- | :--- |
| `Product Backlog` | Initial product backlog and user stories |
| `business_process_analysis.md` | Analysis of major business processes and responsibilities |
| `functional_scope.md` | Scope of the two selected major functionalities |
| `requirements.md` | Functional and non-functional requirements |
| `Strategic-level BPMN.bpmn` / `.png` | Strategic BPMN model of the whole marketplace |

### Sprint 2 – Socio-technical and operational modelling
| File | Description |
| :--- | :--- |
| `SD_MODEL.drawio` / `.svg` | i* Strategic Dependency model (editable source and export) |
| `SR_MODEL.drawio` / `.svg` | i* Strategic Rationale model (editable source and export) |
| `Sprint_2_I_Star_Models.md` | Explanation of the i* models and dependency register (D1–D15) |
| `Traceability.md` | Traceability between i*, strategic BPMN and operational BPMN |
| `Sprint 2 Remaining Tasks` | Work carried into Sprint 3 |
| `01-` to `05-*.png` | Sprint 2 Camunda execution evidence |

### Sprint 3 – Implementation, integration and evaluation
| File | Description |
| :--- | :--- |
| `Product Registration.bpmn` / `.svg` | Executable operational process 1 (Camunda 8) |
| `Inventory Management.bpmn` / `.svg` | Executable operational process 2 (Camunda 8) |
| `Submit Product Information.form` | Camunda Form – producer submits a new product |
| `Correct Product Information.form` | Camunda Form – producer corrects invalid details |
| `Correct Certification Details.form` | Camunda Form – producer corrects the organic certificate number |
| `Submit Inventory Update.form` | Camunda Form – producer updates stock and season dates |
| `Correct Inventory Details.form` | Camunda Form – producer corrects an invalid inventory update |
| `Sprint 3 Screenshots/` | End-to-end execution evidence for every process path (R1–R5, I1–I4) |
| `sprint3_system_interactions.md` | Interactions between users, components and external services |
| `sprint3_consistency_traceability.md` | Consistency between i*, strategic BPMN, operational BPMN and implementation |
| `sprint3_legal_ethical_social_professional.md` | Legal, ethical, social and professional evaluation |
| `task2_integration_readiness.md` | How Task 1 components carry into the Task 2 product |
| `CONTRIBUTION_MATRIX.md` | Signed contribution matrix |

---

## How to run the processes

The processes target **Camunda 8 (SaaS)** and were deployed to the **UWE Frenchay 2026** environment (Camunda 8.9).

1. In **Camunda Web Modeler**, create a project and upload the two `.bpmn` files and the five `.form` files.
2. **Deploy the five forms first.** Open each form and click **Deploy**. The processes link to the forms by form ID, and the engine expects them to be deployed separately.
3. Open each process and click **Deploy** (choose *Only this resource*).
4. Open the **Test** tab of a process, choose the environment, and start an instance with input data. For example:
   - Product Registration:
     ```json
     {"productName":"Heritage Tomatoes","description":"Fresh vine tomatoes","category":"valuevegetables","price":3.5,"quantity":40,"availableFrom":"2026-11-01","availableUntil":"2026-12-31","farmOrigin":"Somerset","organicClaimed":false}
     ```
   - Inventory Management:
     ```json
     {"productId":"P001","stockQuantity":10,"availableFrom":"2026-11-01","availableUntil":"2026-12-31"}
     ```
5. Complete each user task through its form (above the task).

### Service tasks
The service tasks use these job types:

| Service task | Job type | Notes |
| :--- | :--- | :--- |
| Verify Organic Certification | `verify-certification` | Returns `certificationValid`. If the registry is unavailable, throws BPMN error `CERTIFICATION_SERVICE_UNAVAILABLE` |
| Notify Producer of Verification Delay | `notify-producer` | Notifies the producer that verification is pending |
| Save Inventory Changes | `save-inventory` | Persists the inventory update |

Worker code for these job types is planned for Task 2. During Task 1 testing they were completed in the Camunda **Test** tab: by completing the job with `certificationValid` set to `true` or `false`, or by triggering the error event for the unavailable path.

---

## Test scenarios

All scenarios were run end to end in Camunda and saved as Camunda test cases. Screenshots are in `Sprint 3 Screenshots/`.

| ID | Process | Scenario | Expected end |
| :--- | :--- | :--- | :--- |
| R1 | Product Registration | Valid, not organic | Product Published |
| R2 | Product Registration | Invalid details, then corrected | Product Published (via Correct Product Information) |
| R3 | Product Registration | Organic, certificate valid | Product Published (via Verify Organic Certification) |
| R4 | Product Registration | Organic, certificate invalid, then corrected | Product Published (via Correct Certification Details) |
| R5 | Product Registration | Certification service unavailable | Verification Pending |
| I1 | Inventory Management | Stock available within season | Product Available |
| I2 | Inventory Management | Stock is zero | Product Out of Stock |
| I3 | Inventory Management | Dates outside the season | Product Out of Season |
| I4 | Inventory Management | Invalid update, then corrected | Product Available (via Correct Inventory Details) |


## Team and contributions

See `CONTRIBUTION_MATRIX.md` for each member's agreed contribution and signatures.

---

