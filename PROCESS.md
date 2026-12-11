# Our Process

## Choosing a Process

| Question | Student Task Tracker | Campus Lost and Found System |
|---|---|---|
| Are requirements fixed and well understood? | No | No |
| Could a failure harm people or break the law? | Low risk | Possible privacy concerns |
| Will requirements change as users try it? | Yes | Yes |
| Can users give us feedback often? | Yes | Yes |
| Will it run as a live online service? | Yes | Yes |

## Our Decision

We will use: Scrum with DevOps habits, with 2-week sprints.

### Why it fits our project

Scrum is suitable for the Campus Lost and Found System because its features can be developed and improved in small steps. User feedback can help identify which features are useful for students. DevOps habits will help us test the application regularly and identify problems early.

Since the system may handle personal information, we will also consider privacy and security when developing its features.

## Sprint Dates (Sample)

- Sprint 1: December 18, 2026 - December 31, 2026
- Sprint 2: January 1, 2027 - January 14, 2027

## Risk Review

### A. Student Task Tracker

| Risk (from AI) | Agree / Disagree / Unsure | Our reason |
|---|---|---|
| Tasks and deadlines may not save correctly. | Agree | Incorrect saving could cause students to lose their task information. |
| Users may forget to update their tasks. | Agree | Students need to regularly update their task lists. |
| Development may take longer than expected. | Agree | Unexpected technical problems could delay development. |
| The interface may be difficult to understand. | Agree | A confusing interface may discourage students from using the application. |
| Data may be lost due to database problems. | Agree | Database errors could result in lost student records. |
| Student information may be exposed. | Agree | Personal information must be properly protected. |
| Notifications may fail or arrive late. | Agree | Students might miss important deadlines if notifications do not work. |
| The team may struggle to divide development work. | Disagree | This is less applicable because the project is being completed individually. |

### B. Campus Lost and Found System

| Risk (from AI) | Agree / Disagree / Unsure | Our reason |
|---|---|---|
| Duplicate or fake lost-item reports may be submitted. | Agree | Users could submit inaccurate or repeated reports. |
| Students may provide incomplete item descriptions. | Agree | Missing details could make it difficult to identify belongings. |
| Development may take longer than expected. | Agree | Unexpected problems could affect the development schedule. |
| Personal information may be exposed through reports. | Agree | Reports may contain private information that should not be publicly displayed. |
| Someone may falsely claim ownership of a found item. | Agree | A person could claim an item that does not belong to them. |
| Uploaded item photos may consume too much storage. | Agree | Images require storage space and proper file management. |
| Students may not regularly use the system. | Agree | Students may not know about the system or may prefer existing reporting methods. |
| Lost items may be incorrectly marked as returned. | Agree | Incorrect status updates could cause confusion about an item's availability. |

## Additional Risk Identified

**Risk:** Students may falsely claim that a reported lost item belongs to them.

**Reason:** The system may not have a reliable way to verify ownership, which could result in belongings being handed to the wrong person.

## Top 3 Risks and Mitigation

| Priority | Risk | How to reduce it |
|---|---|---|
| 1 | False ownership claims | Require claimants to provide specific identifying details that are not publicly displayed. Have authorized personnel verify the claim before releasing the item. |
| 2 | Personal information exposure | Limit personal information displayed in public reports and restrict access to sensitive details. |
| 3 | Fake or duplicate reports | Add report validation and allow authorized personnel to review suspicious submissions. |

## Data Privacy Act (RA 10173)

The Campus Lost and Found System may collect personal information such as names, contact details, and item descriptions.

To protect users, the system should:

- Collect only necessary personal information.
- Avoid displaying private contact information publicly.
- Restrict access to sensitive information.
- Obtain appropriate consent before collecting personal information.
- Provide a way to correct or remove personal information when appropriate.
