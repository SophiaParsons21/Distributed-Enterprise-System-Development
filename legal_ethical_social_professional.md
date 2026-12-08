# Sprint 3: Legal, Ethical, Social and Professional Considerations

| | |
| :--- | :--- |
| **Module** | UFCFTR-30-3 Distributed and Enterprise Software Development |
| **Use Case** | Use Case 1: Producer Product Listing and Inventory Management |
| **Author** | Tauhid Adhikari |
| **Student ID** | 24054998 |
| **Sprint** | Sprint 3 |
| **Related Artefacts** | `requirements.md`, `Product Registration.bpmn`, `Inventory Management.bpmn`, `SD_MODEL.svg`, `SR_MODEL.svg`, Camunda Forms (`*.form`) |

---

## 1. Overview

This document sets out the legal, ethical, social, and professional considerations relevant to Use Case 1 (*Producer Product Listing and Inventory Management*) for Sprint 3 criterion 10. Each point is linked directly to the requirements, i* models, BPMN workflows, and Camunda forms in the group repository.

---

## 2. Legal Considerations

* **UK GDPR and Data Protection Act 2018 (`NFR-11`):** The marketplace collects producer details (`farmOrigin`, `certificationNumber`, and account credentials). In line with data minimisation principles, `Submit Product Information.form` (`Form_1jj2m3p`) and `Submit Inventory Update.form` (`Form_1ha0oc0`) collect only fields needed to validate, publish, and manage stock. Producer data must only be used for marketplace operations and kept under role-based access control (`NFR-09`).
* **Organic Certification and Trading Standards:** Under UK organic labelling rules, produce cannot be advertised as organic without valid certification. In `Product Registration.bpmn`, claiming `organicClaimed = true` requires a non-null `certificationNumber` and routes through `Verify Organic Certification` (`verify-certification`, i* **D11**). If the external registry is unavailable, the process records `PENDING_VERIFICATION` rather than publishing an unverified organic claim.
* **Consumer Protection and Food Information:** Accurate pricing, stock, allergen details (`allergens`), `harvestDate`, and `bestBefore` dates are required for food safety and fair trading. `Validate Product Information` (`Activity_17euk4s`) blocks listings with invalid prices (`price <= 0`), negative stock, or inverted availability dates (`availableUntil < availableFrom`) before they reach customers.

---

## 3. Ethical Considerations

* **Fair Catalogue Visibility (i* D3):** Producers rely on the platform to display verified listings fairly alongside competing suppliers. Validation rules in `Validate Product Information` and `Validate Inventory Update` apply uniform checks to every producer without preferential treatment or hidden ranking bias.
* **Honest Availability and Allergen Disclosure:** Allowing out-of-stock or out-of-season items to remain purchasable misleads buyers. `Inventory Management.bpmn` explicitly sets `OUT_OF_STOCK` when `stockQuantity = 0` and `OUT_OF_SEASON` when `today()` falls outside `availableFrom` and `availableUntil`. Capturing `allergens` on the product form supports informed and safe buyer choices.
* **Transparent Handling of Delays:** When the external certification service fails (`Error_1n83990`), `Notify Producer of Verification Delay` (`notify-producer`) informs the producer that their submission is held at `PENDING_VERIFICATION` rather than silently discarding their work.

---

## 4. Social Considerations

* **Market Access for Local Producers:** As modelled in the Producer SR boundary (`Wide Customer Reach`), the platform enables small farms and cooperatives to reach buyers beyond local physical markets.
* **Usability and Digital Inclusion:** In the SR model, structured data entry hurts `Low Admin Effort`. To reduce barriers for producers with varying levels of technical experience, the Camunda forms (`Form_1jj2m3p`, `Form_9wsjj3w`, `Form_1el9ivm`, `Form_1ha0oc0`, `Form_ukp2ll5`) split registration from inventory updates and provide targeted correction forms rather than forcing users to re-enter all fields after an error.
* **Consumer Trust in Sustainable Produce:** Enforcing organic verification and accurate origin details (`farmOrigin`, `harvestDate`) supports `Buyer Trust` (i* **D7**) and encourages confidence in certified local food supply chains.

---

## 5. Professional Considerations

* **BCS Code of Conduct and Engineering Integrity:** Design choices follow professional standards by prioritising public interest and data accuracy over speed. As shown in the SR evaluation, `Publish Without Checks` was rejected because unvalidated listings undermine data integrity and consumer safety.
* **Security and Access Control (`NFR-09`, `NFR-10`):** Production deployment requires authenticated producer sessions so users can only modify their own listings, alongside encrypted transport (HTTPS) and hashed credential storage.
* **Fault-Tolerant Process Design:** Relying on an external registry creates an availability risk (i* **D12**). Using an attached BPMN error boundary event (`Event_0jbvl7c`) ensures graceful degradation instead of unhandled process crashes.
* **Auditable Documentation and Version Control:** Keeping editable i* sources (`SD_MODEL.drawio`, `SR_MODEL.drawio`), BPMN models, Camunda forms, traceability records, and test screenshots in a shared GitHub repository provides an auditable trail across Sprints 1 to 3.
