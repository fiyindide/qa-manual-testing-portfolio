# QA Manual Testing Portfolio — Oasis Financial Services

**Author:** Fiyinfoluwa Dideoluwa  
**Certification:** ISTQB Certified Tester — Foundation Level (BCS)  
**Standard:** IEEE 829 — Standard for Software Test Documentation  
**Context:** Produced during formal QA training at LSIT Consulting Limited (Lagos, Nigeria)

> All third-party names and personal contact details have been anonymised for public sharing. The application under test (Oasis Financial Services Database Application) was a training-environment system. No production data is contained in any document.

---

## Overview

This repository demonstrates competency in **manual QA documentation, test planning, and traceability** across the full System Integration Test (SIT) and User Acceptance Test (UAT) lifecycle. The artefacts follow IEEE 829 standards and cover a Microsoft Access database application built to automate a mortgage brokerage firm's operations.

The testing lifecycle documented here covers three phases:

| Phase | Document | Description |
|---|---|---|
| UAT Planning | `UAT_TestPlan_OMA_Portfolio.docx` | Detailed Test Plan covering objectives, scope, approach, risks, schedule, and stakeholder responsibilities |
| System Integration Test | `OMA_SIT_Traceability_Matrix.xlsx` | SIT traceability matrix + 14 test script tabs covering Switchboard navigation and Forms input validation |
| User Acceptance Test | `UOMA_UAT_Traceability_Matrix..xlsx` | UAT traceability matrix + 35 test script tabs covering all four business processes |

---

## Documents

### 1. UAT Detailed Test Plan (`UAT_TestPlan_OMA_Portfolio.docx`)

A 17-section IEEE 829-compliant test plan for the UAT phase of the Oasis Financial Services Database Application. Covers:

- Test objectives, scope, and out-of-scope items
- Risk-based test approach with quality gates per test stage (Planning → Analysis → Design → Execution → Completion)
- Full test stage lifecycle: Planning, Analysis, Design, Execution, Completion
- Entry and exit criteria for UAT
- Defect severity classification (Critical / High / Medium / Low)
- Suspension and resumption criteria
- Test deliverables per stage
- Stakeholder responsibilities matrix
- Detailed project schedule with man-hour estimates
- Planning risks and contingencies
- Approval and sign-off framework

---

### 2. SIT Traceability Matrix (`SIT_Traceability_Matrix_Portfolio.xlsx`)

**Sheet 1 — Traceability Matrix:**  
Maps Test Segments → Test Conditions → Test Cases → Test Scripts → Execution Schedule across two test segments:

- **Segment 1 — Switchboard:** 7 test conditions covering all navigation controls (Main Switchboard, Lender/Solicitor/Survey, Agent/Client, Accountant/Vendor/Mortgage, Property/Contract/Staff, Address, Query)
- **Segment 2 — Forms:** 8 test conditions covering all input form field validation (Accountant, Address, Agent, CaseFile, Contract, EmployedClient, SelfEmployedClient, Form Controls)

**Tabs 2–15 — Individual Test Scripts:**  
Each tab contains a structured test script with:
- Test segment, condition, case, and script ID
- Test objective and execution precondition
- Execution dependency chain
- Step-by-step action table with Expected Result, Actual Result, Status, and Notes columns

---

### 3. UAT Traceability Matrix (`UAT_Traceability_Matrix_Portfolio.xlsx`)

**Sheet 1 — Traceability Matrix:**  
Maps Business Processes → Use Cases → Test Scenarios → Priority → Test Documents → Test Script IDs across four business processes:

| Process | Use Cases | Priority |
|---|---|---|
| 1. Add New Records | Create records for Lenders, Agents, Employed Clients, Self-Employed Clients, Accountants (approved and disapproved flows) | High |
| 2. Update Existing Records | Update records for all entity types (approved and disapproved flows) | High |
| 3. Find Existing Records | Find Employed Client and Self-Employed Client records | High |
| 4. Delete Records | Delete records via multi-level approval workflow (RM + DBA approval, partial approval, and rejection paths) | Low |

**Tabs 2–36 — Individual UAT Test Scripts:**  
Each tab contains a full UAT test script with:
- Business process ID, use case, and test scenario
- Execution precondition and postcondition
- Priority rating (H/M/L)
- Referenced test documents and impacted systems
- Step-by-step test execution table

---

## Skills Demonstrated

- **IEEE 829-compliant test documentation** — Detailed Test Plans, Traceability Matrices, Test Scripts
- **Test lifecycle management** — Full STLC coverage from planning through closure with quality gates
- **Risk-based testing** — Priority classification (High/Medium/Low), risk identification and mitigation
- **Traceability** — Requirements → Test Conditions → Test Cases → Test Scripts → Execution Results
- **Defect management** — Severity classification, suspension/resumption criteria, defect lifecycle
- **Stakeholder communication** — Test progress reporting, responsibilities matrix, sign-off framework
- **Test design techniques** — Functional testing, boundary value analysis, positive/negative scenarios, multi-path workflow coverage
- **UAT strategy** — Entry/exit criteria, real-world scenario validation, business process cycle testing

---

## Related Automation Projects

This manual testing portfolio complements the following automation framework repositories:

- **[WebUI Selenium Automation Framework](https://github.com/fiyindide/webUI-selenium-pytest-framework)** — Python · Selenium WebDriver · Pytest · Page Object Model · Applitools
- **[Postman API Automation Framework](https://github.com/fiyindide/postman-api-automation-framework)** — Postman · Newman CLI · REST APIs · JavaScript
- **[Invoice Visual Automation Framework](https://github.com/fiyindide/invoice-visual-automation)** — Python · Selenium · Pytest · Applitools Eyes · ImageTester

---

## Contact

**Fiyinfoluwa Dideoluwa**  
QA Automation Engineer | Atlanta, GA  
[LinkedIn](https://www.linkedin.com/in/fiyinfoluwa-dideoluwa-87b53a162/) · [GitHub](https://github.com/fiyindide) · deefiyinfoluwa@gmail.com
