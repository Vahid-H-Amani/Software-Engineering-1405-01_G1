---
team: S5B      # filled in by the course staff
doc: srs
version: "1.0"      # 1.0 is the Phase 3 document; every later change raises it (section 11)
---

# Software Requirements Specification — S5B Reviews, Media & Trust

<!--
How to fill in this file
- Each section names the part of the Phase 3 document that moves into it. Move that content together with the fixes your coach asked for.
- Keep every Phase 3 ID unchanged: US-01, FR-01.2, NFR-01.1, AS-01, DE-01, OQ-01. To point to another team's item, put its team code first: S4:FR-01.2, S2:N-03.
- Keep the numbered section headings (##) and the table header rows exactly as they are; `python scripts/se.py check` and CI check them. The content can be in Persian or English.
- The Phase 3 member list, meeting reports, contribution table and AI statement do not go into this file.
- Writing rules for IDs, tables and diagrams: docs/guides/writing.md.
- Comments like this one are not shown on GitHub. You can keep them or delete them.
-->

## 1. Introduction

### 1.1 Purpose

This service is responsible for storing multimedia, storing ratings and reviews, viewing ratings and reviews, receiving damage reports from end-users,
notifying the corresponding services when damage reports arrive, reporting average ratings to some services, displaying reviews and ratings, and verifying reviews.

### 1.2 Service boundary


| Part | Items |
| --- | --- |
| We own | [View details](#we-own) |
| We do not own (with the owning service) | [View details](#we-do-not-own) |
| We provide to others | [View details](#we-provide-to-others) |

#### We own

| Row | Data | Description |
| --- | --- | --- |
| 1 | Uploaded media | Photo, audio, and panorama files that users upload in various services. |
| 2 | Media processing and storage | Secure upload of files, their storage, generation of different versions of media, and management of the background processing workflow. |
| 3 | Media processing status | Recording the processing status of files, retrying failed jobs, and moving repeatedly failed jobs to a separate queue. |
| 4 | Media privacy information | Extracting the time and location of photo capture and removing this information from the public version of the file before publication. |
| 5 | Media duplicate information | Identifying duplicate photos uploaded to the system. |
| 6 | User comments | Recording and maintaining user comments about places, routes, and experiences they have attended. |
| 7 | Comment verification status | Identifying comments with attendance credibility and displaying verified comments separately from other comments. |
| 8 | Place ratings | Calculating and maintaining place ratings in a fair manner, especially for places with few comments. |
| 9 | Trust and fraud detection information | Identifying suspicious patterns such as sudden surges of comments and suspicious account activity. |
| 10 | Content moderation | Applying automated moderation rules, managing suspicious cases, referring to a human arbitration queue, and determining the display or hiding status of content. |
| 11 | Organizers | Evaluating and maintaining credibility information of event organizers for provision to the events service. |
| 12 | Verified place features | Information that users record and verify about place features, such as wheelchair accessibility. |
| 13 | User damage reports | Receiving and managing user reports about damage to historical monuments and sending them to the monument owner service. |

#### We do not own

| Row | Data or capability | Owning service |
| --- | --- | --- |
| 1 | Core place information, unique place identifiers, and their geographic information | Facilities and Transportation (base service) |
| 2 | Information on roads, accommodations, and travel time between places | Facilities and Transportation (base service) |
| 3 | Information on trips, itinerary stops, and confirmation of travelers' presence at stops | S2 — Group Trip Planner |
| 4 | Information on events, programs, participant registration, and confirmation of their attendance | S3 — Events and Experiences |
| 5 | Identity information and verified role of event organizers | S3 — Events and Experiences |
| 6 | Information on traversed routes, GPX files, and user traversal records | S4 — Nature Tourism, Status, and Safety |
| 7 | Information on safety programs, status announcements, and warnings for routes and places | S4 — Nature Tourism, Status, and Safety |
| 8 | Core information on historical monuments, monument records, and their official status | S7 — Heritage and History |
| 9 | Information on historical names, historical periods, and their relationship to places | S7 — Heritage and History |
| 10 | Information on historical documents, including source, date, and usage rights status of historical documents and images | S7 — Heritage and History |
| 11 | Content of travelogues, role-based narratives, and user memories | S8 — Narratives and Virtual Tours |
| 12 | Structure of virtual tour scenes, relationships between scenes, and conversion of panoramas into multilevel tiles specifically for tour display | S8 — Narratives and Virtual Tours |

#### We provide to others

| Row | Provided data or capability | Receiving service |
| --- | --- | --- |
| 1 | Capability for secure upload, processing, and storage of users' photos, audio files, and panoramas, and access to processed media | All services in the system |
| 2 | Calculated place ratings based on user comments | S1 — Atlas and Search |
| 3 | Calculated place ratings for use in trip planning | S2 — Group Trip Planner |
| 4 | Organizer credibility information for reviewing and evaluating programs | S3 — Events and Experiences |
| 5 | User reports about damage to historical monuments, for reviewing and updating the status of monuments | S7 — Heritage and History |

### 1.3 Out of scope

<!-- From Phase 3: the out-of-scope (Won't) list. What your team deliberately does not build this term, one item per line, with the reason. -->

- …

### 1.4 Glossary



| اصطلاح | تعریف | مالک تعریف |
| ---: | ---: | ---: |
| رسانه (Media) | فایل‌های تصویری، صوتی و پانوراما که کاربران در سرویس‌های مختلف بارگذاری می‌کنند. | S5 |
| نظر (Review) | دیدگاه و تجربه‌ای که کاربر درباره یک مکان، مسیر یا برنامه پس از حضور واقعی در آن ثبت می‌کند. | S5 |
| مجوز نظر (Review Permit) | مجوزی امضاشده و یک‌بارمصرف که پس از تأیید حضور کاربر توسط سرویس مربوط صادر می‌شود و برای ثبت نظر ضروری است. | S2، S3، S4، S5 |
| اثبات حضور (Proof of Presence) | فرایند تأیید حضور واقعی کاربر در یک مکان، مسیر یا برنامه از طریق سرویس مالک اطلاعات حضور. | S2، S3، S4 |
| رسانه تکراری (Duplicate Media) | فایلی که محتوای آن با رسانه‌ای که قبلاً بارگذاری شده است یکسان یا تکراری تشخیص داده می‌شود. | S5 |
| امتیاز مکان (Place Rating) | امتیازی که بر اساس نظرهای تأییدشده کاربران برای یک مکان محاسبه می‌شود. | S5 |
| پالایش محتوا (Content Moderation) | فرایند شناسایی و مدیریت نظرها و رسانه‌های نامناسب، شامل بررسی خودکار و داوری انسانی. | S5 |
| داوری انسانی (Human Review) | بررسی موارد مشکوک توسط بازبین محتوا و تصمیم‌گیری درباره انتشار یا پنهان‌سازی آن‌ها. | S5 |
| نشانی امضاشده (Presigned URL) | نشانی موقتی و امن برای بارگذاری مستقیم فایل در فضای ذخیره‌سازی رسانه. | S5 |
| فراداده (Metadata) | اطلاعات مانند زمان ذخیره که داخل یک فایل می‌تواند پنهان شود | S5 |

### 1.5 References

<!-- The documents this specification relies on: the Phase 2 service description, the specifications of the services you depend on, and any other source you cite. -->

- …

## 2. Overall description

### 2.1 Background and need

<!-- From Phase 3: scenario, "background and need". The place of the service in the whole system, the problem it solves and who benefits from it. -->

### 2.2 Problem domain

<!-- From Phase 3: scenario, "problem domain". The roles that use the service, including other services that call it, followed by the main data, processes and limits. User stories use only the roles listed here. -->

| Role | Description |
| --- | --- |

### 2.3 Operational scenario

<!-- From Phase 3: scenario, "operational scenario". One real situation told as a short narrative: who the user is, what they want, what they do and what the result is. It shows at least one moment where the service gets data from, or gives data to, another service. Every important step appears in at least one user story. -->

### 2.4 Requirement sources

<!-- From Phase 3: information gathering. One row for the Phase 2 description, each case study and each interview. Name interviewees only as "User 1", "User 2". The Source field of each user story refers to a row of this table. -->

| Source | Type | Summary | Needs found |
| --- | --- | --- | --- |

## 3. User stories

<!--
From Phase 3: user stories. At least 8 stories that cover the three main work areas of the Phase 2 description and at least two roles. Copy the block below for each story.
- Goal: "As a <role>, I want <action> so that <benefit>". Split a story that joins two actions with "and".
- Flows: number the main steps. Number each exception flow after the step it leaves, such as 2a.
- Acceptance criteria: at least two, in Given-When-Then form. At least one covers an abnormal case, and every exception flow has one.
- Priority: Must, Should or Could. Source: a row of section 2.4.
-->

### US-01: Title

| Field | Value |
| --- | --- |
| Actor | |
| Goal | As a …, I want … so that … |
| Priority | |
| Dependencies | |
| Source | |

**Main flow**

1. …

**Exception flows**

- 2a. …

**Acceptance criteria**

1. Given …, when …, then …

## 4. State model

<!-- From Phase 3: the state model. Name the main entity of the service, then list every transition. The list of states is closed: every outcome, including failure and cancellation, has a name, and every state can be reached. Every row is covered by at least one functional requirement. A Mermaid state diagram may follow the table (docs/guides/writing.md). -->

Main entity: …

| Current state | Trigger | Next state | Requirement |
| --- | --- | --- | --- |

## 5. Functional requirements

<!--
From Phase 3: functional requirements. Copy the block below for each requirement and number it after the story it comes from: FR-01.1 and FR-01.2 come from US-01.
- Description: one sentence with SHALL or SHALL NOT, in one of the four EARS patterns: "The service SHALL …", "WHEN …, the service SHALL …", "WHILE …, the service SHALL …", "IF …, THEN the service SHALL …".
- One behavior per requirement. Words such as fast, appropriate or user-friendly cannot be tested; do not use them.
- Verification: Test, Demonstration, Inspection or Analysis.
-->

### FR-01.1: Title

| Field | Value |
| --- | --- |
| Description | |
| Trigger | |
| Preconditions | |
| Postconditions | |
| Inputs | |
| Outputs | |
| Priority | |
| Verification | |
| Related story | |

## 6. Non-functional requirements

<!--
From Phase 3: non-functional requirements, including constraints. Copy the block below for each requirement.
- Type: a quality characteristic such as Performance, Reliability, Security or Usability, or Constraint.
- Fit criterion: the condition that shows the requirement is met. For a quality it is usually a number, chosen for the real size of this course's system.
- The set includes at least: the behavior when a service you depend on is slow or unavailable, who may access which data and actions, how long personal data is kept (if the service keeps any), and the R&D question of the service as a measurable requirement.
-->

### NFR-01.1: Title

| Field | Value |
| --- | --- |
| Type | |
| Description | |
| Fit criterion | |
| Verification | |
| Rationale | |
| Priority | |
| Related story or source | |

## 7. Cross-service needs

<!--
From Phase 3: the cross-service needs table, with one new first column for the need ID (N-01, N-02, …). An ID is unique in this file and is never reused.
- Provider: the service or team code from catalog/services.yaml, such as S5 or C1.
- When needed: at request time, or on every change in the provider.
- Behavior when unavailable: stop and inform the user (fail-closed), or continue with less data (graceful degradation), and how.
- In Phase 2 description: Yes, or New need.
Other teams refer to a row as <your code>:N-01. In Phase 4, each row becomes one Contract request issue.
-->

| ID | Provider | Data or capability | When needed | Related to | Behavior when unavailable | In Phase 2 description |
| --- | --- | --- | --- | --- | --- | --- |

## 8. Traceability matrix

<!-- From Phase 3: the traceability matrix, one row per user story. A requirement that reaches no story or source, a story with no requirement and a story with no source must be reviewed or removed. The last column lists IDs from section 7. -->

| Story | Source | Functional requirements | Non-functional requirements | Cross-service needs |
| --- | --- | --- | --- | --- |

## 9. Validation

<!-- From Phase 3: validation results, one row for each problem found. Check is one of: validity, consistency, completeness, realism, verifiability, belongs to this service, single behavior. -->

| Check | Item | Problem found | Fix |
| --- | --- | --- | --- |

## 10. Assumptions, decisions and open questions

<!-- From Phase 3: the AS, DE and OQ table. Follow-up holds how an assumption will be confirmed, the reason for a decision, or who answers an open question and its status. A requirement that relies on one of these rows names its ID. -->

| ID | Type | Description | Related to | Follow-up |
| --- | --- | --- | --- | --- |

## 11. Change history

<!-- One row per version. After 1.0, every change raises the version in the front matter and names the IDs it changed, so dependent teams can see it. A removed requirement keeps its ID and block and is marked as removed. -->

| Version | Change | Reason |
| --- | --- | --- |
| 1.0 | Baseline from the Phase 3 document | — |
