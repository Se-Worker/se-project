# AI Usage Log
## Entry 1 - Week 2 Lab
## - Tool: GitHub Copilot Chat
## - What I asked:
Here is a student software project idea:
Project: Campus Lost and Found System
Problem:
Students sometimes lose personal belongings inside the campus and have difficulty finding them.
Users:
College students and school personnel who want to report or search for lost belongings.
Main features:
- Report lost items.
- Post found items with descriptions.
- Search and browse reported items.
List the 8 biggest risks for a team of 4-5 students building this in one semester.
Include:
- Technical risks
- People-related risks
- Schedule risks
- Legal and privacy risks
For each risk, explain why it might happen and its possible impact.
Keep the explanations simple and realistic for a college software engineering project.

## - What it gave me: 

| # | Risk | Why it might happen | Possible impact |
|---|---|---|---|
| 1 | **Requirements change during development** *(schedule)* | Students and staff may not agree at first on what details a listing needs or how claims should work. The project plan also recognizes that requirements are not yet fixed. | The team reworks features, delaying core functions such as reporting and searching. |
| 2 | **Too much scope for one semester** *(schedule)* | The team may add extras—such as photo uploads, messaging, maps, or notifications—before the basic system is reliable. | Important features remain unfinished, or the final system is rushed and buggy. |
| 3 | **Search and listing behavior is harder than expected** *(technical)* | Items may be described inconsistently, and useful search filters or photo handling can take more work than a basic form. | Students cannot find relevant listings, reducing the system’s usefulness. |
| 4 | **Integration or deployment problems** *(technical)* | Different team members may build separate parts with incompatible assumptions; deployment can also differ from local development. | Features work individually but fail together, or the team cannot deliver a usable live demo. |
| 5 | **Uneven workload or missed coordination** *(people)* | Team members have different schedules, experience, and availability; unclear ownership can leave tasks undone. | Work piles up near deadlines, quality suffers, and a few people may carry most of the project. |
| 6 | **Limited feedback from real users** *(people)* | Students and staff may be busy or may not try early versions. | The team may build confusing workflows or overlook what users need to search and report items. |
| 7 | **Personal information or identifying photos are exposed** *(privacy/technical)* | Reports might include names, contact details, locations, or photos that reveal more than intended; access controls may be overlooked. | Someone’s information or belongings could be misused, and users may lose trust in the system. |
| 8 | **Unclear rules for handling found property and data** *(legal/privacy)* | The team may not know campus policies for keeping, returning, or removing listings, or how long to retain user data. | The system could conflict with campus procedures, keep information longer than appropriate, or create disputes over item ownership. |

Using the project’s planned two-week Scrum sprints and regular testing can help surface changing requirements and integration issues early, but the team should agree on a small first-release scope and check campus policies before collecting personal information.

## - What was wrong or missing: 
**It missed four real-world usage and security risks specific to a Lost & Found app:**
- Fake claims (Security): Bad actors claiming high-value items that aren't theirs without ownership verification.
- Low adoption (Operational): The system fails if students stick to existing Facebook groups or guard desks.
- Spam & trolling (Moderation): Fake or prank listings flooding the platform without .edu login or moderation.
- Unsafe handoffs (Liability): Physical safety risks when strangers meet up without a designated campus drop-off point.
## - How I checked it: Gemini AI

## - Top 3 risks and ways to reduce it:

**1. Personal Information or Identifying Photos Are Exposed (Risk #7)Under RA 10173, exposing student names, contact numbers, or photos containing sensitive personal information (such as student ID numbers, addresses, or faces) without proper consent and safeguards violates the Principles of Proportionality and Security (Sections 11 & 20).   How to reduce it:Enforce Data Minimization (Proportionality): Only collect and display the bare minimum details needed to identify an item. Never show reporter names, emails, or phone numbers publicly.   Mask/Redact Sensitive Details: Automatically blur or instruct users to cover sensitive data on found IDs, wallets, or documents, or hide specific distinguishing details from public listings to double as ownership verification.Obtain Informed Consent: Add a clear, plain-language Privacy Notice and consent checkbox before users submit reports or upload photos (Section 12 & 16).**

**2. Unclear Rules for Handling Found Property and Data (Risk #8)RA 10173 strictly prohibits keeping personal data indefinitely (Section 11(e) / IRR Rule IV, Section 19(d)). Retaining resolved reports or unclaimed personal records longer than necessary creates legal liability and conflicts with campus security protocols.   How to reduce it:Set Automated Data Retention & Disposal: Automatically archive or purge personal data (reporter/claimer identities and contact details) once an item is claimed or after a set campus retention period (e.g., 30–60 days).Align with Campus Offices: Consult the Student Affairs Office, Campus Security, and your school's Data Protection Officer (DPO) early to align digital workflows with existing institutional policies.**

**3. Too Much Scope for One Semester (Risk #2)Overbuilding features (real-time chat, interactive maps, complex matching) for a single-semester project is the fastest path to an unfinished, buggy prototype—and extra features multiply privacy attack surfaces.How to reduce it:Lock a Strict MVP (Minimum Viable Product): Focus only on core flows first: Login -> Report Item -> Search/Filter -> Claim Request.Cut Non-Essential Complexity: Defer direct messaging and live GPS maps to future phases; rely on official campus email notifications and fixed campus drop-off locations (e.g., Security Desk) instead.**
