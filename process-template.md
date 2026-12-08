# Process: [Process Name]

## Document Metadata

| Field | Value |
| :--- | :--- |
| **Document ID** | PROC-000 |
| **Version** | 1.0 |
| **Status** | Draft |
| **Process Owner** | [Role Title, e.g., Operations Manager] |
| **Effective Date** | YYYY-MM-DD |
| **Review Cycle** | [Annual / Quarterly / Every 6 Months] |
| **Repository Location** | Flat Root / Metadata Tags: `[Department]`, `[Process Area]`, `[Status]` |

---

## Purpose

State in one or two sentences the end-to-end outcome this process delivers across teams or systems.

## Scope

State where this process begins, where it ends, and which departments, systems, or records it covers.

## Trigger and Inputs

* **Trigger Event:** [What initiates the process, e.g., Completed intake form submitted / Monthly review date reached]
* **Primary Inputs:** [e.g., Request ticket, draft document, client record, work order]
* **Primary Systems:** [e.g., SharePoint, Notion, GitHub]

---

## Roles and Responsibilities

| Role | Responsibility in This Process |
| :--- | :--- |
| **[Initiator / Requester Role]** | Submits initial request and required source materials |
| **[Executor / Specialist Role]** | Prepares deliverable, updates metadata, and logs activity |
| **[Reviewer / Approver Role]** | Verifies accuracy, approves or returns for revision, and signs off |
| **[Process Owner Role]** | Maintains process rules, audits records, and resolves escalations |

---

## Process Stages

Follow each stage in order. Do not advance to the next stage until the exit criteria are met.

### Stage 1: Intake and Validation
* **Owner:** [Initiator / Executor Role]
* **Trigger:** [Trigger Event]
* **Actions:**
  1. Receive incoming request in `[System / Portal]`.
  2. Check that all required fields and attachments are complete.
  3. Assign a unique tracking ID and set metadata `Status = In Progress`.
* **Exit Criteria:** Request is complete, logged, and assigned to an owner.

### Stage 2: Execution and Drafting
* **Owner:** [Executor / Specialist Role]
* **Trigger:** Stage 1 marked complete
* **Actions:**
  1. Perform the required operational work or draft the deliverable using `[Standard Template / Tool]`.
  2. Save the working file in the flat repository with required metadata tags (`Owner`, `Category`, `Status`).
  3. Notify `[Reviewer / Approver Role]` that the item is ready for review.
* **Exit Criteria:** Working output is saved in the repository and submitted for review.

### Stage 3: Review and Approval Gate
* **Owner:** [Reviewer / Approver Role]
* **Trigger:** Notification of completed draft or deliverable
* **Actions:**
  1. Inspect the output against `[Quality / Compliance Standard]`.
  2. Record approval in `[System / Metadata Field]` if all checks pass, or return to Stage 2 with specific correction notes.
  3. Update metadata `Status = Approved` upon sign-off.
* **Exit Criteria:** Deliverable passes review with documented approval.

### Stage 4: Publication, Handoff, and Archival
* **Owner:** [Executor / Process Owner Role]
* **Trigger:** Stage 3 marked `Approved`
* **Actions:**
  1. Publish or distribute the final output to `[Target Audience / System]`.
  2. Update `Effective Date` and set metadata `Status = Active`.
  3. Retain the approval record and version log in `[Flat Repository / Audit Log]` per retention rules.
* **Exit Criteria:** Final output is live, stakeholders are notified, and audit trail is complete.

---

## Exceptions and Escalations

* **Incomplete Intake (Stage 1):** Return the request to the initiator within `[1 business day]` listing missing items.
* **Failed Review (Stage 3):** Reopen Stage 2, log required fixes, and re-submit within `[2 business days]`.
* **Blocked or Overdue Item:** Escalate to `[Process Owner Role]` if any stage exceeds `[X business days]`.

## Expected Result

* **End State:** The deliverable or workflow is approved, active, and traceable from intake to completion.
* **Audit Record:** Saved in flat repository with `Status = Active`, `Owner`, and `Effective Date` populated.

## Revision History

| Version | Date | Author | Summary of Changes |
| :--- | :--- | :--- | :--- |
| 1.0 | YYYY-MM-DD | [Author Name / Role] | Initial release |
