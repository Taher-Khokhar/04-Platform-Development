# 01. ZCD Locked Principles

## 1. Document Purpose

This document defines the locked product principles for the Corgenta ZCD capability.

It is the first section of the final ZCD product documentation and should be treated as the baseline design authority for all subsequent detailed sections.

This section covers:

- ZCD purpose and scope
- locked terminology
- lifecycle stages
- version and release model
- governance submission model
- register relationship language
- table consistency rules
- MVP simplification rules
- read-only behaviour
- data quality guardrails

This document does not define every field, selector option or screen layout. Those are covered in later detailed documentation sections for Overview, Zones, Conduits, Interfaces & Data Flows, Dependencies, Access Paths, SLT Summary, and Review & Release.

---

## 2. Product Name and UI Naming

The user-facing module name is:

```text
Zones & Conduits Setup
```

The baseline object is:

```text
ZCD Baseline
```

The creation action is:

```text
Create ZCD Baseline
```

The creation modal subtitle is:

```text
Create a Zones & Conduits baseline for this project. Define ownership, target completion and scope context before starting the ZCD workflow.
```

Use the ampersand in user-facing UI titles where the screen uses the module name:

```text
Zones & Conduits
```

Use the full wording in narrative prose where it improves readability:

```text
Zones and Conduits
```

The abbreviation is:

```text
ZCD
```

## 3. ZCD Purpose

ZCD creates a controlled Zones & Conduits baseline for a project.

The ZCD Baseline defines the OT architecture context required before detailed Solution Risk Assessment. It captures:

- Zones
- Conduits
- Interfaces & Data Flows
- Dependencies
- Access Paths
- proposed SLT records
- SLT confidence and rationale
- assumptions
- baseline ownership
- lifecycle status
- version and release history

The released ZCD Baseline becomes controlled input to later project execution and risk activities.

ZCD is not the Solution Risk Assessment workspace. It prepares the architecture and proposed SLT context that later risk activities consume.

## 4. ZCD Scope

### 4.1 In Scope

ZCD includes:

- creation and management of a ZCD Baseline
- ownership and target completion capture
- Zone register
- Conduit register
- Interface/Data Flow register
- Dependency register
- Access Path register
- Zone setup workflow
- Conduit setup workflow
- proposed SLT capture for Zones
- proposed SLT capture for Conduits
- SLT confidence and rationale capture
- assumptions capture
- object-level Review Summary for Zones
- object-level Review Summary for Conduits
- consolidated SLT Summary
- ZCD submission for governance review
- governance approval and release
- versioning after release

### 4.2 Out of Scope

ZCD must not perform:

- risk scoring
- likelihood assessment
- impact assessment
- risk treatment
- countermeasure selection
- Solution CTL mapping
- SLC assessment
- SLC gap generation
- SLAC verification
- PEC
- detailed control compliance assessment
- Solution Risk Assessment
- detailed evidence review
- role-based review workflow inside every register
- workflow comments inside every table

Governance approval may release the ZCD Baseline, but this does not turn ZCD into a risk assessment module.

## 5. Locked Terminology

### 5.1 Execution Partner

Use Execution Partner as the standard user-facing term across ZCD for:

- execution partners
- external delivery partners
- external support organisations
- managed service providers
- integrators
- contractors involved in delivery or support

### 5.2 Execution Partner Label Set

| Concept | Locked label |
| --- | --- |
| Access by an external delivery or support organisation | Execution partner access |
| Dependency on an external delivery or support organisation | Execution partner dependency |
| Assumption relating to an external delivery or support organisation | Execution partner assumption |
| Indicator that an external delivery or support organisation is involved | Execution partner indication |
| Support by an external delivery or support organisation | Execution partner support |
| Remote access by an external delivery or support organisation | Execution partner remote access |
| Coordinator role | Execution Partner Coordinator |

Use singular Execution Partner in field labels.

Plural Execution Partners is acceptable in object names where the object represents a group, network or support function.

Examples:

- Field label: Execution partner access
- Object name: Execution Partners Remote Support DMZ Zone
- Object name: Execution Partners VPN Dependency

### 5.3 Terms That Must Remain Separate

Do not collapse different technical concepts into Execution Partner.

| Term | Keep separate? | Reason |
| --- | --- | --- |
| External connectivity | Yes | Technical or network connectivity beyond the expected boundary. |
| External dependency | Yes | Dependency on an external network, organisation, service or environment. |
| External organisation | Yes | Generic entity type; not always an Execution Partner. |
| Remote access | Yes | Access method or access condition; not an organisation type. |
| Cloud / hosted service | Yes | Service hosting model; not always an Execution Partner. |
| Manual process | Yes | Operational process; not an organisation type. |

Example:

- Remote access = Present
- Execution partner access = Present
- External connectivity = Present

These may all be true for the same record, but they are not the same field.

## 6. ZCD Lifecycle

ZCD uses three lifecycle stages:

1. Architecture
2. SLT Assessment
3. Review & Release

### 6.1 Architecture

Purpose:

Define the Zones, Conduits and supporting architecture registers.

Architecture includes:

- Zones
- Conduits
- Interfaces & Data Flows
- Dependencies
- Access Paths

### 6.2 SLT Assessment

Purpose:

Set proposed SLT, confidence and rationale for Zones and Conduits.

SLT Assessment includes:

- Zone Proposed SLT
- Conduit Proposed SLT
- SLT confidence
- SLT rationale
- Zone assumptions
- Conduit assumptions
- SLT Summary

### 6.3 Review & Release

Purpose:

Confirm and submit the completed ZCD Baseline for governance review and release.

Review & Release includes:

- Review Summary
- Release Package
- Highlights
- submission notes
- submission for governance review
- release state display
- released version history
- Create New Version action where allowed

## 7. Lifecycle Gating

Lifecycle progression is gated.

Users cannot move from Architecture to SLT Assessment if required Architecture content is incomplete.

Users cannot move from SLT Assessment to Review & Release if required SLT Assessment content is incomplete.

Therefore, the Review & Release page must not duplicate detailed Architecture or SLT completeness checks. Those checks are enforced before the user reaches the final stage.

Review & Release should focus on:

- review completion summary
- release package inventory
- baseline highlights
- submission notes
- submission and governance release workflow

## 8. Stage-Specific Object States

Use stage-specific state language. Do not reuse the same state labels across all lifecycle stages if the meaning changes.

### 8.1 Architecture State Labels

Use:

- Not started
- In setup
- Ready

| State | Meaning |
| --- | --- |
| Not started | Architecture setup has not started for the object. |
| In setup | Architecture details are being completed. |
| Ready | Architecture setup is complete for this stage. |

### 8.2 SLT Assessment State Labels

Use:

- Not started
- In assessment
- Assessed

| State | Meaning |
| --- | --- |
| Not started | SLT Assessment has not started for the object. |
| In assessment | Proposed SLT, confidence, rationale or assumptions are being completed. |
| Assessed | SLT Assessment is complete for the object. |

Do not show In setup during SLT Assessment.

### 8.3 Review & Release State Labels

Use only where object-level review completion is visible:

- In review
- Reviewed

| State | Meaning |
| --- | --- |
| In review | The object-level Review Summary is not complete. |
| Reviewed | The object-level Review Summary is complete. |

If lifecycle gating means the user can only enter Review & Release when all required reviews are complete, then all required Zones and Conduits should show Reviewed.

## 9. Stage Progress

Use the column label:

```text
Stage progress
```

Tooltip:

```text
Shows completion for the currently selected lifecycle stage only.
```

Stage progress must not be interpreted as total baseline progress unless explicitly stated.

Use percentage values where the design shows percentages.

Examples:

- 100%
- 76%
- 24%
- 0%

## 10. Baseline Versioning and Release State

A ZCD Baseline may have multiple versions.

The current UI design uses:

```text
Release state
```

Keep this label in the product documentation unless the UI design is formally changed.

Release state applies to the selected baseline version.

### 10.1 Version States

| State | Editable? | Meaning |
| --- | --- | --- |
| Not released | Yes | Version is being prepared and has not yet been released. |
| Submitted for Review | No | Version is locked and under governance review. |
| Sent Back | Yes | Governance returned the version for corrections and resubmission. |
| Released | No | Governance approval has released the version. |
| Superseded | No | A newer released version has replaced this version. |
| Archived | No | Version is retained for history only. |

### 10.2 Submission Rule

Submitting the ZCD Baseline locks the selected version and sends it for governance review.

The version cannot be edited while governance review is in progress.

If changes are required, the version must be sent back for resubmission before edits can be made.

### 10.3 Approval Equals Release

Governance approval and release are the same action.

For released versions, use:

```text
Approved and released by
Approved and released date
```

Do not show separate Approved by and Released by fields unless approval and release become separate workflow actions.

### 10.4 Create New Version Rule

The Create New Version action is available only when allowed by version state rules.

A new version is created from the latest released ZCD Baseline when changes are required after release.

The previous released version remains locked and unchanged.

The current design states that if any version has not been released, the Create New Version button is not displayed.

## 11. Overview Metadata Principles

The Overview tab displays baseline and selected-version metadata.

The design currently uses:

- Baseline Summary
- Lifecycle Progress
- Ownership & Planning

Keep these section names unless the UI design is formally changed.

### 11.1 Baseline Summary

Baseline Summary includes:

- ZCD name
- Version
- Release state
- Project
- Owner
- Scope note

### 11.2 Lifecycle Progress

Lifecycle Progress includes:

- Architecture
- SLT assessment
- Review & release

### 11.3 Ownership & Planning

Ownership & Planning includes:

- Target completion date
- Created by
- Created date
- Last updated

Where governance and release history is added later, it should be displayed consistently with the selected version state.

### 11.4 Conditional Display

If Scope note and Target completion date have not been set, do not display them in the Overview.

## 12. Relationship Terminology

Different relationship terms are intentional where the relationship meaning differs.

Do not force all tables to use the same generic terms.

### 12.1 Interfaces & Data Flows

Use:

- Source entity
- Target entity
- Linked conduit

| Term | Meaning |
| --- | --- |
| Source entity | Where the communication, access, service or data flow originates. |
| Target entity | Where the communication, access, service or data flow terminates. |
| Linked conduit | The Conduit that structurally carries or represents the Interface/Data Flow. |

### 12.2 Dependencies

Use:

- Affected object
- Dependency item
- Related interface/data flow
- Related access path

| Term | Meaning |
| --- | --- |
| Affected object | The Zone, Conduit, Interface/Data Flow, Access Path or other object affected by the dependency. |
| Dependency item | The object, service, process, organisation or capability being relied on. |
| Related interface/data flow | Contextual Interface/Data Flow related to the dependency. |
| Related access path | Contextual Access Path related to the dependency. |

### 12.3 Access Paths

Use:

- Related object
- Source entity
- Related interface/data flow

| Term | Meaning |
| --- | --- |
| Related object | The Zone, Conduit, Interface/Data Flow, Dependency or other object this access path is linked to. |
| Source entity | The person, team, account, service or Execution Partner initiating the access. |
| Related interface/data flow | Contextual Interface/Data Flow related to the access path. |

### 12.4 Linked Versus Related

Use Linked for structural model relationships.

Use Related for contextual supporting relationships.

| Term | Use when | Example |
| --- | --- | --- |
| Linked | Relationship is structurally part of the ZCD architecture model. | Interface/Data Flow has Linked conduit. |
| Related | Relationship gives useful context but is not the primary structure. | Dependency has Related access path. |

## 13. Indicator Value Model

Make indicator fields consistent.

For presence or absence indicators, use:

- Present
- Not present
- Unknown

Use Not applicable only where the field genuinely does not apply.

Avoid mixing the following in the same field family:

- Yes / No
- Required / Not required
- Present / Not present

Fields that should use the standard indicator model include:

- External connectivity
- Remote access
- Execution partner access
- Execution partner dependency
- Boundary crossing
- Boundary impact
- SLT impact
- Privileged access

Current placeholder examples may still show Required, Not required, Yes or No. The final product specification should normalise these to Present, Not present and Unknown where the field is an indicator.

## 14. Object Model Boundaries

### 14.1 Zones

A Zone groups SBS elements by operational function, ownership, boundary, exposure, segmentation and proposed SLT context.

Assets are out of scope for MVP ZCD.

Use SBS only.

### 14.2 Conduits

A Conduit connects exactly one Source Zone and one Target Zone in MVP.

Hub-and-spoke or shared service patterns are represented through multiple Conduits and global registers.

### 14.3 Interfaces & Data Flows

Interfaces & Data Flows are global ZCD records.

An Interface/Data Flow may be linked to one or more Conduits.

### 14.4 Dependencies

Dependencies are global ZCD records.

A Dependency may be related to Interface/Data Flow and Access Path records.

### 14.5 Access Paths

Access Paths are global ZCD records.

An Access Path captures how a person, team, account, service or Execution Partner accesses or supports a related object.

### 14.6 SLT Summary

SLT Summary is a consolidated management view of Proposed SLT records.

It is not the SLT evaluation workspace.

Zone and Conduit Proposed SLT steps remain the evaluation workspaces.

## 15. Review & Release Principle

The ZCD Baseline is submitted for governance review once it is ready.

Submission locks the version.

Governance may either:

- send the version back for resubmission
- approve and release the version

Approval and release are one action.

Released versions are read-only.

Post-release change requires a new draft version.

The primary pre-governance action is:

```text
Submit ZCD Baseline
```

The confirmation modal title is:

```text
Submit ZCD baseline?
```

The confirmation modal body is:

```text
Submitting this ZCD Baseline will lock the selected version and send it for governance review. It cannot be edited while governance review is in progress.
```

The notes field is:

```text
Submission notes (optional)
```

The primary modal button is:

```text
Submit Baseline
```

## 16. MVP Simplification Rules

For MVP, do not implement:

- role-based review status inside every ZCD register
- blocker severity models
- warning severity models
- carry-forward workflow
- risk assessment flags
- row drawers
- duplicate release validation screens
- governance comments inside every table
- SLC fields
- SLAC fields
- risk scoring fields

Use simple product states and direct navigation.

## 17. Data Quality Principles

### 17.1 Placeholder Data

Some screen examples are placeholders for developer implementation.

Users will be able to populate the tables with correct project-specific content.

The final documentation should still define the correct data rules so implementation does not hard-code bad examples.

### 17.2 Do Not Cross-Contaminate Table Values

Do not use Interface/Data Flow values as Dependency type values.

Incorrect Dependency type values:

- VPN
- Wired network
- Operational reporting
- Data exchange
- Remote access

Correct Dependency type values:

- Remote access dependency
- Time synchronisation dependency
- Authentication dependency
- Firewall / enforcement dependency
- Logging / monitoring dependency

### 17.3 Access Path Records Must Describe Access

Access Path names must describe access routes, not dependencies.

Correct:

- OT Engineering Team to PLC Network Access Path
- SecureOps Remote Access to SCADA Access Path

Incorrect:

- Shared Time Service Dependency
- Execution Partners VPN Dependency

### 17.4 Access Path and Dependency Links Must Match the Same Context

Access Path and Dependency records should link to the Interface/Data Flow that represents the same access, service or dependency context.

For example, remote access by an Execution Partner should link to the remote access Interface/Data Flow, not to a separate PLC process data flow unless that is genuinely the same relationship.

### 17.5 Zone and Conduit SLT Rationale Must Use the Correct Object Wording

Zone rationale must refer to the Zone.

Conduit rationale must refer to the Conduit.

Correct Conduit wording:

```text
SL 2 is proposed because the Conduit transfers OT monitoring data across a defined boundary using controlled services and segmentation expectations.
```

Incorrect Conduit wording:

```text
SL 2 is proposed because the Zone supports core OT control and monitoring functions.
```

### 17.6 Confidence and Rationale Must Not Contradict

If SLT confidence is High, the rationale must not say confidence is low.

Either lower the confidence or revise the rationale.

## 18. Conduit Duplicate Prevention Principle

Duplicate Conduits must be prevented based on relationship, not name.

Run the duplicate check when the user selects:

- Source Zone
- Target Zone
- Direction
- Conduit type

### 18.1 Hard Duplicate

Block when:

- Same Source Zone
- Same Target Zone
- Same Direction
- Same Conduit type
- Same active ZCD Baseline version
- Existing Conduit is not excluded or deleted

### 18.2 Possible Duplicate

Warn when:

- Same Source Zone and Target Zone but different Direction
- Reversed Source/Target pair
- Same Source/Target pair with related Conduit type
- Similar Conduit name
- Same linked Interface/Data Flow already mapped to another Conduit

Do not block purely on similar names.

## 19. Read-Only Behaviour

When the selected version state is one of the following, the workspace must become read-only:

- Submitted for Review
- Released
- Superseded
- Archived

Read-only behaviour includes:

- hide or disable create buttons
- disable table editing
- disable delete actions
- disable setup completion actions
- allow view, search and export where applicable

## 20. Final Locked Rule

ZCD creates, manages, submits and releases a controlled Zones & Conduits Baseline.

It prepares architecture and Proposed SLT context for Solution Risk Assessment.

It does not perform risk assessment, control mapping, SLC assessment or SLAC verification.

Execution Partner is the standard term for execution partners, execution partners, execution partners and execution partners.

The current UI uses Release state and Ownership & Planning; retain those labels unless formally changed.

Indicator fields should use Present, Not present and Unknown.

Submission locks the selected version for governance review.

Governance approval equals release.

Released versions are read-only and future changes require a new draft version.


---

# 02. Create ZCD Baseline and Overview

## 1. Document Purpose

This document defines the second part of the ZCD product documentation.

It covers the creation of a ZCD Baseline and the Overview tab for the selected ZCD Baseline version.

This section is aligned to the current UI design, which uses:

- `Create ZCD Baseline`
- `Zones & Conduits Setup`
- `Baseline Summary`
- `Lifecycle Progress`
- `Ownership & Planning`
- `Release state`

The current UI labels should be retained unless the design is formally changed.

---

## 2. Create ZCD Baseline

### 2.1 Purpose

The Create ZCD Baseline modal creates the initial baseline wrapper for the project.

It captures management metadata only. It does not define Zones, Conduits, Interfaces & Data Flows, Dependencies, Access Paths, SLT records or assumptions.

Those records are created later inside the ZCD workspace.

The modal answers:

- who owns the ZCD Baseline;
- whether there is a target completion date;
- what scope context should be recorded before the workflow starts.

### 2.2 Modal Title

```text
Create ZCD Baseline
```

### 2.3 Modal Heading

```text
Create ZCD baseline
```

### 2.4 Modal Subtitle

```text
Create a Zones & Conduits baseline for this project. Define ownership, target completion and scope context before starting the ZCD workflow.
```

### 2.5 Modal Fields

| Field | Required? | Control | Purpose |
| --- | --- | --- | --- |
| Owner | Yes | User/team selector | Defines the accountable owner for the ZCD Baseline. |
| Target completion date | No | Date picker | Records the intended completion date for planning and reporting. |
| Scope note | No | Textarea | Captures the baseline scope context before setup starts. |

### 2.6 Field Labels

Use the following labels:

- Owner*
- Target completion date (optional)
- Scope note (optional)

### 2.7 Field Placeholders

- Owner: Select owner
- Target completion date: Select a date
- Scope note: e.g. Covers OT zones, conduits, interfaces, dependencies and access paths for the Northfield Water Treatment Upgrade.

### 2.8 Character Limit

The Scope note field should support:

```text
0/600
```

This is enough for a practical scope statement without turning the field into a requirements document.

### 2.9 Modal Buttons

Use:

- Cancel
- Create Baseline

### 2.10 Date Picker Behaviour

The date picker behaviour is described in the shared date picker component documentation.

The ZCD modal does not need a custom date picker implementation.

## 3. Create ZCD Baseline Behaviour

### 3.1 Required Validation

The Create Baseline button remains disabled until an Owner is selected.

The following fields are optional:

- Target completion date;
- Scope note.

### 3.2 On Create

When the user selects Create Baseline, the system creates:

- a new ZCD Baseline record;
- Version 1;
- initial Release state;
- baseline ownership metadata;
- lifecycle progress metadata;
- created by/date metadata.

### 3.3 Initial System Values

| Field | Initial value |
| --- | --- |
| Version | 1 |
| Release state | Not released |
| Architecture | In progress |
| SLT assessment | Not started |
| Review & release | Not started |
| Created by | Current user |
| Created date | Current date |
| Last updated | Current date |

### 3.4 Navigation After Create

After successful creation, the user lands in the ZCD workspace on the Overview tab.

The workspace title is:

```text
Zones & Conduits Setup
```

The lifecycle stage shown first is:

```text
Architecture
```

### 3.5 What Not to Do

- Do not ask the user to upload documents in the Create ZCD Baseline modal.
- Do not capture detailed architecture records in this modal.
- Do not include SLT or risk fields in this modal.
- Do not include governance approval fields in this modal.

## 4. ZCD Workspace Context

### 4.1 Breadcrumb

The breadcrumb should show that the user is inside the project execution context and then inside the selected ZCD Baseline.

Example:

```text
Project List / PRJ-000041 / Solution Execution / ZCD-000001
```

### 4.2 Workspace Title

```text
Zones & Conduits Setup
```

### 4.3 Lifecycle Stepper

The lifecycle stepper uses:

- Architecture
- SLT Assessment
- Review & Release

The selected stage controls the behaviour and state labels of relevant tabs.

### 4.4 Workspace Tabs

The ZCD workspace uses the following tabs:

- Overview
- Zones
- Conduits
- Interfaces & data flows
- Dependencies
- Access paths
- SLT summary

Where the Review & Release stage is active, the workspace also presents:

- Review & release

### 4.5 Version Indicator

The design currently shows the active version as:

```text
Version: 1
```

This should be displayed in the workspace header area where required by the design.

## 5. Overview Tab Purpose

The Overview tab is the management summary for the selected ZCD Baseline version.

It should answer:

- what baseline this is;
- which project it belongs to;
- which version is selected;
- what the release state is;
- who owns the baseline;
- what scope has been recorded;
- where the baseline is in the lifecycle;
- what planning and activity metadata exists.

The Overview tab is not a technical register and should not duplicate the Zones, Conduits, Interfaces & Data Flows, Dependencies, Access Paths or SLT Summary tables.

## 6. Overview Layout

The current design uses three primary sections:

- Baseline Summary
- Lifecycle Progress
- Ownership & Planning

Keep these names unless the design is formally changed.

## 7. Baseline Summary

### 7.1 Purpose

Baseline Summary identifies the selected ZCD Baseline and selected version.

### 7.2 Fields

| Field | Example |
| --- | --- |
| ZCD name | ZCD-000001 • Northfield Water Treatment Upgrade ZCD Baseline |
| Version | 1 |
| Release state | Not released |
| Project | PRJ-000041 • Northfield Water Treatment Upgrade |
| Owner | OT Security Lead |
| Scope note | Covers OT zones, conduits, interfaces, dependencies and access paths for the Northfield Water Treatment Upgrade. |

### 7.3 ZCD Name Format

Use:

```text
<ZCD key> • <Project name> ZCD Baseline
```

Example:

```text
ZCD-000001 • Northfield Water Treatment Upgrade ZCD Baseline
```

### 7.4 Project Format

Use:

```text
<Project key> • <Project name>
```

Example:

```text
PRJ-000041 • Northfield Water Treatment Upgrade
```

### 7.5 Release State

The current UI label is:

```text
Release state
```

Keep this label.

Release state values include:

- Not released
- Submitted for Review
- Sent Back
- Released
- Superseded
- Archived

### 7.6 Scope Note Display

If Scope note has not been set, do not display the Scope note row.

Do not show an empty placeholder row.

## 8. Lifecycle Progress

### 8.1 Purpose

Lifecycle Progress shows the current completion state of the ZCD lifecycle.

It is a high-level lifecycle indicator, not a detailed validation report.

### 8.2 Lifecycle Rows

Use:

- Architecture
- SLT assessment
- Review & release

### 8.3 Example Initial State

When a ZCD Baseline is first created:

| Lifecycle area | State |
| --- | --- |
| Architecture | In progress |
| SLT assessment | Not started |
| Review & release | Not started |

### 8.4 Example Later State

After Architecture is complete and SLT Assessment has started:

| Lifecycle area | State |
| --- | --- |
| Architecture | Complete |
| SLT assessment | In progress |
| Review & release | Not started |

### 8.5 Lifecycle State Rules

- Architecture starts as In progress because the baseline has been created and the user is expected to define architecture records.
- SLT assessment starts as Not started because no proposed SLT records have been created yet.
- Review & release starts as Not started because the baseline is not ready for submission.

### 8.6 Spelling and Casing

Use correct spelling in the final implementation:

- Architecture
- SLT assessment
- Review & release
- Lifecycle Progress

Do not ship typos such as:

- Arcitecture
- Liecycle

## 9. Ownership & Planning

### 9.1 Purpose

Ownership & Planning shows planning and activity metadata for the selected baseline version.

The design currently groups created and updated metadata in this section. Keep this structure unless the UI is formally changed.

### 9.2 Fields

| Field | Example |
| --- | --- |
| Target completion date | 28 Jun 2026 |
| Created by | OT Security Lead |
| Created date | 06 Jun 2026 |
| Last updated | 12 Jun 2026 |

### 9.3 Conditional Display

If Target completion date has not been set, do not display the row.

Created by, Created date and Last updated should always display once the baseline exists.

### 9.4 Date Format

Use English UK short date format:

```text
28 Jun 2026
```

Do not use US month/day ordering.

## 10. Overview Behaviour

### 10.1 Sticky Action Bar

The design states:

```text
Action bar is sticky.
```

The action bar should remain visible while the user scrolls the Overview page.

### 10.2 Empty Optional Fields

If optional metadata has not been set, hide the row.

This applies to:

- Scope note;
- Target completion date.

### 10.3 Read-Only States

When the selected version is read-only, the Overview remains viewable but editable fields and edit actions must be disabled.

Read-only states include:

- Submitted for Review;
- Released;
- Superseded;
- Archived.

### 10.4 Editable States

The Overview may be editable when the selected version is:

- Not released;
- Sent Back.

Any edits to Owner, Scope note or Target completion date should update the Last updated value.

## 11. Release State Behaviour

### 11.1 Not Released

State: Not released

Meaning: The selected version is still being prepared and has not been submitted or released.

Editable: Yes

### 11.2 Submitted for Review

State: Submitted for Review

Meaning: The selected version has been submitted for governance review and is locked.

Editable: No

### 11.3 Sent Back

State: Sent Back

Meaning: Governance returned the selected version for correction and resubmission.

Editable: Yes

### 11.4 Released

State: Released

Meaning: Governance approval has released the selected version.

Editable: No

### 11.5 Superseded

State: Superseded

Meaning: A newer released version has replaced this version.

Editable: No

## 12. Version Behaviour

### 12.1 Version Display

Display the selected version consistently as:

```text
Version: 1
```

or in Baseline Summary as:

```text
Version 1
```

Use the design pattern already shown on the current screens.

### 12.2 Version 1

Version 1 is created automatically when the ZCD Baseline is created.

### 12.3 Create New Version

The Create New Version button should only display where allowed by release state logic.

The current design states:

```text
If any version has not been released, the Create New Version button is not displayed.
```

### 12.4 Released Version Behaviour

A released version remains locked.

If the user needs to make post-release changes, they must create a new version.

The previous released version must remain unchanged.

## 13. Overview Actions

### 13.1 Draft / Not Released Version

When the selected version is not released, the user may:

- view Overview;
- edit permitted baseline metadata;
- continue Architecture setup;
- continue SLT Assessment if eligible;
- submit the baseline when Review & Release criteria are met.

### 13.2 Submitted for Review Version

When the selected version is submitted for review, the user may:

- view Overview;
- view registers;
- view submission state.

The user must not edit baseline metadata or register records.

### 13.3 Released Version

When the selected version is released, the user may:

- view Overview;
- view registers;
- view release package;
- create a new version if allowed.

The user must not edit the released version.

## 14. Data and Display Rules

### 14.1 Required Baseline Identity

A ZCD Baseline must always have:

- ZCD key;
- ZCD name;
- Project;
- Version;
- Release state;
- Owner;
- Created by;
- Created date;
- Last updated.

### 14.2 Optional Metadata

Optional metadata includes:

- Target completion date;
- Scope note.

Optional metadata should be hidden when absent.

### 14.3 Key Format

Use stable system keys for display:

- ZCD-000001
- PRJ-000041

Do not use inconsistent spacing such as:

- ZCD 000001
- PRJ 000041

### 14.4 Names

Use clear baseline names:

```text
Northfield Water Treatment Upgrade ZCD Baseline
```

Avoid generic names such as:

- Baseline 1
- ZCD Test

## 15. UX Copy Standards

### 15.1 Create Modal Copy

Use:

```text
Create a Zones & Conduits baseline for this project. Define ownership, target completion and scope context before starting the ZCD workflow.
```

Do not use:

```text
Create a Zones Conduits baseline...
```

The ampersand is required in the product UI title.

### 15.2 Scope Note Placeholder

Use:

```text
e.g. Covers OT zones, conduits, interfaces, dependencies and access paths for the Northfield Water Treatment Upgrade.
```

### 15.3 Button Copy

Use:

```text
Create Baseline
```

Do not use abbreviated or broken button labels.

## 16. Implementation Notes

### 16.1 Backend Object Creation

Creating a ZCD Baseline should create the baseline and Version 1 in one transaction.

If version creation fails, baseline creation should fail as well.

Partial creation should not leave an orphan ZCD Baseline.

### 16.2 Audit Fields

The baseline and version should support audit fields including:

- created by;
- created date;
- last updated by;
- last updated date.

### 16.3 Tenant and Project Scope

The ZCD Baseline is project-scoped.

A ZCD Baseline must not be shared across unrelated projects.

### 16.4 Permissions

Only authorised users should be able to create a ZCD Baseline.

Only authorised users should be able to edit ownership and planning metadata.

Read-only users may view the Overview but must not create or edit records.

## 17. Acceptance Criteria

The Create ZCD Baseline and Overview implementation is acceptable when:

- the user can create a ZCD Baseline with Owner only;
- Target completion date and Scope note remain optional;
- the user lands on the Overview tab after successful creation;
- Baseline Summary displays the correct ZCD name, Version, Release state, Project, Owner and Scope note where set;
- Lifecycle Progress displays Architecture, SLT assessment and Review & release;
- Ownership & Planning displays Target completion date where set, Created by, Created date and Last updated;
- optional empty fields are hidden rather than shown as blank rows;
- Release state follows the selected version;
- read-only states prevent editing;
- the UI uses English UK spelling and correct Corgenta terminology.

## 18. Final Locked Rule

The Create ZCD Baseline modal captures baseline ownership, optional target completion date and optional scope context only.

The Overview tab is the management summary for the selected ZCD Baseline version.

The current UI labels Baseline Summary, Lifecycle Progress, Ownership & Planning and Release state are retained unless formally changed.

Optional Scope note and Target completion date are hidden when not set.

A released or submitted version is read-only.


---

# 03. Lifecycle Navigation and Stage Rules

## 1. Document Purpose

This document defines the lifecycle navigation model for the ZCD capability.

It covers:

- lifecycle stages
- lifecycle stage purpose
- stage gating
- stage-specific workflow states
- stage-specific table behaviour
- navigation behaviour
- editability by lifecycle and release state
- Review & Release entry rules

This document should be read after:

- `01_zcd_locked_principles.md`
- `02_create_zcd_and_overview.md`

---

## 2. Lifecycle Model

ZCD uses a three-stage lifecycle:

```text
Architecture
SLT Assessment
Review & Release
```

These stages are shown in the ZCD workspace header.

The lifecycle stage controls:

- which work the user is expected to complete
- which workflow state labels appear in the Zones and Conduits tables
- which actions are available
- whether the user can progress to the next stage
- whether the baseline is ready for submission

## 3. Lifecycle Stage Purpose

### 3.1 Architecture

Purpose: Define the Zones, Conduits and supporting architecture registers.

The Architecture stage covers:

- Zone register creation and setup
- Conduit register creation and setup
- Interfaces & Data Flows register
- Dependencies register
- Access Paths register
- architecture completeness for Zones and Conduits

Architecture is the baseline-building stage. It defines the architecture model before SLT assessment starts.

### 3.2 SLT Assessment

Purpose: Set proposed SLT, confidence and rationale for Zones and Conduits.

The SLT Assessment stage covers:

- proposed SLT for each Zone
- proposed SLT for each Conduit
- SLT confidence
- SLT rationale
- Zone assumptions
- Conduit assumptions
- SLT Summary

SLT Assessment does not perform risk scoring. It captures proposed security level context for later risk and assurance activities.

### 3.3 Review & Release

Purpose: Confirm and submit the completed ZCD Baseline for governance review and release.

The Review & Release stage covers:

- Review Summary
- Release Package
- baseline highlights
- submission notes
- Submit ZCD Baseline action
- governance review lock
- released version display

Review & Release is not the place to perform detailed architecture or SLT completion work. That work must be completed before the user reaches this stage.

## 4. Lifecycle Stage Entry Rules

### 4.1 Entering Architecture

Architecture is available immediately after the ZCD Baseline is created.

Initial lifecycle state:

| Lifecycle area | Initial state |
| --- | --- |
| Architecture | In progress |
| SLT assessment | Not started |
| Review & release | Not started |

### 4.2 Entering SLT Assessment

A user can enter SLT Assessment only when the required Architecture work is complete.

Minimum expected Architecture completion:

- required Zone setup records complete
- required Conduit setup records complete
- mandatory architecture fields populated
- required architecture registers populated where applicable
- no required Architecture stage validation errors remain

The system must not allow progression to SLT Assessment if required Architecture work is incomplete.

### 4.3 Entering Review & Release

A user can enter Review & Release only when required SLT Assessment work is complete.

Minimum expected SLT Assessment completion:

- required Zone proposed SLT records complete
- required Conduit proposed SLT records complete
- SLT confidence captured where required
- SLT rationale captured where required
- assumptions created or explicitly confirmed as not required
- no required SLT Assessment validation errors remain

The system must not allow progression to Review & Release if required SLT Assessment work is incomplete.

## 5. Lifecycle Gating Rules

Lifecycle progression is gated.

Users cannot move:

```text
Architecture -> SLT Assessment
```

until required Architecture work is complete.

Users cannot move:

```text
SLT Assessment -> Review & Release
```

until required SLT Assessment work is complete.

This prevents the Review & Release page from becoming a dumping ground for unresolved setup issues.

## 6. Stage-Specific Workflow States

Workflow state labels must reflect the current lifecycle stage.

Do not use Architecture state labels during SLT Assessment.

Do not use SLT Assessment state labels during Architecture.

### 6.1 Architecture State Labels

Use these labels during Architecture:

- Not started
- In setup
- Ready

| State | Meaning |
| --- | --- |
| Not started | Setup has not started for the object. |
| In setup | Setup has started but is incomplete. |
| Ready | Setup is complete for Architecture stage purposes. |

### 6.2 SLT Assessment State Labels

Use these labels during SLT Assessment:

- Not started
- In assessment
- Assessed

| State | Meaning |
| --- | --- |
| Not started | SLT Assessment has not started for the object. |
| In assessment | Proposed SLT, confidence, rationale or assumptions are incomplete. |
| Assessed | SLT Assessment is complete for the object. |

Do not show: In setup during SLT Assessment.

### 6.3 Review & Release State Labels

Use these labels where object-level review completion is visible:

- In review
- Reviewed

| State | Meaning |
| --- | --- |
| In review | Object-level review is incomplete. |
| Reviewed | Object-level review is complete. |

If lifecycle gating requires all reviews to be complete before reaching Review & Release, then all required Zones and Conduits should show as Reviewed.

## 7. Stage Progress

Use the column label:

```text
Stage progress
```

Stage progress shows completion for the currently selected lifecycle stage only.

It must not be treated as whole-baseline progress.

### 7.1 Tooltip

Use:

```text
Shows completion for the currently selected lifecycle stage only.
```

### 7.2 Display Format

Use percentages: 0%, 24%, 50%, 76%, 100%

### 7.3 Meaning by Stage

| Stage | Stage progress means |
| --- | --- |
| Architecture | Completion of setup fields and required architecture sections. |
| SLT Assessment | Completion of proposed SLT, confidence, rationale and assumptions. |
| Review & Release | Completion of object-level review and submission readiness, where visible. |

## 8. Lifecycle Navigation Behaviour

### 8.1 Default Stage

After creating a new ZCD Baseline, the default active stage is: Architecture

The default active tab is: Overview

### 8.2 Moving Forward

The user can move forward only when the current stage satisfies required completion rules.

If the user attempts to move forward too early, show a blocking message.

Suggested copy:

```text
This stage is not complete yet.
```

Supporting text:

```text
Complete the required records and validation items before moving to the next ZCD stage.
```

### 8.3 Moving Backwards

Users may move back to earlier stages when the selected version is editable.

If the selected version is read-only, earlier stages may be viewed but not edited.

### 8.4 Read-Only Versions

The lifecycle navigation remains visible for read-only versions.

Users may navigate to view previous stage content, but create, edit and delete actions must be disabled.

Read-only states include:

- Submitted for Review
- Released
- Superseded
- Archived

## 9. Stage Behaviour by Release State

| Release state | Editable? | Lifecycle behaviour |
| --- | --- | --- |
| Not released | Yes | User may complete stages and edit records. |
| Submitted for Review | No | User may view stages but cannot edit. |
| Sent Back | Yes | User may edit returned version and resubmit. |
| Released | No | User may view released version only. |
| Superseded | No | User may view historical version only. |
| Archived | No | User may view archived version only, if permitted. |

Release state overrides lifecycle editability.

Example: If a version is Submitted for Review, the user cannot edit Architecture records even if Architecture stage content is visible.

## 10. Architecture Stage Tab Behaviour

During Architecture, the following tabs are active for build-out:

- Zones
- Conduits
- Interfaces & data flows
- Dependencies
- Access paths

The Overview tab remains available.

The SLT Summary tab may be visible but should not drive primary work until SLT Assessment.

### 10.1 Zones Table in Architecture

The Zones table should show Architecture workflow states:

- Not started
- In setup
- Ready

Create Zone is available only when the selected version is editable.

### 10.2 Conduits Table in Architecture

The Conduits table should show Architecture workflow states:

- Not started
- In setup
- Ready

Create Conduit is available only when the selected version is editable.

### 10.3 Architecture Register Tables

The following global registers are editable during Architecture when the selected version is editable:

- Interfaces & Data Flows
- Dependencies
- Access Paths

These registers are not object-level Zone or Conduit steps. They are workspace-level architecture registers.

## 11. SLT Assessment Stage Tab Behaviour

During SLT Assessment, the primary work is proposed SLT completion for Zones and Conduits.

### 11.1 Zones Table in SLT Assessment

The Zones table should show SLT Assessment workflow states:

- Not started
- In assessment
- Assessed

The user should be able to open the Zone Proposed SLT step from the Zone record.

### 11.2 Conduits Table in SLT Assessment

The Conduits table should show SLT Assessment workflow states:

- Not started
- In assessment
- Assessed

The user should be able to open the Conduit Proposed SLT step from the Conduit record.

### 11.3 SLT Summary

The SLT Summary tab becomes a consolidated worklist and management view during SLT Assessment.

It should help the user identify:

- which Zones have proposed SLT records
- which Conduits have proposed SLT records
- which records are missing rationale
- which assumptions are not created
- which records need attention

SLT Summary is not the evaluation workspace. It points the user to the relevant Zone or Conduit Proposed SLT step.

## 12. Review & Release Stage Behaviour

During Review & Release, the user confirms that the baseline is ready for governance submission.

The Review & Release tab should show:

- Review Summary
- Release Package
- Highlights
- Submission notes
- Submit ZCD Baseline action

### 12.1 Review Summary

Review Summary should show aggregate completion only.

Example:

| Review area | Reviewed | Action |
| --- | --- | --- |
| Zone reviews | 5/5 | View |
| Conduit reviews | 4/4 | View |

If a review area is incomplete, the action should be: Complete (not: View)

### 12.2 Submit Button Availability

The Submit ZCD Baseline button is available only when required Review & Release criteria are met.

If required reviews are incomplete, Submit ZCD Baseline must be disabled.

### 12.3 Submission Lock

When the user submits the ZCD Baseline:

- the selected version is locked
- the Release state becomes Submitted for Review
- the version is sent for governance review
- editing is disabled until the version is sent back

## 13. Stage Validation Rules

### 13.1 Architecture Validation

Architecture validation should check required content for:

- Zone Details
- Zone included SBS records, where applicable
- Zone grouping criteria
- Zone boundary and exposure
- Conduit Details
- Source and Target Zones
- Conduit boundary, trust and segmentation
- required Interfaces & Data Flows
- required Dependencies
- required Access Paths

### 13.2 SLT Assessment Validation

SLT Assessment validation should check required content for:

- Zone proposed SLT
- Zone SLT confidence
- Zone SLT rationale
- Zone assumptions status
- Conduit proposed SLT
- Conduit SLT confidence
- Conduit SLT rationale
- Conduit assumptions status

### 13.3 Review & Release Validation

Review & Release validation should check:

- Zone reviews complete
- Conduit reviews complete
- Release Package populated
- required summary counts available
- submission notes captured where entered

Review & Release should not re-run every underlying field-level validation if lifecycle gating has already enforced stage completion.

## 14. User Messaging

### 14.1 Blocked Stage Progression

Title: Stage not complete

Body: Complete the required ZCD records and validation items before moving to the next stage.

Primary action: Review incomplete items

Secondary action: Stay on current stage

### 14.2 Read-Only Version Message

Title: This version is read-only

Body: This ZCD Baseline version cannot be edited because it has been submitted, released, superseded or archived.

### 14.3 Submitted for Review Message

Title: ZCD Baseline submitted for review

Body: This version is locked while governance review is in progress. It can only be edited if it is sent back for resubmission.

## 15. Anti-Patterns

- Do not allow users to bypass Architecture and move directly into SLT Assessment.
- Do not allow users to bypass SLT Assessment and move directly into Review & Release.
- Do not show Architecture state labels during SLT Assessment.
- Do not show In setup as a Zone or Conduit state in SLT Assessment.
- Do not keep Create Zone or Create Conduit active for read-only versions.
- Do not allow Submit ZCD Baseline when required review criteria are incomplete.
- Do not use Review & Release as a substitute for incomplete setup work.

## 16. Acceptance Criteria

Lifecycle navigation is acceptable when:

- the lifecycle stages are shown as Architecture, SLT Assessment and Review & Release
- Architecture is the initial active stage after baseline creation
- users cannot enter SLT Assessment until required Architecture work is complete
- users cannot enter Review & Release until required SLT Assessment work is complete
- Zones and Conduits show Architecture-specific states during Architecture
- Zones and Conduits show SLT Assessment-specific states during SLT Assessment
- read-only release states disable create, edit and delete actions
- Review & Release focuses on submission readiness rather than detailed setup work
- Submit ZCD Baseline is disabled until required review criteria are complete
- submission locks the selected version for governance review

## 17. Final Locked Rule

ZCD uses a gated three-stage lifecycle: Architecture, SLT Assessment and Review & Release.

Architecture must be complete before SLT Assessment starts.

SLT Assessment must be complete before Review & Release starts.

Workflow state labels are stage-specific.

Release state overrides lifecycle editability.

Submitted, released, superseded and archived versions are read-only.


---

# 04. Workspace Tabs and Registers

## 1. Document Purpose

This document defines the ZCD workspace tab structure and the register model.

It covers:

- workspace tab responsibilities

- register purpose

- register ownership

- tab behaviour by lifecycle stage

- register editability

- register search and table behaviour

- relationship between global registers and Zone/Conduit setup

- naming and casing rules

- MVP boundaries

This document should be read after:

- 01_zcd_locked_principles.md

- 02_create_zcd_and_overview.md

- 03_lifecycle_navigation_and_stage_rules.md

## 2. ZCD Workspace Structure

The ZCD workspace sits inside the project execution context.

The workspace title is:

Zones & Conduits Setup

The workspace uses lifecycle navigation:

Architecture
SLT Assessment
Review & Release

The workspace contains the following primary tabs:

Overview
Zones
Conduits
Interfaces & data flows
Dependencies
Access paths
SLT summary

During the Review & Release stage, the workspace also includes:

Review & release

The tabs are not separate modules. They are sub-areas of the ZCD workspace.

## 3. Tab Responsibilities

| Tab | Responsibility |
| --- | --- |
| Overview | Displays baseline, selected version, release state, lifecycle progress, ownership and planning metadata. |
| Zones | Manages the Zone register and opens Zone setup. |
| Conduits | Manages the Conduit register and opens Conduit setup. |
| Interfaces & data flows | Manages the global communication, access, service and data-flow register. |
| Dependencies | Manages the global dependency register. |
| Access paths | Manages the global access path register. |
| SLT summary | Provides a consolidated management view of proposed SLT status for Zones and Conduits. |
| Review & release | Displays review completion, release package, highlights and submission action. |

Each tab must have a clear responsibility. Do not duplicate the same table or workflow across multiple tabs.

## 4. Overview Tab

### 4.1 Purpose

The Overview tab displays baseline and selected-version metadata.

It is not a technical register.

It should not duplicate the Zones, Conduits, Interfaces & data flows, Dependencies, Access paths or SLT summary tables.

### 4.2 Sections

The current design uses:

Baseline Summary
Lifecycle Progress
Ownership & Planning

Keep these section names unless the UI design is formally changed.

### 4.3 Fields

Overview displays:

- ZCD name

- Version

- Release state

- Project

- Owner

- Scope note

- Lifecycle Progress

- Target completion date

- Created by

- Created date

- Last updated

### 4.4 Conditional Display

If Scope note or Target completion date have not been set, do not display those rows.

## 5. Zones Tab

### 5.1 Purpose

The Zones tab manages the Zone register for the selected ZCD Baseline version.

The Zone register is the entry point into Zone setup.

### 5.2 Zone Register Columns

During Architecture, use:

Zone key
Zone name
Zone type
Workflow state
Stage progress
Owner
Last updated

### 5.3 Primary Action

When the selected version is editable, show:

Create Zone

When the selected version is read-only, hide or disable this action.

### 5.4 Lifecycle Behaviour

During Architecture, Zone workflow states are:

Not started
In setup
Ready

During SLT Assessment, Zone workflow states are:

Not started
In assessment
Assessed

During Review & Release, Zone review state may be shown as:

In review
Reviewed

only where object-level review status is visible.

### 5.5 What the Zones Tab Must Not Do

The Zones tab must not manage:

- Conduit setup;

- Interface/Data Flow records;

- Dependency records;

- Access Path records;

- detailed risk assessment;

- control mapping;

- evidence review.

## 6. Conduits Tab

### 6.1 Purpose

The Conduits tab manages the Conduit register for the selected ZCD Baseline version.

The Conduit register is the entry point into Conduit setup.

### 6.2 Conduit Register Columns

During Architecture, use:

Conduit key
Conduit name
Conduit type
Workflow state
Stage progress
Owner
Last updated

### 6.3 Primary Action

When the selected version is editable, show:

Create Conduit

When the selected version is read-only, hide or disable this action.

### 6.4 Lifecycle Behaviour

During Architecture, Conduit workflow states are:

Not started
In setup
Ready

During SLT Assessment, Conduit workflow states are:

Not started
In assessment
Assessed

During Review & Release, Conduit review state may be shown as:

In review
Reviewed

only where object-level review status is visible.

### 6.5 Duplicate Prevention

The Conduits tab must support duplicate prevention based on relationship, not name.

Duplicate checks are covered in detail in the Conduit documentation section, but the workspace-level principle is:

Do not allow duplicate Conduits for the same Source Zone, Target Zone, Direction and Conduit type within the same active ZCD Baseline version.

## 7. Interfaces & Data Flows Tab

### 7.1 Purpose

The Interfaces & data flows tab manages the global register of communication, access, service and data-flow records.

This tab captures how information, access, commands, services or operational data move between entities.

### 7.2 Register Type

This is a global ZCD register.

It is not owned by a single Zone or a single Conduit.

Records may be linked to Conduits where they represent or are carried by a Conduit.

### 7.3 Table Columns

The current register structure includes:

Interface key
Description
Source entity
Target entity
Interface type
Flow purpose
Direction
Connectivity type
External connectivity
Remote access
Remote access methods
Execution partner access
Access type
Boundary crossing
IT/OT boundary
Network segmentation
Authentication
Encryption
Linked conduit

### 7.4 Primary Action

When the selected version is editable, show:

Add Interface/Data Flow

When the selected version is read-only, hide or disable this action.

### 7.5 Relationship Rule

Use:

Linked conduit

because the relationship between an Interface/Data Flow and a Conduit is structural.

Do not use:

Related conduit

for this field.

### 7.6 Indicator Consistency

The following fields should use the standard indicator model:

Present
Not present
Unknown

Relevant fields include:

- External connectivity

- Remote access

- Execution partner access

- Boundary crossing

Where the current design uses values such as Required, Not required, Yes or No, the final product implementation should normalise indicator fields to Present, Not present and Unknown.

## 8. Dependencies Tab

### 8.1 Purpose

The Dependencies tab manages the global dependency register for the selected ZCD Baseline version.

It captures what a Zone, Conduit, Interface/Data Flow, Access Path or other object depends on.

### 8.2 Register Type

This is a global ZCD register.

It is not owned by a single Zone or Conduit setup step.

Dependency records may relate to other records, including Interfaces & data flows and Access paths.

### 8.3 Table Columns

The current register structure includes:

Dependency key
Dependency name
Description
Affected object
Dependency item
Dependency type
Direction
Dependency relevance
Failure mode
External dependency
Execution partner dependency
Related interface/data flow
Related access path
Boundary impact
SLT impact

A later implementation may add:

Dependency confidence
Owner
Last updated

where required.

### 8.4 Primary Action

When the selected version is editable, show:

Add Dependency

When the selected version is read-only, hide or disable this action.

### 8.5 Relationship Rule

Use:

Related interface/data flow
Related access path

because these are contextual relationships.

Do not use Linked unless the relationship is structurally part of the primary model.

### 8.6 Dependency Type Rule

Dependency type values must describe dependency categories, not interface technologies or access methods.

Correct examples:

Remote access dependency
Time synchronisation dependency
Authentication dependency
Firewall / enforcement dependency
Logging / monitoring dependency

Incorrect examples:

VPN
Wired network
Operational reporting
Data exchange
Remote access

## 9. Access Paths Tab

### 9.1 Purpose

The Access paths tab manages the global register of access routes.

It captures how a user, team, account, service or Execution Partner accesses or supports a related object.

### 9.2 Register Type

This is a global ZCD register.

It is not owned by a single Zone or Conduit setup step.

Access Path records may relate to Zones, Conduits, Interfaces & data flows, Dependencies, SBS records or other objects.

### 9.3 Table Columns

The current register structure includes:

Access path key
Access path name
Description
Related object
Source entity
Actor type
Access path type
Access method
Remote access
Execution partner access
Privileged access
Authentication method
Encryption method
Related interface/data flow

A later implementation may add:

Related dependency
Owner
Last updated

where required.

### 9.4 Primary Action

When the selected version is editable, show:

Add Access Path

When the selected version is read-only, hide or disable this action.

### 9.5 Relationship Rule

Use:

Related object
Source entity
Related interface/data flow

Related object identifies the object the access path is associated with.

Source entity identifies the user, team, account, service or Execution Partner initiating access.

### 9.6 Data Quality Rule

Access Path records must describe access routes, not dependencies.

Correct:

OT Engineering Team to PLC Network Access Path
SecureOps Remote Access to SCADA Access Path

Incorrect:

Shared Time Service Dependency
Execution Partners VPN Dependency

## 10. SLT Summary Tab

### 10.1 Purpose

The SLT summary tab is a consolidated management view of proposed SLT status for Zones and Conduits.

It helps users identify which records have proposed SLT values, confidence, rationale and assumptions.

It is not the detailed SLT assessment workspace.

### 10.2 Table Columns

The current design includes:

Entity
Proposed SLT
SLT confidence
Rationale
Assumptions
Action

### 10.3 Recommended Interpretation

The SLT summary should act as a worklist.

It should show:

- which Zone and Conduit records have proposed SLT values;

- which records have missing SLT values;

- which records have missing or incomplete assumptions;

- which records need review;

- where to open the detailed proposal.

### 10.4 Action

The action should open the relevant Zone or Conduit Proposed SLT step.

The current design shows:

Open

This is acceptable for MVP if space is constrained.

Where space allows, a clearer label is:

Open Proposal

### 10.5 What SLT Summary Must Not Do

SLT Summary must not:

- perform risk scoring;

- replace the Zone Proposed SLT step;

- replace the Conduit Proposed SLT step;

- contain full risk assessment fields;

- contain control mapping;

- trigger SLC or SLAC activity.

## 11. Review & Release Tab

### 11.1 Purpose

The Review & release tab supports final baseline confirmation and governance submission.

It is available in the Review & Release lifecycle stage.

### 11.2 Sections

The Review & release tab includes:

Review Summary
Release Package
Highlights
Submission notes
Submit ZCD Baseline

### 11.3 Review Summary

Review Summary should show aggregate review completion.

Example:

| Review area | Reviewed | Action |
| --- | --- | --- |
| Zone reviews | 5/5 | View |
| Conduit reviews | 4/4 | View |

If incomplete, the action should be:

Complete

not:

View

### 11.4 Release Package

Release Package includes counts for:

Zones
Conduits
Interfaces & data flows
Dependencies
Access paths

Later versions should also include:

SLT records
Assumptions

where design space allows.

### 11.5 Highlights

Highlights include:

Zones with SL 3 or above
Conduits with SL 3 or above
Remote access paths
Execution partner access paths
External dependencies
Assumptions recorded

### 11.6 Submit Action

The primary action is:

Submit ZCD Baseline

This action submits the selected version for governance review and locks it.

## 12. Global Register Behaviour

### 12.1 Search

Each register should include search.

The placeholder is:

Search by keywords...

Search should support:

- key

- name

- description

- owner where available

- linked or related object labels where available

### 12.2 Add Actions

The following add actions are used when the version is editable:

Create Zone
Create Conduit
Add Interface/Data Flow
Add Dependency
Add Access Path

Do not show add/create actions for read-only versions.

### 12.3 Editing

For editable versions, table records may be edited according to role permissions.

For read-only versions, records are view-only.

### 12.4 Horizontal Scrolling

Wide registers should support horizontal scrolling.

The ZCD architecture registers are intentionally wide because they capture architecture traceability.

Do not force these tables into narrow card layouts for MVP.

### 12.5 Sticky Identity Columns

Where the table is wide, sticky identity columns should be used.

Recommended sticky columns:

| Register | Sticky columns |
| --- | --- |
| Interfaces & data flows | Interface key, Description, Source entity, Target entity |
| Dependencies | Dependency key, Dependency name, Affected object, Dependency item |
| Access paths | Access path key, Access path name, Related object, Source entity |

## 13. Register Relationship Model

### 13.1 Structural Relationships

Use structural relationships where the record is part of the core ZCD architecture model.

Example:

Interface/Data Flow -> Linked conduit

### 13.2 Contextual Relationships

Use contextual relationships where the relationship helps interpretation but is not the primary structural relationship.

Examples:

Dependency -> Related interface/data flow
Dependency -> Related access path
Access Path -> Related interface/data flow

### 13.3 Terminology Rule

Use:

Linked

for structural relationships.

Use:

Related

for contextual relationships.

## 14. Editability by Release State

| Release state | Create records? | Edit records? | Delete records? | View records? |
| --- | --- | --- | --- | --- |
| Not released | Yes | Yes | Yes, subject to permissions | Yes |
| Submitted for Review | No | No | No | Yes |
| Sent Back | Yes | Yes | Yes, subject to permissions | Yes |
| Released | No | No | No | Yes |
| Superseded | No | No | No | Yes |
| Archived | No | No | No | Yes, subject to permissions |

Release state overrides lifecycle stage.

For example, a Submitted for Review version is read-only even if the user navigates back to Architecture.

## 15. Lifecycle Behaviour by Tab

| Tab | Architecture | SLT Assessment | Review & Release |
| --- | --- | --- | --- |
| Overview | View/edit metadata if editable | View/edit metadata if editable | View metadata |
| Zones | Build Zone setup | Open Zone SLT work | View review state |
| Conduits | Build Conduit setup | Open Conduit SLT work | View review state |
| Interfaces & data flows | Build and edit register | View or limited edit if allowed | View |
| Dependencies | Build and edit register | View or limited edit if allowed | View |
| Access paths | Build and edit register | View or limited edit if allowed | View |
| SLT summary | View emerging status | Primary worklist | View final status |
| Review & release | Not primary | Not primary | Submit baseline |

## 16. Tab Naming and Casing

Use the current design labels:

Overview
Zones
Conduits
Interfaces & data flows
Dependencies
Access paths
SLT summary
Review & release

Use title case for document headings where appropriate:

Interfaces & Data Flows
Access Paths
SLT Summary
Review & Release

Do not ship typos such as:

Interaces
data ows
Access pats
Reiew release

## 17. MVP Boundaries

For MVP, do not implement:

- row drawers;

- nested register pages;

- inline governance comments on every row;

- risk scoring columns;

- control mapping columns;

- SLC fields;

- SLAC fields;

- evidence review columns;

- complex approval workflow per register row.

Use wide editable tables, controlled selectors, lifecycle state and release-state locking.

## 18. Acceptance Criteria

Workspace tabs and registers are acceptable when:

- the workspace shows the correct ZCD tab structure;

- each tab has a clear responsibility;

- Overview is metadata only;

- Zones manages Zone records and Zone setup entry;

- Conduits manages Conduit records and Conduit setup entry;

- Interfaces & data flows is a global register;

- Dependencies is a global register;

- Access paths is a global register;

- SLT summary acts as a consolidated SLT worklist;

- Review & release supports package summary and submission;

- create/add actions are hidden or disabled for read-only versions;

- wide tables support horizontal scrolling;

- relationship terminology uses Linked and Related correctly;

- indicator fields are normalised where applicable;

- no risk scoring, control mapping, SLC or SLAC fields are introduced into ZCD MVP.

## 19. Final Locked Rule

ZCD uses a workspace made up of Overview, Zones, Conduits, Interfaces & data flows, Dependencies, Access paths, SLT summary and Review & release.

Zones and Conduits are object setup registers.

Interfaces & data flows, Dependencies and Access paths are global ZCD registers.

SLT summary is a management worklist, not the detailed SLT assessment workspace.

Review & release is for submission readiness and governance submission, not unfinished setup work.

Release state controls editability across all tabs.

---

# 05. Zones

## 1. Document Purpose

This document defines the Zones capability within the ZCD workspace.

It covers:

- Zone register purpose
- Zone register columns
- lifecycle-specific Zone behaviour
- Zone setup workflow
- Zone setup steps
- Zone field-level principles
- Zone assumptions
- Zone review summary
- read-only behaviour
- acceptance criteria

This document should be read after:

- `01_zcd_locked_principles.md`
- `02_create_zcd_and_overview.md`
- `03_lifecycle_navigation_and_stage_rules.md`
- `04_workspace_tabs_and_registers.md`

---

## 2. Zones Purpose

The Zones tab manages the Zone register for the selected ZCD Baseline version.

A Zone is a logical OT security grouping used to define architecture boundaries, operational context, exposure, ownership, segmentation and proposed SLT.

Zones are used to structure the project architecture before Solution Risk Assessment.

Zones do not contain risk scoring, treatment decisions or control mapping in ZCD MVP.

The Zones tab is the entry point into Zone setup.

---

## 3. Zone Register

### 3.1 Register Purpose

The Zone register gives users a consolidated list of Zones in the selected ZCD Baseline version.

It supports:

- creating Zones
- viewing Zone identity and type
- tracking lifecycle-specific workflow state
- tracking stage progress
- opening Zone setup
- reviewing ownership and update metadata

The register must remain simple. It should not become the detailed Zone setup form.

---

## 4. Zone Register Columns

The current design shows the following Zone register columns:

```text
Zone key
Zone name
Zone type
Workflow state
Stage progress
Owner
Last updated
```

Use this column set for MVP.

### 4.1 Column Definitions

| Column | Purpose |
| --- | --- |
| Zone key | Stable system-generated Zone identifier. |
| Zone name | User-facing Zone name. |
| Zone type | Zone classification. |
| Workflow state | Current state for the active lifecycle stage. |
| Stage progress | Percentage completion for the active lifecycle stage. |
| Owner | Person or team accountable for the Zone setup. |
| Last updated | Date the Zone record was last changed. |

### 4.2 Column Ordering

Use the following order:

1. Zone key
2. Zone name
3. Zone type
4. Workflow state
5. Stage progress
6. Owner
7. Last updated

Do not move workflow state and stage progress to the far right. They are operationally important during setup.

## 5. Zone Key

Zone keys are system-generated.

Use a stable key format:

- ZONE-01
- ZONE-02
- ZONE-03

The key must remain stable across the lifecycle of a baseline version.

If a new version is created, copied Zone records may retain their existing keys unless the platform versioning model requires version-scoped record identifiers.

Do not allow users to manually edit Zone keys.

## 6. Zone Name

Zone names must be clear, operationally meaningful and specific enough for downstream users.

Examples:

- Northfield OT Core Control Zone
- Compressor Control Safety Zone
- Compressor Engineering Access Zone
- Execution Partners Remote Support DMZ Zone

Avoid vague names such as:

- Zone 1
- OT Zone
- Network Zone
- Test Zone

### 6.1 Naming Pattern

Recommended pattern:

```text
<Location or scope> <function/context> Zone
```

Examples:

- Northfield OT Core Control Zone
- Compressor Engineering Access Zone
- Execution Partners Remote Support DMZ Zone

## 7. Zone Type

Zone type classifies the Zone for architecture and review purposes.

The current design includes examples such as:

- Control zone
- Safety zone
- Engineering zone
- Remote access zone
- DMZ

### 7.1 Recommended Zone Type Options

Use the following controlled values:

- Control zone
- Safety zone
- Operations zone
- Engineering zone
- Remote access zone
- DMZ
- Reporting zone
- Enterprise interface zone
- Shared service zone
- Execution partner support zone
- Other
- Unknown

### 7.2 Zone Type Rules

Zone type must describe the primary architectural purpose of the Zone.

Do not use Remote access zone for a Zone that is simply an operations Zone with some remote access exposure. Use Operations zone and capture remote access in boundary and exposure indicators.

Use Remote access zone only where the Zone's primary role is remote access mediation or remote access service hosting.

Use DMZ only where the Zone acts as a demilitarised or boundary mediation area.

## 8. Zone Register Actions

### 8.1 Create Zone

When the selected version is editable, show:

```text
Create Zone
```

The action opens the Zone setup workflow.

### 8.2 Read-Only States

Hide or disable Create Zone when Release state is:

- Submitted for Review
- Released
- Superseded
- Archived

### 8.3 Row Action

Clicking a Zone row should open the relevant Zone setup stage or summary depending on lifecycle stage and permissions.

Where the row has an explicit action, use: Open

Or a more specific contextual action where space allows: Open Zone, Open Setup, Open SLT, Open Review

## 9. Zone Workflow State by Lifecycle Stage

Workflow state is lifecycle-specific.

### 9.1 Architecture Stage

During Architecture, use:

- Not started
- In setup
- Ready

| State | Meaning |
| --- | --- |
| Not started | Zone setup has not started. |
| In setup | Zone setup is in progress and incomplete. |
| Ready | Zone setup is complete for Architecture stage purposes. |

### 9.2 SLT Assessment Stage

During SLT Assessment, use:

- Not started
- In assessment
- Assessed

| State | Meaning |
| --- | --- |
| Not started | Zone SLT assessment has not started. |
| In assessment | Proposed SLT, confidence, rationale or assumptions are incomplete. |
| Assessed | Zone SLT assessment is complete. |

Do not show In setup during SLT Assessment.

### 9.3 Review & Release Stage

During Review & Release, use only where object-level review state is visible:

- In review
- Reviewed

| State | Meaning |
| --- | --- |
| In review | Zone Review Summary is incomplete. |
| Reviewed | Zone Review Summary is complete. |

If lifecycle gating requires all Zone reviews to be complete before reaching Review & Release, all required Zones should show Reviewed.

## 10. Stage Progress

Stage progress shows completion for the current lifecycle stage only.

Use percentage format: 0%, 24%, 50%, 76%, 100%

### 10.1 Architecture Stage Progress

Architecture progress is based on completion of Zone setup sections:

- Details
- Included SBS
- Grouping Criteria
- Boundary & Exposure

### 10.2 SLT Assessment Stage Progress

SLT Assessment progress is based on completion of:

- Proposed SLT
- SLT confidence
- SLT rationale
- assumptions status

### 10.3 Review & Release Stage Progress

Review & Release progress is based on completion of the Zone Review Summary where visible.

## 11. Zone Setup Workflow

Zone setup is a stepped workflow.

Recommended steps:

1. Details
2. Included SBS
3. Grouping Criteria
4. Boundary & Exposure
5. Proposed SLT
6. Assumptions
7. Review Summary

### 11.1 Architecture Stage Steps

Architecture includes:

- Details
- Included SBS
- Grouping Criteria
- Boundary & Exposure

### 11.2 SLT Assessment Stage Steps

SLT Assessment includes:

- Proposed SLT
- Assumptions

### 11.3 Review Summary Step

Review Summary confirms the Zone setup before baseline submission.

## 12. Step 1: Details

### 12.1 Purpose

The Details step captures the core identity and ownership of the Zone.

### 12.2 Fields

| Field | Required? | Notes |
| --- | --- | --- |
| Zone name | Yes | User-facing Zone name. |
| Zone key | System | Generated by the system. |
| Zone type | Yes | Controlled value. |
| Owner | Yes | Person or team accountable for setup. |
| Description | No | Short explanatory description. |
| Operational purpose | Yes | Explains what the Zone supports. |

### 12.3 Zone Description Placeholder

```text
e.g. Groups the OT control and supervisory functions used to operate the Northfield water treatment process, including PLC control, SCADA visibility and supporting OT services.
```

### 12.4 Operational Purpose Placeholder

```text
e.g. Supports safe and reliable monitoring and control of water treatment operations by grouping systems with shared operational function, ownership and security expectations.
```

## 13. Step 2: Included SBS

### 13.1 Purpose

This step captures the SBS elements included in the Zone.

Assets are out of scope for MVP ZCD.

Use SBS, not asset records.

### 13.2 Table Columns

Use:

- SBS key
- SBS name
- Functional level
- Network reference
- Owner

### 13.3 Behaviour

Users should be able to select relevant SBS records from the project context.

The selection should support: search, filtering, multi-select, removal before completion

### 13.4 Functional Level Options

Recommended values:

- L0, L1, L2, L3, L4, L5
- L0-L1, L1-L2, L2-L3, L3-L4, L4-L5
- External / Other
- Not specified
- Unknown

## 14. Step 3: Grouping Criteria

### 14.1 Purpose

Grouping Criteria explains why the selected SBS records belong in the same Zone.

This is critical because Zones must be defensible, not arbitrary.

### 14.2 Table Columns

Use:

- Criteria type
- Description
- Mandatory

### 14.3 Criteria Type Options

Recommended values:

- Operational function
- Functional level alignment
- Common ownership
- Network segmentation
- Access model
- Criticality and operational impact
- Boundary and exposure
- Security level consistency
- Execution partner involvement
- Data flow relationship
- Maintenance model
- Safety relevance
- Other
- Unknown

### 14.4 Mandatory Field

Use a simple boolean value: Yes / No

This field indicates whether the grouping criterion is mandatory for this Zone definition.

## 15. Step 4: Boundary & Exposure

### 15.1 Purpose

Boundary & Exposure captures the security and architecture context around the Zone boundary.

This step is important because it influences proposed SLT and downstream risk work.

### 15.2 Recommended Sections

Use these sections:

- Zone Exposure
- Network Context
- Boundary Context
- Trust & Segmentation
- Access Indicators
- Boundary & Exposure Notes

### 15.3 Fields

Use:

- Criticality
- Safety relevance
- Exposure level
- Physical location
- Detected network references
- Boundary type
- IT/OT boundary presence
- Enforcement point
- Boundary description
- Trust relationship
- Segmentation approach
- Boundary confidence
- External connectivity
- Remote access indication
- Execution partner indication
- Boundary & exposure notes

### 15.4 Indicator Fields

The following fields should use the standard indicator model (Present / Not present / Unknown):

- External connectivity
- Remote access indication
- Execution partner indication

Use Not applicable only where the concept genuinely does not apply.

### 15.5 Physical Location Placeholder

```text
e.g. Northfield WTW control room, MCC room, PLC cabinet area, site operations building.
```

### 15.6 Boundary Description Placeholder

```text
e.g. Boundary separates OT control and supervisory functions from enterprise, remote access and external connectivity paths.
```

### 15.7 Boundary & Exposure Notes Placeholder

```text
e.g. Boundary enforcement is assumed to be via firewall, but final rule set and logging coverage still require confirmation.
```

## 16. Step 5: Proposed SLT

### 16.1 Purpose

The Proposed SLT step captures the proposed target security level for the Zone.

This is not risk scoring.

It records the proposed security level, confidence and rationale to support downstream assessment.

### 16.2 Fields

Use:

- Proposed SLT
- SLT confidence
- SLT rationale

### 16.3 Proposed SLT Options

Use: SL 0, SL 1, SL 2, SL 3, SL 4, Not Proposed

### 16.4 SLT Confidence Options

Use: High, Medium, Low, Unknown

### 16.5 SLT Rationale Placeholder

```text
e.g. SL 2 is proposed because the Zone supports core OT control and monitoring functions, has moderate exposure, and includes remote access indicators requiring controlled authentication, segmentation and monitoring.
```

### 16.6 Rationale Rule

Zone rationale must refer to the Zone.

Correct:

```text
SL 2 is proposed because the Zone supports core OT control and monitoring functions.
```

Incorrect:

```text
SL 2 is proposed because the Conduit transfers OT monitoring data.
```

## 17. Step 6: Assumptions

### 17.1 Purpose

The Assumptions step captures assumptions made while defining the Zone or proposing SLT.

Assumptions are required where information is incomplete, unconfirmed or dependent on future validation.

### 17.2 Table Columns

Use:

- Assumption type
- Assumption statement
- Assumption rationale
- Confidence level
- Owner

### 17.3 Assumption Type Options

Recommended values:

- Architecture assumption
- Segmentation assumption
- Boundary assumption
- Exposure assumption
- Access assumption
- Execution partner assumption
- Remote access assumption
- SLT assumption
- Grouping assumption
- Network reference assumption
- Interface/data-flow assumption
- Dependency assumption
- Operational assumption
- Safety assumption
- Site assumption
- Evidence assumption
- Design constraint
- Legacy constraint
- Unknown/unresolved assumption
- Other

### 17.4 Confidence Level Options

Use: High, Medium, Low, Unknown

### 17.5 Assumption Statement Rule

Assumption statements must be specific and testable.

Correct:

```text
Remote access into this Zone is assumed to be mediated through the approved VPN service until final access architecture is confirmed.
```

Incorrect:

```text
Remote access is okay.
```

### 17.6 No Assumptions Required

If no assumptions are required, the user should explicitly confirm that no assumptions are required.

Do not leave the assumptions step blank without a status.

## 18. Step 7: Review Summary

### 18.1 Purpose

The Review Summary step gives a final read-only summary of the Zone setup.

It supports object-level review before the ZCD Baseline is submitted.

### 18.2 Sections

Use:

- Zone Details
- Included SBS
- Grouping Criteria
- Boundary & Exposure
- Proposed SLT
- Assumptions

### 18.3 Behaviour

The Review Summary should be read-only.

Users who need to change content should return to the relevant setup step.

### 18.4 Completion

Completing Review Summary marks the Zone as reviewed for Review & Release purposes.

## 19. Zone Read-Only Behaviour

When Release state is read-only, Zone setup must be view-only.

Read-only states:

- Submitted for Review
- Released
- Superseded
- Archived

Read-only behaviour includes:

- disable field editing
- disable table row creation
- disable table row deletion
- disable setup completion changes
- allow view and navigation
- allow export where supported

## 20. Zone Data Quality Rules

### 20.1 Zone Type Accuracy

Zone type must reflect the primary function of the Zone.

Do not use Remote access zone for an operations Zone unless the Zone primarily exists for remote access.

### 20.2 Execution Partner Terminology

Use Execution Partner terminology consistently.

Correct:

- Execution Partners Remote Support DMZ Zone
- Execution partner indication
- Execution partner assumption

Incorrect:

- Execution Partner Remote Support Zone
- Execution Partner access
- Execution Partner assumption

### 20.3 SLT Rationale Consistency

If confidence is High, the rationale must not say confidence is low.

Either revise the rationale or change the confidence value.

### 20.4 Mandatory Architecture Completeness

A Zone cannot be marked Ready unless mandatory Architecture fields and steps are complete.

### 20.5 Mandatory SLT Completeness

A Zone cannot be marked Assessed unless Proposed SLT, confidence, rationale and assumption status are complete.

## 21. Acceptance Criteria

The Zones capability is acceptable when:

- the Zones tab displays the Zone register
- the Zone register includes the agreed MVP columns
- Create Zone is available only for editable versions
- Zone workflow states change by lifecycle stage
- Architecture uses Not started, In setup and Ready
- SLT Assessment uses Not started, In assessment and Assessed
- Review & Release uses In review and Reviewed where visible
- Zone setup includes Details, Included SBS, Grouping Criteria, Boundary & Exposure, Proposed SLT, Assumptions and Review Summary
- Zone type is controlled
- assumptions are captured or explicitly confirmed as not required
- Zone SLT rationale refers to the Zone
- read-only release states prevent editing
- no risk scoring, control mapping, SLC or SLAC fields are introduced

## 22. Final Locked Rule

Zones define logical OT security groupings within the ZCD Baseline.

The Zones tab manages the Zone register and opens Zone setup.

Zone setup covers Details, Included SBS, Grouping Criteria, Boundary & Exposure, Proposed SLT, Assumptions and Review Summary.

Zone workflow states are lifecycle-specific.

Zone rationale must refer to the Zone.

Zones do not contain risk scoring, control mapping, SLC assessment or SLAC verification in ZCD MVP.


---

# 06. Conduits

## 1. Document Purpose

This document defines the Conduits capability within the ZCD workspace.

It covers:

- Conduit register purpose

- Conduit register columns

- lifecycle-specific Conduit behaviour

- Conduit setup workflow

- Conduit setup steps

- Source and Target Zone selection

- Boundary, Trust & Segmentation

- Proposed SLT

- Assumptions

- Review Summary

- duplicate prevention

- validation rules

- read-only behaviour

- acceptance criteria

This document should be read after:

- 01_zcd_locked_principles.md

- 02_create_zcd_and_overview.md

- 03_lifecycle_navigation_and_stage_rules.md

- 04_workspace_tabs_and_registers.md

- 05_zones.md

## 2. Conduits Purpose

The Conduits tab manages the Conduit register for the selected ZCD Baseline version.

A Conduit defines a controlled communication, access, service or data-transfer relationship between Zones.

In MVP, a Conduit connects:

one Source Zone
one Target Zone
one direction
one primary Conduit type

Conduits are used to define:

- inter-Zone communication paths

- boundary crossings

- trust relationships

- segmentation expectations

- enforcement points

- authentication and encryption expectations

- proposed SLT context

- assumptions around the communication path

Conduits do not perform risk scoring, treatment planning, control mapping, SLC assessment or SLAC verification in ZCD MVP.

## 3. Conduit Register

### 3.1 Register Purpose

The Conduit register gives users a consolidated list of Conduits in the selected ZCD Baseline version.

It supports:

- creating Conduits

- viewing Conduit identity and type

- tracking lifecycle-specific workflow state

- tracking stage progress

- opening Conduit setup

- reviewing ownership and update metadata

The register must remain a list and control point. It should not become the full Conduit setup form.

## 4. Conduit Register Columns

The current design shows the following Conduit register columns:

Conduit key
Conduit name
Conduit type
Workflow state
Stage progress
Owner
Last updated

Use this column set for MVP.

### 4.1 Column Definitions

| Column | Purpose |
| --- | --- |
| Conduit key | Stable system-generated Conduit identifier. |
| Conduit name | User-facing Conduit name. |
| Conduit type | Conduit classification. |
| Workflow state | Current state for the active lifecycle stage. |
| Stage progress | Percentage completion for the active lifecycle stage. |
| Owner | Person or team accountable for the Conduit setup. |
| Last updated | Date the Conduit record was last changed. |

### 4.2 Column Ordering

Use the following order:

Conduit key
Conduit name
Conduit type
Workflow state
Stage progress
Owner
Last updated

Do not push workflow state and stage progress to the end of the table. They are operationally important during setup.

## 5. Conduit Key

Conduit keys are system-generated.

Use a stable key format:

COND-03
COND-06
COND-07
COND-09

The key must remain stable across the lifecycle of a baseline version.

Do not allow users to manually edit Conduit keys unless the platform explicitly supports controlled key override.

### 5.1 Key Validation

Conduit key validation should enforce:

| Rule | Behaviour |
| --- | --- |
| Minimum length | Must be at least 3 characters. |
| Maximum length | Must not exceed 12 characters. |
| Allowed characters | A-Z, 0-9, hyphens and underscores. |
| Empty / spaces only | Not allowed. |
| Duplicate key | Not allowed within the same baseline version. |

### 5.2 Duplicate Key Handling

If a Conduit key already exists, show a validation message and suggest the next available key.

Example:

Conduit key already exists. Suggested key: COND-12

## 6. Conduit Name

Conduit names must be clear, relationship-based and operationally meaningful.

### 6.1 Recommended Naming Pattern

Use:

<Source Zone> to <Target Zone> <Purpose> Conduit

Examples:

OT Core Zone to Historian Reporting Conduit
Historian Zone to Enterprise Reporting Zone Data Conduit
Compressor Package Zone to OT Core Zone Interface Conduit
Execution Partners Support Network to Turbine Control Zone Remote Access Conduit

### 6.2 Poor Naming Examples

Avoid vague names such as:

Conduit 1
Network Conduit
Remote Path
Data Pipe
Test Conduit

### 6.3 Name Validation

Conduit name validation should enforce:

| Rule | Behaviour |
| --- | --- |
| Minimum length | Must be at least 3 characters. |
| Maximum length | Must not exceed 100 characters. |
| Empty / spaces only | Not allowed. |

## 7. Conduit Type

Conduit type classifies the primary purpose of the Conduit.

### 7.1 Recommended Conduit Type Options

Use controlled values:

Control communication
Monitoring / telemetry
Engineering access
Remote access
Execution partner access
Data transfer
Historian / reporting
Security monitoring
Patch / update
Backup / recovery
Identity / directory service
Time synchronisation
Manual transfer
Cloud / external service
Shared service
Safety interface
Other
Unknown

### 7.2 Conduit Type Rules

Conduit type must describe the primary purpose of the Conduit.

Use Remote access only where the Conduit primarily supports remote access.

Use Historian / reporting only where the Conduit primarily supports historian or reporting traffic.

Use Shared service only where the Conduit primarily supports a shared service relationship.

Do not use Conduit type as a risk classification.

Do not use Conduit type as a dependency type.

## 8. Conduit Register Actions

### 8.1 Create Conduit

When the selected version is editable, show:

Create Conduit

The action opens the Conduit setup workflow.

### 8.2 Read-Only States

Hide or disable Create Conduit when Release state is:

- Submitted for Review

- Released

- Superseded

- Archived

### 8.3 Row Action

Clicking a Conduit row should open the relevant Conduit setup stage or summary depending on lifecycle stage and permissions.

Where the row has an explicit action, use:

Open

or a more specific contextual action where space allows:

Open Conduit
Open Setup
Open SLT
Open Review

## 9. Conduit Workflow State by Lifecycle Stage

Workflow state is lifecycle-specific.

### 9.1 Architecture Stage

During Architecture, use:

Not started
In setup
Ready

| State | Meaning |
| --- | --- |
| Not started | Conduit setup has not started. |
| In setup | Conduit setup is in progress and incomplete. |
| Ready | Conduit setup is complete for Architecture stage purposes. |

### 9.2 SLT Assessment Stage

During SLT Assessment, use:

Not started
In assessment
Assessed

| State | Meaning |
| --- | --- |
| Not started | Conduit SLT assessment has not started. |
| In assessment | Proposed SLT, confidence, rationale or assumptions are incomplete. |
| Assessed | Conduit SLT assessment is complete. |

Do not show In setup during SLT Assessment.

### 9.3 Review & Release Stage

During Review & Release, use only where object-level review state is visible:

In review
Reviewed

| State | Meaning |
| --- | --- |
| In review | Conduit Review Summary is incomplete. |
| Reviewed | Conduit Review Summary is complete. |

If lifecycle gating requires all Conduit reviews to be complete before reaching Review & Release, all required Conduits should show Reviewed.

## 10. Stage Progress

Stage progress shows completion for the current lifecycle stage only.

Use percentage format:

0%
76%
84%
100%

### 10.1 Architecture Stage Progress

Architecture progress is based on completion of:

- Details

- Source & Target Zones

- Boundary, Trust & Segmentation

### 10.2 SLT Assessment Stage Progress

SLT Assessment progress is based on completion of:

- Proposed SLT

- SLT confidence

- SLT rationale

- assumptions status

### 10.3 Review & Release Stage Progress

Review & Release progress is based on completion of the Conduit Review Summary where visible.

## 11. Conduit Setup Workflow

Conduit setup is a stepped workflow.

Use the following steps:

1. Details
2. Source & Target Zones
3. Boundary, Trust & Segmentation
4. Proposed SLT
5. Assumptions
6. Review Summary

### 11.1 Architecture Stage Steps

Architecture includes:

Details
Source & Target Zones
Boundary, Trust & Segmentation

### 11.2 SLT Assessment Stage Steps

SLT Assessment includes:

Proposed SLT
Assumptions

### 11.3 Review Summary Step

Review Summary confirms the Conduit setup before ZCD Baseline submission.

## 12. Common Setup Actions

The Conduit setup screens use:

Save as Draft
Complete Step

### 12.1 Save as Draft

Save as Draft saves the current Conduit setup state without requiring all fields in the current step to be complete.

It should preserve partial work.

### 12.2 Complete Step

Complete Step validates the current step.

If validation passes, the step is marked complete.

If validation fails, the user remains on the step and validation messages are displayed.

### 12.3 Read-Only Versions

For read-only versions, both Save as Draft and Complete Step must be hidden or disabled.

## 13. Step 1: Details

### 13.1 Purpose

The Details step captures the core identity, ownership and purpose of the Conduit.

### 13.2 Fields

Use the following fields:

| Field | Required? | Notes |
| --- | --- | --- |
| Conduit name | Yes | User-facing Conduit name. |
| Conduit key | Yes / system-controlled | Generated or suggested by the system. |
| Conduit type | Yes | Controlled value. |
| Conduit owner | Yes | Person or team accountable for setup. |
| Conduit description | Yes | Explains what the Conduit is. |
| Operational purpose | Yes | Explains why the Conduit exists. |

### 13.3 Conduit Name Placeholder

e.g. OT Core Zone to Historian Reporting Conduit

### 13.4 Conduit Description Placeholder

e.g. Defines the controlled communication path between the OT Core Zone and the reporting Zone, including expected data transfer, boundary crossing and enforcement context.

### 13.5 Operational Purpose Placeholder

e.g. Enables approved transfer of OT monitoring or historian data between Zones while maintaining segmentation, access control and boundary enforcement expectations.

### 13.6 Validation Rules

Conduit name:

| Rule | Behaviour |
| --- | --- |
| Minimum length | Must be at least 3 characters. |
| Maximum length | Must not exceed 100 characters. |
| Spaces only | Not allowed. |

Conduit key:

| Rule | Behaviour |
| --- | --- |
| Minimum length | Must be at least 3 characters. |
| Maximum length | Must not exceed 12 characters. |
| Allowed characters | A-Z, 0-9, hyphens and underscores. |
| Spaces only | Not allowed. |
| Duplicate key | Not allowed within the baseline. |

Conduit description:

| Rule | Behaviour |
| --- | --- |
| Minimum length | Must be at least 20 characters. |
| Maximum length | Must not exceed 1500 characters. |
| Spaces only | Not allowed. |

Operational purpose:

| Rule | Behaviour |
| --- | --- |
| Minimum length | Must be at least 20 characters. |
| Maximum length | Must not exceed 1500 characters. |
| Spaces only | Not allowed. |

### 13.7 Character Limits

Use:

Conduit name: 0/100
Conduit key: 0/12
Conduit description: 0/1500
Operational purpose: 0/1500

If the character limit is exceeded, the input should display only the maximum allowed number of characters and show an error message.

## 14. Step 2: Source & Target Zones

### 14.1 Purpose

The Source & Target Zones step defines the Zone relationship represented by the Conduit.

This is the core architectural relationship for the Conduit.

### 14.2 Fields

Use:

Source Zone
Target Zone
Direction
Relationship description

### 14.3 Source Zone

The Source Zone is the Zone where the Conduit originates.

Source Zone selector modal:

Select source Zone

Subtitle:

Select the Zone where this Conduit originates.

Button:

Select Source Zone

### 14.4 Target Zone

The Target Zone is the Zone where the Conduit terminates.

Target Zone selector modal:

Select target Zone

Subtitle:

Select the Zone where this Conduit terminates.

Button:

Select Target Zone

### 14.5 Direction

Recommended direction options:

One-way outbound
One-way inbound
Bidirectional
Periodic transfer
Event-driven
Manual / ad hoc
Shared service relationship
Unknown

### 14.6 Relationship Description

Purpose:

The relationship description explains what the Source Zone and Target Zone relationship represents.

Placeholder:

e.g. OT Core Control Zone sends approved historian and monitoring data to the Historian Reporting Zone through a controlled, firewall-enforced path.

### 14.7 Step Completion Rule

The Source & Target Zones step cannot be completed unless:

- Source Zone is selected;

- Target Zone is selected;

- Source Zone and Target Zone are not the same;

- Direction is selected;

- duplicate Conduit checks have passed or warnings have been accepted where allowed.

## 15. Conduit Duplicate Prevention

Duplicate Conduits must be prevented based on relationship, not name.

The duplicate check should run after the user selects:

Source Zone
Target Zone
Direction
Conduit type

### 15.1 Hard Duplicate

Block completion when an existing active Conduit has:

Same Source Zone
Same Target Zone
Same Direction
Same Conduit type
Same active ZCD Baseline version
Existing Conduit is not excluded or deleted

Hard duplicate warning title:

Existing Conduit found

Body:

A Conduit with this Source Zone, Target Zone and Direction already exists. Open the existing Conduit instead of creating a duplicate.

Actions:

Open Existing Conduit
Change Selection

Hard duplicates must not allow Continue anyway.

### 15.2 Possible Duplicate

Warn when:

Same Source Zone and Target Zone but different Direction
Reversed Source/Target pair
Same Source/Target pair with related Conduit type
Similar Conduit name
Same linked Interface/Data Flow already mapped to another Conduit

Possible duplicate warning title:

Similar Conduit found

Body:

Check whether this is a separate communication path or a duplicate of an existing Conduit.

Actions:

View Similar Conduit
Continue Anyway

Continue Anyway is allowed only for possible duplicates.

### 15.3 Name-Only Similarity

Do not block purely on similar names.

Names are user-authored and may not reliably represent the underlying relationship.

## 16. Step 3: Boundary, Trust & Segmentation

### 16.1 Purpose

Boundary, Trust & Segmentation captures the security architecture context of the Conduit.

This step defines how the Conduit crosses boundaries, how it is enforced, and what trust assumptions apply.

### 16.2 Fields

Use:

Boundary crossing
IT/OT boundary presence
Boundary type
Enforcement point
Boundary description
Trust relationship
Segmentation approach
Boundary confidence
Authentication expectation
Encryption expectation
Boundary, trust & segmentation notes

### 16.3 Boundary Crossing

Use the standard indicator model:

Present
Not present
Unknown

Where the design currently uses Yes or No, final implementation should normalise to Present, Not present and Unknown if the field is treated as an indicator.

### 16.4 IT/OT Boundary Presence

Use:

Present
Not present
Unknown
Not applicable

### 16.5 Boundary Type Options

Recommended values:

IT/OT boundary
OT/OT boundary
Zone boundary
DMZ boundary
Remote access boundary
Execution partner boundary
Cloud / external service boundary
No boundary crossing
Unknown
Other

### 16.6 Enforcement Point Options

Recommended values:

Firewall
Router ACL
Data diode / one-way gateway
Jump host / bastion
VPN gateway
Application gateway
Identity / access control service
Manual control
No enforcement point
Unknown
Other

### 16.7 Trust Relationship Options

Recommended values:

No trust
Limited trust
Controlled trust
Trusted internal relationship
Shared service trust
Execution partner trust
Unknown

### 16.8 Segmentation Approach Options

Recommended values:

Firewall-enforced segmentation
VLAN segmentation
Physical separation
DMZ segmentation
Application-layer segmentation
Identity-based segmentation
Manual / procedural separation
Not segmented
Unknown
Other

### 16.9 Boundary Confidence Options

Use:

High
Medium
Low
Unknown

### 16.10 Authentication Expectation Options

Use:

Defined
Required
Unknown
Not required
Not applicable

### 16.11 Encryption Expectation Options

Use:

Used
Required
Unknown
Not used
Not applicable

### 16.12 Step Completion Rule

The Boundary, Trust & Segmentation step cannot be completed unless required boundary and segmentation fields are populated.

At minimum, completion requires:

- Boundary crossing

- IT/OT boundary presence

- Boundary type, where applicable

- Enforcement point, where applicable

- Trust relationship

- Segmentation approach

- Boundary confidence

- Authentication expectation

- Encryption expectation

## 17. Step 4: Proposed SLT

### 17.1 Purpose

The Proposed SLT step captures the proposed target security level for the Conduit.

This is not risk scoring.

It records the proposed security level, confidence and rationale to support downstream assessment.

### 17.2 Context Sections

The Proposed SLT screen should show read-only context sections before the input fields.

Recommended context sections:

Conduit Context
Architecture Context
SLT Proposal

### 17.3 Conduit Context

Conduit Context includes:

Conduit type
Source Zone
Source Zone proposed SLT
Source Zone criticality
Direction
Target Zone
Target Zone proposed SLT
Target Zone criticality

### 17.4 Architecture Context

Architecture Context includes:

Boundary crossing
IT/OT boundary presence
Enforcement point
Trust relationship
Segmentation approach
Boundary confidence
Remote access indication
Execution partner indication

### 17.5 SLT Proposal Fields

Use:

Proposed SLT
SLT confidence
SLT rationale

### 17.6 Proposed SLT Options

Use:

SL 0
SL 1
SL 2
SL 3
SL 4
Not Proposed

### 17.7 SLT Confidence Options

Use:

High
Medium
Low
Unknown

### 17.8 SLT Rationale Placeholder

e.g. SL 2 is proposed because the Conduit transfers OT monitoring data across a defined boundary using controlled services, firewall-enforced segmentation and defined authentication expectations.

### 17.9 SLT Rationale Validation

SLT rationale validation should enforce:

| Rule | Behaviour |
| --- | --- |
| Minimum length | Must be at least 20 characters. |
| Maximum length | Must not exceed 300 characters. |
| Spaces only | Not allowed. |

### 17.10 Rationale Rule

Conduit rationale must refer to the Conduit.

Correct:

SL 2 is proposed because the Conduit transfers OT monitoring data across a defined boundary using controlled services.

Incorrect:

SL 2 is proposed because the Zone supports core OT control and monitoring functions.

### 17.11 Step Completion Rule

The Proposed SLT step cannot be completed unless:

- Proposed SLT is selected;

- SLT confidence is selected;

- SLT rationale is provided;

- SLT rationale passes validation.

## 18. Step 5: Assumptions

### 18.1 Purpose

The Assumptions step captures assumptions made while defining the Conduit or proposing SLT.

Assumptions are required where information is incomplete, unconfirmed or dependent on future validation.

### 18.2 Table Columns

Use:

Assumption type
Assumption statement
Assumption rationale
Confidence level
Owner

### 18.3 Assumption Type Options

Recommended values:

Architecture assumption
Boundary assumption
Trust assumption
Segmentation assumption
Enforcement assumption
Protocol/service assumption
Authentication assumption
Encryption assumption
Remote access assumption
Execution partner assumption
Interface/data-flow assumption
Dependency assumption
Access path assumption
SLT assumption
Operational assumption
Safety assumption
Manual transfer assumption
Cloud/external service assumption
Design constraint
Legacy constraint
Unknown/unresolved assumption
Other

### 18.4 Confidence Level Options

Use:

High
Medium
Low
Unknown

### 18.5 Owner Options

Owner should use registered users, teams or roles.

Examples:

Engineering Lead
Project Owner
OT Security Lead
Engineering Team
Network Lead
Execution Partner Coordinator

### 18.6 Assumption Statement Validation

Assumption statement validation should enforce:

| Rule | Behaviour |
| --- | --- |
| Required | Must be populated. |
| Minimum length | Must be at least 20 characters. |
| Maximum length | Must not exceed the configured limit. |
| Spaces only | Not allowed. |

### 18.7 Assumption Rationale Validation

Assumption rationale validation should enforce:

| Rule | Behaviour |
| --- | --- |
| Required where configured | Must be populated if rationale is mandatory. |
| Minimum length | Must be at least 20 characters. |
| Maximum length | Must not exceed the configured limit. |
| Spaces only | Not allowed. |

### 18.8 Example Assumptions

Boundary assumption:

The Conduit is assumed to be enforced through the OT firewall between the OT Core Control Zone and the Historian Reporting Zone.

Execution partner assumption:

Execution partner remote access is assumed to use the approved remote support path and not direct connectivity into the Turbine Control Zone.

Segmentation assumption:

Communication between the Compressor Package Zone and OT Core Zone is assumed to remain restricted to approved control and status traffic.

Protocol/service assumption:

The exact protocol or service for the Conduit is not yet confirmed, but the Conduit is expected to support operational reporting traffic only.

### 18.9 No Assumptions Required

If no assumptions are required, the user should explicitly confirm that no assumptions are required.

Do not leave the assumptions step blank without a status.

### 18.10 Step Completion Rule

The Assumptions step can be completed when:

- at least one assumption is recorded; or

- the user explicitly confirms that no assumptions are required.

Where assumptions are recorded, required fields must pass validation.

## 19. Step 6: Review Summary

### 19.1 Purpose

The Review Summary step gives a final read-only summary of the Conduit setup.

It supports object-level review before the ZCD Baseline is submitted.

### 19.2 Sections

Use:

Conduit Details
Source & Target Zones
Boundary, Trust & Segmentation
Proposed SLT
Assumptions

### 19.3 Conduit Details Summary

Show:

Conduit name
Conduit type
Conduit owner
Conduit description
Operational purpose

### 19.4 Source & Target Zones Summary

Show:

Source Zone
Target Zone
Direction

### 19.5 Boundary, Trust & Segmentation Summary

Show:

Boundary crossing
IT/OT boundary presence
Boundary type
Enforcement point
Trust relationship
Segmentation approach
Boundary confidence
Authentication expectation
Encryption expectation

### 19.6 Proposed SLT Summary

Show:

Proposed SLT
SLT confidence
Rationale

### 19.7 Assumptions Summary

Group assumptions by assumption type where possible.

Example groups:

Boundary assumptions
Execution partner assumptions
Segmentation assumptions
Protocol/service assumptions

### 19.8 Behaviour

The Review Summary should be read-only.

Users who need to change content should return to the relevant setup step.

### 19.9 Completion

Completing Review Summary marks the Conduit as reviewed for Review & Release purposes.

## 20. Conduit Read-Only Behaviour

When Release state is read-only, Conduit setup must be view-only.

Read-only states:

- Submitted for Review

- Released

- Superseded

- Archived

Read-only behaviour includes:

- disable field editing

- disable table row creation

- disable table row deletion

- disable setup completion changes

- allow view and navigation

- allow export where supported

## 21. Conduit Data Quality Rules

### 21.1 Conduit Type Accuracy

Conduit type must reflect the primary function of the Conduit.

Example corrections:

| Scenario | Preferred Conduit type |
| --- | --- |
| OT Core Zone to Historian Reporting Zone | Historian / reporting or Data transfer |
| Historian Zone to Enterprise Reporting Zone | Data transfer or Historian / reporting |
| Execution Partner support into OT | Remote access or Execution partner access |
| Compressor Package Zone to OT Core Zone control path | Control communication |

### 21.2 Execution Partner Terminology

Use Execution Partner terminology consistently.

Correct:

Execution partner access
Execution partner assumption
Execution Partners Support Network to Turbine Control Zone Remote Access Conduit

Incorrect:

Execution partner access
Execution Partner access
Execution Partner support conduit

### 21.3 SLT Rationale Consistency

Conduit rationale must refer to the Conduit.

Correct:

The Conduit transfers OT monitoring data across a defined boundary.

Incorrect:

The Zone supports OT monitoring.

### 21.4 Confidence and Rationale Must Align

If confidence is High, the rationale must not state that confidence is low.

Either revise the rationale or change the confidence value.

### 21.5 Source and Target Must Be Valid

A Conduit cannot have the same Zone as both Source Zone and Target Zone.

A Conduit cannot be completed without both Source Zone and Target Zone.

### 21.6 Duplicate Conduits Must Be Prevented

A Conduit cannot duplicate another active Conduit with the same:

Source Zone
Target Zone
Direction
Conduit type
ZCD Baseline version

## 22. Acceptance Criteria

The Conduits capability is acceptable when:

- the Conduits tab displays the Conduit register

- the Conduit register includes the agreed MVP columns

- Create Conduit is available only for editable versions

- Conduit workflow states change by lifecycle stage

- Architecture uses Not started, In setup and Ready

- SLT Assessment uses Not started, In assessment and Assessed

- Review & Release uses In review and Reviewed where visible

- Conduit setup includes Details, Source & Target Zones, Boundary, Trust & Segmentation, Proposed SLT, Assumptions and Review Summary

- Source Zone and Target Zone are mandatory

- Source Zone and Target Zone cannot be the same

- duplicate Conduits are blocked or warned appropriately

- Proposed SLT includes SLT confidence and rationale

- Conduit SLT rationale refers to the Conduit

- assumptions are captured or explicitly confirmed as not required

- read-only release states prevent editing

- no risk scoring, control mapping, SLC or SLAC fields are introduced

## 23. Final Locked Rule

Conduits define controlled relationships between Source Zones and Target Zones within the ZCD Baseline.

The Conduits tab manages the Conduit register and opens Conduit setup.

Conduit setup covers Details, Source & Target Zones, Boundary, Trust & Segmentation, Proposed SLT, Assumptions and Review Summary.

Conduit duplicate prevention is based on Source Zone, Target Zone, Direction, Conduit type and ZCD Baseline version.

Conduit rationale must refer to the Conduit.

Conduits do not contain risk scoring, control mapping, SLC assessment or SLAC verification in ZCD MVP.

---

# 07. Interfaces & Data Flows

## 1. Document Purpose

This document defines the Interfaces & Data Flows capability within the ZCD workspace.

It covers:

- purpose of the Interfaces & Data Flows register

- difference between an interface and a data flow

- register ownership

- table columns

- source and target entity model

- field definitions

- controlled values

- linked Conduit relationship

- lifecycle behaviour

- validation rules

- read-only behaviour

- acceptance criteria

This document should be read after:

- 01_zcd_locked_principles.md

- 02_create_zcd_and_overview.md

- 03_lifecycle_navigation_and_stage_rules.md

- 04_workspace_tabs_and_registers.md

- 05_zones.md

- 06_conduits.md

## 2. Purpose

The Interfaces & Data Flows tab manages the global register of communication, access, service and data-flow records for the selected ZCD Baseline version.

It captures how information, commands, telemetry, services, remote access sessions, files or operational data move between architecture entities.

This register supports:

- Zone and Conduit traceability

- boundary crossing visibility

- remote access visibility

- Execution Partner access visibility

- IT/OT boundary context

- network segmentation context

- authentication and encryption expectations

- linked Conduit mapping

Interfaces & Data Flows are architecture baseline records. They are not risk records.

## 3. Interface Versus Data Flow

An **Interface** describes the connection or interaction between two architecture entities.

A **Data Flow** describes what moves across that connection.

The ZCD MVP combines these into one register because, in practice, OT architecture review needs both:

- the relationship between entities; and

- the nature of the information, service, access or communication crossing that relationship.

### 3.1 Interface Example

PLC network communicates with SCADA.

### 3.2 Data Flow Example

PLC process data is sent to SCADA for monitoring and alarms.

### 3.3 Combined Register Example

PLC network sends process data to SCADA for monitoring and alarms.

## 4. Register Type

Interfaces & Data Flows is a global ZCD register.

It is not owned by a single Zone.

It is not owned by a single Conduit.

It may link to one or more Conduits where those Conduits carry or represent the flow.

The register is part of the Architecture lifecycle stage.

During later stages it may be visible for context, but it should not become a risk treatment or control mapping workspace.

## 5. Table Columns

Use the following MVP table columns:

Interface key
Description
Source entity
Target entity
Interface type
Flow purpose
Direction
Connectivity type
External connectivity
Remote access
Remote access methods
Execution partner access
Access type
Boundary crossing
IT/OT boundary
Network segmentation
Authentication
Encryption
Linked conduit

## 6. Column Definitions

| Column | Purpose |
| --- | --- |
| Interface key | Stable system-generated identifier for the Interface/Data Flow record. |
| Description | Human-readable description of the interface or data flow. |
| Source entity | Entity where the communication, access, service or flow originates. |
| Target entity | Entity where the communication, access, service or flow terminates. |
| Interface type | Primary category of interface or interaction. |
| Flow purpose | Business or operational reason for the flow. |
| Direction | Direction of communication or flow. |
| Connectivity type | Technical connection pattern or channel. |
| External connectivity | Indicates whether the flow involves external connectivity. |
| Remote access | Indicates whether the flow includes remote access. |
| Remote access methods | Method or methods used for remote access. |
| Execution partner access | Indicates whether an Execution Partner is involved in access. |
| Access type | Nature of access where access is involved. |
| Boundary crossing | Indicates whether the flow crosses a defined boundary. |
| IT/OT boundary | Indicates IT/OT boundary context. |
| Network segmentation | Indicates segmentation context. |
| Authentication | Authentication expectation or state. |
| Encryption | Encryption expectation or state. |
| Linked conduit | Conduit that structurally carries or represents the Interface/Data Flow. |

## 7. Sticky Columns

The table is wide and should support horizontal scrolling.

Use sticky columns to keep identity and relationship context visible.

Recommended sticky columns:

Interface key
Description
Source entity
Target entity

Do not make too many columns sticky. It will make the table unusable.

## 8. Interface Key

Interface keys are system-generated.

Use a stable key format:

PEIF-000001
PEIF-000002
PEIF-000003

Do not allow users to manually edit Interface keys unless the platform explicitly supports controlled key override.

### 8.1 Key Rules

| Rule | Behaviour |
| --- | --- |
| Unique within baseline version | Required |
| Stable after creation | Required |
| User editable | No, unless controlled override is implemented |
| Displayed in selector modals | Yes |

## 9. Description

The Description field explains the interface or data flow in business-readable terms.

It should describe:

- source context;

- target context;

- what is communicated or accessed;

- why the flow exists.

### 9.1 Good Examples

PLC network sends process data to SCADA for monitoring and alarms.

Remote operators access SCADA system via secure VPN connection.

Historian transfers approved reporting data to the enterprise reporting environment.

### 9.2 Poor Examples

Data

VPN

Interface 1

Connection

### 9.3 Validation

Description should be required.

Recommended validation:

| Rule | Behaviour |
| --- | --- |
| Minimum length | 20 characters |
| Maximum length | 500 characters |
| Spaces only | Not allowed |

## 10. Source Entity

Source entity identifies where the communication, access, service or data flow originates.

It is a combined type-and-entity selector.

Display format:

<Type> · <Entity name>

Examples:

SBS · Water Treatment PLC Network
Zone · Northfield OT Core Control Zone
Execution Partner · SecureOps Ltd
External organisation · Enterprise Network
Cloud / hosted service · Execution Partner-hosted reporting service

### 10.1 Source Entity Type Options

Use controlled values:

Zone
Conduit
SBS
SBS
Shared service
External organisation
Execution Partner
Cloud / hosted service
Manual process
Identity / directory service
Logging / monitoring service
Backup / recovery service
Patch / update service
Engineering workstation / service
Remote access service
Other
Unknown

### 10.2 Source Entity Rules

Source entity is required.

The source entity must not be a free-text field only. It should be captured as:

- source entity type;

- source entity identifier, where selected from existing records;

- source entity display name.

Where Other is selected, the user should provide a custom source entity name.

## 11. Target Entity

Target entity identifies where the communication, access, service or data flow terminates.

It uses the same type-and-entity selector pattern as Source entity.

Display format:

<Type> · <Entity name>

Examples:

Zone · Northfield OT Core Control Zone
External organisation · Enterprise Network
SBS · Water Treatment PLC Network
Execution Partner · SecureOps Ltd

### 11.1 Target Entity Type Options

Use the same controlled values as Source entity:

Zone
Conduit
SBS
SBS
Shared service
External organisation
Execution Partner
Cloud / hosted service
Manual process
Identity / directory service
Logging / monitoring service
Backup / recovery service
Patch / update service
Engineering workstation / service
Remote access service
Other
Unknown

### 11.2 Target Entity Rules

Target entity is required.

The target entity must not be a free-text field only.

The same entity may only be both Source and Target where the user explicitly records a self-contained internal flow. This should be rare and should trigger a warning.

Suggested warning:

Source and Target entity are the same. Confirm this is an internal flow and not a selection error.

## 12. Interface Type

Interface type defines the primary category of the interface or interaction.

Use controlled values:

Control communication
Monitoring / telemetry
Engineering access
Remote access
Execution partner access
Data exchange
Data transfer
Historian / reporting
Security monitoring
Patch / update
Backup / recovery
Identity / directory service
Time synchronisation
Manual transfer
Cloud / external service
Safety interface
Shared service
Other
Unknown

### 12.1 Interface Type Rule

Interface type must describe the primary interface category.

Do not use Interface type to record risk level.

Do not use Interface type to record dependency type.

Do not use Interface type to record access method where a more specific field exists.

## 13. Flow Purpose

Flow purpose explains why the flow exists.

Use controlled values:

Control
Monitoring
Operational reporting
Engineering maintenance
Remote support
Execution partner support
Security monitoring
Authentication / authorisation
Logging
Backup / recovery
Patch management
Time synchronisation
File transfer
Manual export / import
Safety-related communication
Other
Unknown

### 13.1 Flow Purpose Rule

Flow purpose must describe the operational or business purpose.

It should not duplicate the Interface type unless the selected terms genuinely overlap.

Example:

Interface type: Remote access
Flow purpose: Execution partner support

Example:

Interface type: Data transfer
Flow purpose: Operational reporting

## 14. Direction

Direction describes the flow direction between Source entity and Target entity.

Use controlled values:

One-way outbound
One-way inbound
Bidirectional
Periodic transfer
Event-driven
Manual / ad hoc
Shared service relationship
Unknown

### 14.1 Direction Rule

Direction should be interpreted from the Source entity perspective.

For example:

Source entity: PLC Network
Target entity: SCADA
Direction: One-way outbound

means the PLC Network sends data outbound to SCADA.

## 15. Connectivity Type

Connectivity type describes the technical channel or connection pattern.

Use controlled values:

Wired network
VPN
Wireless
Firewall-routed
DMZ-routed
Jump host / bastion
Application gateway
Data diode / one-way gateway
Manual transfer
Cloud connection
Execution partner-managed connection
Not yet defined
Other
Unknown

### 15.1 Connectivity Type Rule

Connectivity type should describe the connection mechanism.

Do not use Connectivity type as a Dependency type.

For example:

VPN

is a valid Connectivity type, but not a valid Dependency type.

## 16. External Connectivity

External connectivity indicates whether the Interface/Data Flow involves connectivity beyond the expected internal OT project boundary.

Use the standard indicator model:

Present
Not present
Unknown

### 16.1 External Connectivity Rule

Use Present where the flow touches or depends on:

- enterprise network;

- external organisation;

- Execution Partner network;

- cloud / hosted service;

- remote access service outside local OT boundary;

- externally managed network or service.

Use Not present where the flow remains within the defined internal OT boundary.

Use Unknown where the connectivity context is not yet confirmed.

## 17. Remote Access

Remote access indicates whether the Interface/Data Flow includes remote access.

Use the standard indicator model:

Present
Not present
Unknown

### 17.1 Remote Access Rule

Use Present where the flow enables or represents remote access into, across or out of the ZCD baseline.

Use Not present where the flow does not include remote access.

Use Unknown where remote access involvement is not yet confirmed.

## 18. Remote Access Methods

Remote access methods describe how remote access is provided.

Use controlled values:

None
VPN
Remote desktop protocol
Execution partner remote access tool
Web portal
Direct network access
Jump host / bastion
Privileged access workstation
Temporary support session
Manual file transfer
Other
Unknown

### 18.1 Remote Access Methods Rule

If Remote access is Not present, Remote access methods should be:

None

or:

Not applicable

Do not allow incompatible combinations such as:

Remote access: Not present
Remote access methods: VPN

unless the record is deliberately representing a potential future state, in which case Remote access should be Unknown.

## 19. Execution Partner Access

Execution partner access indicates whether an Execution Partner participates in or uses the interface or data flow.

Use the standard indicator model:

Present
Not present
Unknown

### 19.1 Execution Partner Access Rule

Use Present where the flow involves:

- Execution Partner remote access;

- Execution Partner managed service;

- Execution Partner support session;

- Execution Partner hosted access;

- Execution Partner integration or data exchange.

Use Not present where no Execution Partner is involved.

Use Unknown where involvement is not yet confirmed.

Do not use:

Required
Not required

for this field in final implementation.

Those values are not consistent with the indicator model.

## 20. Access Type

Access type describes the nature of access where the flow includes access.

Use controlled values:

Permanent
Temporary
Ad hoc
Break-glass
Not applicable
Unknown

### 20.1 Access Type Rule

If Interface type is not access-related and Remote access is Not present, Access type should normally be:

Not applicable

If the access model is not yet known, use:

Unknown

## 21. Boundary Crossing

Boundary crossing indicates whether the Interface/Data Flow crosses a defined architecture boundary.

Use the standard indicator model:

Present
Not present
Unknown

### 21.1 Boundary Crossing Rule

Use Present where the flow crosses:

- Zone boundary;

- Conduit boundary;

- IT/OT boundary;

- DMZ boundary;

- remote access boundary;

- Execution Partner boundary;

- external service boundary.

Use Not present where the flow remains within the same defined boundary.

Use Unknown where the boundary context has not yet been confirmed.

Do not use Yes and No in final implementation.

## 22. IT/OT Boundary

IT/OT boundary describes whether the flow crosses or relates to the IT/OT boundary.

Use controlled values:

Defined
Partially defined
Unknown
Not applicable

### 22.1 IT/OT Boundary Rule

Use Defined where the boundary is known and documented.

Use Partially defined where the boundary is understood but enforcement or design detail is incomplete.

Use Unknown where the boundary relationship is not yet confirmed.

Use Not applicable where the flow does not relate to an IT/OT boundary.

## 23. Network Segmentation

Network segmentation describes the segmentation context for the flow.

Use controlled values:

Fully segmented
Partially segmented
Unknown
Not applicable

### 23.1 Network Segmentation Rule

Use Fully segmented where segmentation is defined and enforced.

Use Partially segmented where segmentation exists but has incomplete design or enforcement.

Use Unknown where segmentation has not been confirmed.

Use Not applicable where segmentation is not relevant to the flow.

## 24. Authentication

Authentication describes authentication expectations or current authentication status.

Use controlled values:

Required
Defined
Unknown
Not required
Not applicable

### 24.1 Authentication Rule

Use Defined where authentication method or requirement is known.

Use Required where authentication is required but the method is not yet fully defined.

Use Unknown where authentication context is not confirmed.

Use Not required only where the architecture explicitly does not require authentication.

Use Not applicable where the concept does not apply.

## 25. Encryption

Encryption describes encryption expectations or current encryption status.

Use controlled values:

Used
Required
Unknown
Not used
Not applicable

### 25.1 Encryption Rule

Use Used where encryption is known to be present.

Use Required where encryption is required but method or implementation is not yet confirmed.

Use Unknown where encryption context is not confirmed.

Use Not used only where encryption is explicitly not used.

Use Not applicable where encryption does not apply.

## 26. Linked Conduit

Linked conduit identifies the Conduit that structurally carries or represents the Interface/Data Flow.

Use:

Linked conduit

Do not use:

Related conduit

for this field.

### 26.1 Linked Conduit Rule

A Linked conduit is structural.

It should refer to one or more existing Conduit records in the same ZCD Baseline version.

A flow may be linked to multiple Conduits only where the flow genuinely traverses or is represented by multiple Conduits.

### 26.2 Linked Conduit Display

Display:

<Conduit key>
<Conduit name>

Example:

COND-03
OT Core Zone to Historian Reporting Conduit

### 26.3 Linked Conduit Modal

Modal title:

Select linked Conduit

Subtitle:

Select one or more Conduits that carry or represent this Interface/Data Flow. Linked Conduits help show how the flow crosses Zone boundaries or supports a defined communication path.

Search placeholder:

Search by Conduit key, name, type, Source Zone or Target Zone

Primary button:

Select Conduit

Table columns:

Conduit key
Conduit name
Conduit type
Source Zone
Target Zone
Direction
Owner

## 27. Add Interface/Data Flow Action

When the selected version is editable, show:

Add Interface/Data Flow

The action creates a new editable row or opens the add interaction, depending on the implementation pattern.

When the selected version is read-only, hide or disable this action.

Read-only states:

- Submitted for Review

- Released

- Superseded

- Archived

## 28. Table Behaviour

### 28.1 Search

Use:

Search by keywords...

Search should cover:

- Interface key

- Description

- Source entity

- Target entity

- Interface type

- Flow purpose

- Linked conduit

### 28.2 Editing

For editable versions, the register supports table editing.

For read-only versions, the register is view-only.

### 28.3 Horizontal Scrolling

The table should support horizontal scrolling.

Do not split the MVP register into multiple nested pages.

### 28.4 Row Drawer

Do not implement row drawers in MVP.

Use the wide editable table and controlled selector modals.

## 29. Validation Rules

### 29.1 Required Fields

Recommended required fields:

Interface key
Description
Source entity
Target entity
Interface type
Flow purpose
Direction
Connectivity type
External connectivity
Remote access
Execution partner access
Boundary crossing
Linked conduit

Authentication and Encryption may be required depending on configuration.

### 29.2 Required Field Error

Use:

This field is required.

### 29.3 Incompatible Values

The system should warn or block incompatible values.

Examples:

| Condition | Behaviour |
| --- | --- |
| Remote access = Not present and Remote access methods = VPN | Block or warn. |
| Execution partner access = Not present and Source entity = Execution Partner | Warn. |
| Boundary crossing = Not present and IT/OT boundary = Defined | Warn. |
| Source entity and Target entity are the same | Warn. |
| Linked conduit does not connect relevant Zones | Warn. |

## 30. Lifecycle Behaviour

### 30.1 Architecture

Interfaces & Data Flows are created and edited during Architecture.

### 30.2 SLT Assessment

During SLT Assessment, the register should usually remain visible for context.

Editing may remain allowed while the version is editable, but teams should avoid uncontrolled architecture churn after SLT assessment has started.

If the platform supports stricter controls, changes to Interface/Data Flow records during SLT Assessment should mark affected SLT records as needing review.

### 30.3 Review & Release

During Review & Release, the register should be view-only for submission readiness.

If changes are required, the user should return to the relevant earlier stage while the version is still editable.

### 30.4 Submitted or Released Versions

When the Release state is Submitted for Review, Released, Superseded or Archived, the register is read-only.

## 31. Data Quality Rules

### 31.1 Indicator Consistency

Use:

Present
Not present
Unknown

for indicator fields.

Do not mix:

Yes / No
Required / Not required
Present / Not present

inside the same indicator family.

### 31.2 Execution Partner Terminology

Correct:

Execution partner access
Execution Partner · SecureOps Ltd
Execution partner remote access tool

Incorrect:

Execution partner access
Execution Partner access
Execution Partner remote access
execution partner support path

### 31.3 Linked Conduit Consistency

The Linked conduit should make sense for the Source entity, Target entity and Direction.

If the Linked conduit does not align to the Source and Target context, show a warning.

Suggested warning:

The selected Conduit does not appear to match the Source and Target entity context. Confirm this relationship before saving.

### 31.4 Description Quality

Descriptions must explain the flow, not just the technology.

Correct:

Remote operators access SCADA system via secure VPN connection.

Poor:

VPN.

### 31.5 Placeholder Data

Example rows in design screens may be placeholder content for developer implementation.

The product must still enforce valid field logic and controlled values.

## 32. Read-Only Behaviour

When the selected version is read-only:

- disable add action;

- disable inline editing;

- disable row deletion;

- disable selector changes;

- allow search;

- allow scrolling;

- allow view-only linked Conduit navigation where supported.

Read-only states:

- Submitted for Review

- Released

- Superseded

- Archived

## 33. Acceptance Criteria

The Interfaces & Data Flows capability is acceptable when:

- the tab displays the agreed MVP columns;

- records are managed as a global ZCD register;

- Source entity and Target entity use type-and-entity selectors;

- Interface type and Flow purpose use controlled values;

- indicator fields use Present, Not present and Unknown;

- Remote access methods are consistent with Remote access status;

- Execution partner access uses Execution Partner terminology;

- Linked conduit uses a structural Conduit selector;

- wide table scrolling is supported;

- add/edit/delete actions are disabled for read-only versions;

- no risk scoring, control mapping, SLC or SLAC fields are introduced;

- records can support later traceability to Dependencies, Access Paths, Conduits and SLT Summary.

## 34. Final Locked Rule

Interfaces & Data Flows are global ZCD architecture records.

They capture the source, target, purpose, direction, connectivity, access, boundary and linked Conduit context for communication, service, access and data-flow relationships.

Source entity and Target entity use type-and-entity selectors.

Linked conduit is a structural relationship.

Indicator fields use Present, Not present and Unknown.

The register does not perform risk scoring, control mapping, SLC assessment or SLAC verification in ZCD MVP.

---

# 08. Dependencies

## 1. Document Purpose

This document defines the Dependencies capability within the ZCD workspace.

It covers:

- purpose of the Dependencies register

- dependency model

- affected object and dependency item model

- table columns

- controlled values

- relationship with Interfaces & Data Flows

- relationship with Access Paths

- lifecycle behaviour

- validation rules

- read-only behaviour

- data quality rules

- acceptance criteria

This document should be read after:

- 01_zcd_locked_principles.md

- 02_create_zcd_and_overview.md

- 03_lifecycle_navigation_and_stage_rules.md

- 04_workspace_tabs_and_registers.md

- 05_zones.md

- 06_conduits.md

- 07_interfaces_and_data_flows.md

## 2. Purpose

The Dependencies tab manages the global dependency register for the selected ZCD Baseline version.

A Dependency captures where a Zone, Conduit, Interface/Data Flow, Access Path, SBS or supporting service relies on another object, service, organisation, process or capability.

The Dependencies register is used to make dependency assumptions visible before Solution Risk Assessment.

It supports:

- architecture traceability

- dependency visibility

- external dependency identification

- Execution Partner dependency identification

- boundary impact visibility

- SLT impact visibility

- relationship to Interfaces & Data Flows

- relationship to Access Paths

Dependencies are architecture baseline records.

They are not risk records.

## 3. Dependency Model

A Dependency record answers five core questions:

- What object is affected?

- What does it depend on?

- What type of dependency is it?

- What happens if the dependency fails?

- Does the dependency affect boundary or SLT context?

The model is:

Affected object -> depends on -> Dependency item

Example:

Water Treatment PLC Network -> depends on -> Shared time service

Example:

Remote access into SCADA -> depends on -> Execution Partner VPN service

## 4. Register Type

Dependencies is a global ZCD register.

It is not owned by a single Zone setup workflow.

It is not owned by a single Conduit setup workflow.

A Dependency may relate to:

- Zone

- Conduit

- Interface/Data Flow

- Access Path

- SBS

- SBS

- Shared service

- External organisation

- Execution Partner

- Cloud / hosted service

- Manual process

- Other architecture object

The Dependencies register sits primarily in the Architecture lifecycle stage.

During SLT Assessment and Review & Release, it remains available for context.

## 5. Table Columns

Use the following MVP table columns:

Dependency key
Dependency name
Description
Affected object
Dependency item
Dependency type
Direction
Dependency relevance
Failure mode
External dependency
Execution partner dependency
Related interface/data flow
Related access path
Boundary impact
SLT impact

A later implementation may add:

Dependency confidence
Owner
Last updated

where required.

## 6. Column Definitions

| Column | Purpose |
| --- | --- |
| Dependency key | Stable system-generated dependency identifier. |
| Dependency name | User-facing dependency name. |
| Description | Explanation of the dependency and why it matters. |
| Affected object | Object affected by the dependency. |
| Dependency item | Object, service, organisation, process or capability being depended on. |
| Dependency type | Category of dependency. |
| Direction | Direction of dependency relationship. |
| Dependency relevance | Significance of the dependency to the affected object. |
| Failure mode | Expected consequence if the dependency fails. |
| External dependency | Indicates whether the dependency is external to the expected internal boundary. |
| Execution partner dependency | Indicates whether the dependency involves an Execution Partner. |
| Related interface/data flow | Interface/Data Flow records linked to the dependency. |
| Related access path | Access Path records linked to the dependency. |
| Boundary impact | Indicates whether the dependency affects boundary context. |
| SLT impact | Indicates whether the dependency affects proposed SLT context. |

## 7. Sticky Columns

The Dependencies table is wide and should support horizontal scrolling.

Use sticky columns to keep dependency identity and relationship context visible.

Recommended sticky columns:

Dependency key
Dependency name
Affected object
Dependency item

Do not make too many columns sticky. It will compromise usability.

## 8. Dependency Key

Dependency keys are system-generated.

Use a stable key format:

PDEP-000001
PDEP-000002
PDEP-000003

Do not allow users to manually edit Dependency keys unless the platform explicitly supports controlled key override.

### 8.1 Key Rules

| Rule | Behaviour |
| --- | --- |
| Unique within baseline version | Required |
| Stable after creation | Required |
| User editable | No, unless controlled override is implemented |
| Displayed in selector modals | Yes |

## 9. Dependency Name

Dependency name should describe the dependency clearly.

### 9.1 Good Examples

Shared Time Service Dependency

Execution Partners VPN Dependency

Historian Reporting Service Dependency

Engineering Workstation Patch Service Dependency

### 9.2 Poor Examples

Dependency 1

VPN

Network thing

Support

### 9.3 Naming Pattern

Recommended pattern:

<Dependency item or service> Dependency

Examples:

Shared Time Service Dependency
Execution Partners VPN Dependency
Logging Service Dependency
Remote Access Service Dependency

## 10. Description

The Description field explains the dependency in operationally meaningful language.

It should capture:

- affected object;

- dependency item;

- reason for dependency;

- operational consequence or context.

### 10.1 Good Examples

Water Treatment PLC Network depends on shared time synchronisation for event sequencing, logging and operational correlation.

Remote operators access the SCADA system through an Execution Partner VPN service.

The Historian Reporting Zone depends on the approved data transfer path from the OT Core Control Zone.

### 10.2 Poor Examples

Time service.

VPN.

Needed.

### 10.3 Validation

Description should be required.

Recommended validation:

| Rule | Behaviour |
| --- | --- |
| Minimum length | 20 characters |
| Maximum length | 500 characters |
| Spaces only | Not allowed |

## 11. Affected Object

Affected object identifies the object impacted by the dependency.

It is a combined type-and-object selector.

Display format:

<Type> · <Object name>

Examples:

SBS · Water Treatment PLC Network
Interface/Data Flow · PLC network sends process data to SCADA
Zone · Northfield OT Core Control Zone
Conduit · OT Core Zone to Historian Reporting Conduit
Access Path · SecureOps Remote Access to SCADA Access Path

### 11.1 Affected Object Type Options

Use controlled values:

Zone
Conduit
Interface/Data Flow
Access Path
SBS
SBS
Shared service
External entity
Other
Unknown

### 11.2 Affected Object Rules

Affected object is required.

The affected object must be captured as:

- affected object type;

- affected object identifier, where selected from existing records;

- affected object display name.

Where Other is selected, the user should provide a custom affected object name.

## 12. Dependency Item

Dependency item identifies what the affected object depends on.

It is a combined type-and-object selector.

Display format:

<Type> · <Dependency item name>

Examples:

Shared service · Shared time service
Execution Partner · SecureOps Ltd
Remote access service · Execution Partner VPN service
Identity / directory service · OT Active Directory
Logging / monitoring service · Central OT logging platform

### 12.1 Dependency Item Type Options

Use controlled values:

Zone
Conduit
Interface/Data Flow
Access Path
SBS
SBS
Shared service
External organisation
Execution Partner
Cloud / hosted service
Manual process
Identity / directory service
Logging / monitoring service
Backup / recovery service
Patch / update service
Engineering workstation / service
Remote access service
Time synchronisation service
Network infrastructure
Firewall / enforcement point
Data store / historian
Other
Unknown

### 12.2 Dependency Item Rules

Dependency item is required.

The dependency item must not be free-text only.

The system should store:

- dependency item type;

- dependency item identifier, where selected from existing records;

- dependency item display name.

Where Other is selected, the user should provide a custom dependency item name.

## 13. Dependency Type

Dependency type describes the category of dependency.

Use controlled values:

Authentication dependency
Authorisation dependency
Remote access dependency
Network routing dependency
Firewall / enforcement dependency
Shared service dependency
Domain / directory dependency
Logging / monitoring dependency
Backup / recovery dependency
Engineering access dependency
Data flow dependency
Safety dependency
Execution partner dependency
Patch / update dependency
Time synchronisation dependency
Operational dependency
Physical access dependency
Cloud service dependency
Manual transfer dependency
Historian / reporting dependency
Configuration dependency
Other
Unknown

### 13.1 Dependency Type Rule

Dependency type must describe a dependency category.

Do not use interface technologies, connectivity methods or flow purposes as Dependency type values.

Correct:

Remote access dependency
Time synchronisation dependency
Authentication dependency
Firewall / enforcement dependency

Incorrect:

VPN
Wired network
Data exchange
Operational reporting
Remote access

## 14. Direction

Direction describes how the dependency relationship behaves from the perspective of the affected object.

Use controlled values:

Inbound
Outbound
Bidirectional
Shared
Unknown

### 14.1 Direction Rule

Use Inbound where the affected object receives or relies on a dependency coming into it.

Use Outbound where the affected object relies on an external object or service it calls out to.

Use Bidirectional where both sides have mutual dependency.

Use Shared where multiple objects rely on the same dependency item without a simple directional relationship.

Use Unknown where direction is not confirmed.

## 15. Dependency Relevance

Dependency relevance describes the importance of the dependency to the affected object.

Use controlled values:

None
Low
Medium
High
Critical
Unknown

### 15.1 Relevance Rule

Use Critical only where failure of the dependency would materially prevent operation, access, visibility or safety-relevant function.

Use High where failure would materially degrade operation or visibility.

Use Medium where failure causes operational friction or partial loss.

Use Low where the dependency has limited operational effect.

Use Unknown where impact has not been confirmed.

## 16. Failure Mode

Failure mode describes what is expected to happen if the dependency fails.

Use controlled values:

Loss of service
Loss of visibility
Loss of control
Loss of authentication
Loss of authorisation
Loss of logging
Loss of monitoring
Loss of data transfer
Loss of backup / recovery
Loss of time synchronisation
Boundary enforcement degraded
Segmentation degraded
Execution partner support unavailable
Manual workaround required
Operational delay
Safety function affected
Unknown impact
Other

### 16.1 Failure Mode Rule

Failure mode should describe the consequence, not the dependency itself.

Correct:

Loss of time synchronisation
Execution partner support unavailable
Boundary enforcement degraded

Incorrect:

Time service
VPN
Firewall

## 17. External Dependency

External dependency indicates whether the dependency is outside the expected internal OT project boundary.

Use the standard indicator model:

Present
Not present
Unknown

### 17.1 External Dependency Rule

Use Present where the dependency item is:

- an external organisation;

- an Execution Partner;

- a cloud / hosted service;

- externally managed service;

- external remote access service;

- enterprise service outside the defined OT project boundary.

Use Not present where the dependency is internal to the defined OT environment.

Use Unknown where the dependency boundary has not been confirmed.

## 18. Execution Partner Dependency

Execution partner dependency indicates whether the dependency involves an Execution Partner.

Use the standard indicator model:

Present
Not present
Unknown

### 18.1 Execution Partner Dependency Rule

Use Present where the dependency involves:

- Execution Partner access;

- Execution Partner support;

- Execution Partner managed service;

- Execution Partner hosted service;

- Execution Partner remote access service;

- Execution Partner operational dependency.

Use Not present where no Execution Partner is involved.

Use Unknown where Execution Partner involvement has not been confirmed.

Do not use execution partner, execution partner, execution partner or execution partner terminology in this field.

## 19. Related Interface/Data Flow

Related interface/data flow links the dependency to one or more Interface/Data Flow records.

Use:

Related interface/data flow

because this is contextual.

Do not use:

Linked interface/data flow

unless the platform later defines this as a structural relationship.

### 19.1 Modal Title

Select related Interface/Data Flow

### 19.2 Modal Subtitle

Use:

Select one or more Interface/Data Flow records that this dependency supports, relies on, or affects.

### 19.3 Search Placeholder

Search by Interface key, description, Source entity, Target entity or Interface type

### 19.4 Primary Button

Select Interface/Data Flow

### 19.5 Modal Table Columns

Use:

Interface key
Description
Source entity
Target entity
Interface type
Direction
Remote access
Execution partner access
Boundary crossing

### 19.6 Relationship Rule

The selected Interface/Data Flow should represent a genuine relationship to the dependency.

Do not link a Dependency to an unrelated flow just because it exists in the same baseline.

## 20. Related Access Path

Related access path links the dependency to one or more Access Path records.

Use:

Related access path

because this is contextual.

### 20.1 Modal Title

Select related Access Path

### 20.2 Modal Subtitle

Select one or more Access Paths linked to this dependency.

### 20.3 Search Placeholder

Search by Access path key, name, Related object, Source entity or Access method

### 20.4 Primary Button

Select Access Path

### 20.5 Modal Table Columns

Use:

Access path key
Access path name
Related object
Source entity
Actor type
Access path type
Access method
Remote access
Execution partner access
Privileged access

### 20.6 Relationship Rule

The selected Access Path should represent a genuine relationship to the dependency.

Example:

A dependency on an Execution Partner VPN service should relate to the Access Path that uses that VPN service.

## 21. Boundary Impact

Boundary impact indicates whether the dependency affects architecture boundary context.

Use the standard indicator model:

Present
Not present
Unknown
Not applicable

### 21.1 Boundary Impact Rule

Use Present where the dependency affects:

- boundary enforcement;

- segmentation;

- access boundary;

- IT/OT boundary;

- DMZ boundary;

- remote access boundary;

- Execution Partner boundary.

Use Not present where the dependency does not affect boundary context.

Use Unknown where impact is not confirmed.

Use Not applicable only where boundary impact cannot reasonably apply.

## 22. SLT Impact

SLT impact indicates whether the dependency affects proposed SLT context.

Use the standard indicator model:

Present
Not present
Unknown
Not applicable

### 22.1 SLT Impact Rule

Use Present where the dependency may affect:

- proposed SLT;

- SLT confidence;

- SLT rationale;

- assumptions;

- boundary confidence;

- remote access exposure;

- Execution Partner exposure.

Use Not present where the dependency has no expected SLT relevance.

Use Unknown where SLT relevance has not been confirmed.

Use Not applicable only where SLT impact cannot reasonably apply.

## 23. Add Dependency Action

When the selected version is editable, show:

Add Dependency

The action creates a new editable row or opens the add interaction, depending on implementation pattern.

When the selected version is read-only, hide or disable this action.

Read-only states:

- Submitted for Review

- Released

- Superseded

- Archived

## 24. Table Behaviour

### 24.1 Search

Use:

Search by keywords...

Search should cover:

- Dependency key

- Dependency name

- Description

- Affected object

- Dependency item

- Dependency type

- Related interface/data flow

- Related access path

### 24.2 Editing

For editable versions, the register supports table editing.

For read-only versions, the register is view-only.

### 24.3 Horizontal Scrolling

The table should support horizontal scrolling.

Do not split the MVP register into multiple nested pages.

### 24.4 Row Drawer

Do not implement row drawers in MVP.

Use the wide editable table and controlled selector modals.

## 25. Validation Rules

### 25.1 Required Fields

Recommended required fields:

Dependency key
Dependency name
Description
Affected object
Dependency item
Dependency type
Direction
Dependency relevance
Failure mode
External dependency
Execution partner dependency
Boundary impact
SLT impact

Related interface/data flow and Related access path may be optional, but should be strongly encouraged where relevant.

### 25.2 Required Field Error

Use:

This field is required.

### 25.3 Incompatible Values

The system should warn or block incompatible values.

Examples:

| Condition | Behaviour |
| --- | --- |
| Dependency item type = Execution Partner and Execution partner dependency = Not present | Warn or block. |
| Dependency item type = External organisation and External dependency = Not present | Warn. |
| Dependency type = Execution partner dependency and Execution partner dependency = Not present | Block. |
| Failure mode is blank | Block. |
| Boundary impact = Present but no related boundary context exists | Warn. |
| SLT impact = Present but no SLT rationale or assumption exists | Warn. |

## 26. Lifecycle Behaviour

### 26.1 Architecture

Dependencies are created and edited during Architecture.

### 26.2 SLT Assessment

During SLT Assessment, the Dependencies register remains visible for context.

Editing may remain allowed while the version is editable, but changes during SLT Assessment may affect proposed SLT.

If the platform supports stricter controls, changes to dependency records during SLT Assessment should mark affected Zone or Conduit SLT records as needing review.

### 26.3 Review & Release

During Review & Release, the register should be view-only for submission readiness.

If changes are required, the user should return to the relevant earlier stage while the version is still editable.

### 26.4 Submitted or Released Versions

When the Release state is Submitted for Review, Released, Superseded or Archived, the register is read-only.

## 27. Data Quality Rules

### 27.1 Placeholder Data

Example rows in design screens may be placeholder content for developer implementation.

The product must still enforce valid field logic and controlled values.

### 27.2 Dependency Type Quality

Dependency type must not duplicate Interface type, Connectivity type or Access method values.

Incorrect:

VPN
Remote access
Wired network
Operational reporting

Correct:

Remote access dependency
Network routing dependency
Time synchronisation dependency
Historian / reporting dependency

### 27.3 Execution Partner Consistency

If a dependency item is an Execution Partner or Execution Partner service, then:

Execution partner dependency = Present

If the dependency is outside the OT project boundary, then:

External dependency = Present

### 27.4 Related Record Consistency

A Dependency should only relate to Interface/Data Flow and Access Path records that genuinely support, rely on or are affected by the dependency.

Do not link unrelated records for convenience.

### 27.5 Failure Mode Quality

Failure mode should describe consequence.

Correct:

Execution partner support unavailable
Loss of time synchronisation
Boundary enforcement degraded

Incorrect:

VPN
Time service
Firewall

## 28. Read-Only Behaviour

When the selected version is read-only:

- disable add action;

- disable inline editing;

- disable row deletion;

- disable selector changes;

- allow search;

- allow scrolling;

- allow view-only related record navigation where supported.

Read-only states:

- Submitted for Review

- Released

- Superseded

- Archived

## 29. Acceptance Criteria

The Dependencies capability is acceptable when:

- the tab displays the agreed MVP columns;

- records are managed as a global ZCD register;

- Affected object and Dependency item use type-and-object selectors;

- Dependency type uses controlled dependency categories;

- External dependency uses Present, Not present and Unknown;

- Execution partner dependency uses Present, Not present and Unknown;

- Related interface/data flow uses a contextual selector;

- Related access path uses a contextual selector;

- Boundary impact and SLT impact are captured;

- table editing is disabled for read-only versions;

- no risk scoring, control mapping, SLC or SLAC fields are introduced;

- records support traceability to Interfaces & Data Flows, Access Paths and SLT context.

## 30. Final Locked Rule

Dependencies are global ZCD architecture records.

A Dependency records what an affected object depends on, the type of dependency, the failure mode and whether the dependency affects boundary or SLT context.

Affected object and Dependency item use type-and-object selectors.

Related interface/data flow and Related access path are contextual relationships.

Execution Partner dependency must use Execution Partner terminology.

Dependency records do not perform risk scoring, control mapping, SLC assessment or SLAC verification in ZCD MVP.

---

# 09. Access Paths

## 1. Document Purpose

This document defines the Access Paths capability within the ZCD workspace.

It covers:

- purpose of the Access Paths register

- access path model

- related object and source entity model

- table columns

- controlled values

- relationship with Interfaces & Data Flows

- relationship with Dependencies

- lifecycle behaviour

- validation rules

- read-only behaviour

- data quality rules

- acceptance criteria

This document should be read after:

- 01_zcd_locked_principles.md

- 02_create_zcd_and_overview.md

- 03_lifecycle_navigation_and_stage_rules.md

- 04_workspace_tabs_and_registers.md

- 05_zones.md

- 06_conduits.md

- 07_interfaces_and_data_flows.md

- 08_dependencies.md

## 2. Purpose

The Access Paths tab manages the global access path register for the selected ZCD Baseline version.

An Access Path captures how a user, team, account, service, system process, Execution Partner or external organisation accesses or supports a related architecture object.

The Access Paths register is used to make access routes visible before Solution Risk Assessment.

It supports:

- remote access visibility

- Execution Partner access visibility

- privileged access visibility

- authentication context

- encryption context

- access method traceability

- relationship to Interfaces & Data Flows

- relationship to Dependencies

- boundary and SLT context

Access Paths are architecture baseline records.

They are not risk records.

## 3. Access Path Model

An Access Path record answers six core questions:

- What object is being accessed or supported?

- Who or what initiates the access?

- What type of actor is involved?

- What type of access path is it?

- What method is used?

- Does the access involve remote, Execution Partner or privileged access?

The model is:

Source entity -> accesses/supports -> Related object

Example:

OT Engineering Team -> accesses -> Water Treatment PLC Network

Example:

SecureOps Ltd -> remotely accesses -> SCADA system

## 4. Register Type

Access Paths is a global ZCD register.

It is not owned by a single Zone setup workflow.

It is not owned by a single Conduit setup workflow.

An Access Path may relate to:

- Zone

- Conduit

- Interface/Data Flow

- Dependency

- SBS

- SBS

- Shared service

- External entity

- Other architecture object

The Access Paths register sits primarily in the Architecture lifecycle stage.

During SLT Assessment and Review & Release, it remains available for context.

## 5. Table Columns

Use the following MVP table columns:

Access path key
Access path name
Description
Related object
Source entity
Actor type
Access path type
Access method
Remote access
Execution partner access
Privileged access
Authentication method
Encryption method
Related interface/data flow

A later implementation may add:

Related dependency
Owner
Last updated

where required.

## 6. Column Definitions

| Column | Purpose |
| --- | --- |
| Access path key | Stable system-generated Access Path identifier. |
| Access path name | User-facing access path name. |
| Description | Explanation of the access route and why it exists. |
| Related object | Object being accessed, supported or associated with the access path. |
| Source entity | User, team, account, service, system process, Execution Partner or external organisation initiating access. |
| Actor type | Type of actor performing or initiating access. |
| Access path type | Category of access route. |
| Access method | Technical or operational method used for access. |
| Remote access | Indicates whether the access path involves remote access. |
| Execution partner access | Indicates whether an Execution Partner is involved. |
| Privileged access | Indicates whether the access path involves privileged access. |
| Authentication method | Authentication method or expectation. |
| Encryption method | Encryption method or expectation. |
| Related interface/data flow | Interface/Data Flow record associated with the access path. |

## 7. Sticky Columns

The Access Paths table is wide and should support horizontal scrolling.

Use sticky columns to keep identity and relationship context visible.

Recommended sticky columns:

Access path key
Access path name
Related object
Source entity

Do not make too many columns sticky. It will compromise usability.

## 8. Access Path Key

Access Path keys are system-generated.

Use a stable key format:

PAP-000001
PAP-000002
PAP-000003

Do not allow users to manually edit Access Path keys unless the platform explicitly supports controlled key override.

### 8.1 Key Rules

| Rule | Behaviour |
| --- | --- |
| Unique within baseline version | Required |
| Stable after creation | Required |
| User editable | No, unless controlled override is implemented |
| Displayed in selector modals | Yes |

## 9. Access Path Name

Access path name should describe the access route clearly.

### 9.1 Good Examples

OT Engineering Team to PLC Network Access Path

SecureOps Remote Access to SCADA Access Path

OT Administrator Access to Historian Access Path

Execution Partner Support Access to Turbine Control Zone

### 9.2 Poor Examples

Access 1

VPN

Engineer thing

Support

### 9.3 Naming Pattern

Recommended pattern:

<Source entity> to <Related object> Access Path

Examples:

OT Engineering Team to PLC Network Access Path
SecureOps Remote Access to SCADA Access Path

Where the access path is clearly remote, include Remote Access in the name.

## 10. Description

The Description field explains the access route in operationally meaningful language.

It should capture:

- who or what initiates the access;

- what object is accessed or supported;

- access purpose;

- access method or route;

- operational context.

### 10.1 Good Examples

OT engineering team accesses the Water Treatment PLC Network for engineering, maintenance and configuration activities.

SecureOps accesses the SCADA system remotely through an approved remote access service for operational support.

OT administrators access the Historian Reporting Zone through a controlled privileged administration path.

### 10.2 Poor Examples

VPN.

Access.

Support path.

### 10.3 Validation

Description should be required.

Recommended validation:

| Rule | Behaviour |
| --- | --- |
| Minimum length | 20 characters |
| Maximum length | 500 characters |
| Spaces only | Not allowed |

## 11. Related Object

Related object identifies the architecture object being accessed, supported or associated with the access path.

It is a combined type-and-object selector.

Display format:

<Type> · <Object name>

Examples:

SBS · Water Treatment PLC Network

Interface/Data Flow · Remote operators access SCADA system via secure VPN connection

Zone · Northfield OT Core Control Zone

Conduit · Execution Partners Support Network to Turbine Control Zone Remote Access Conduit

### 11.1 Related Object Type Options

Use controlled values:

Zone
Conduit
Interface/Data Flow
Dependency
SBS
SBS
Shared service
External entity
Other
Unknown

### 11.2 Related Object Rules

Related object is required.

The related object must be captured as:

- related object type;

- related object identifier, where selected from existing records;

- related object display name.

Where Other is selected, the user should provide a custom related object name.

## 12. Source Entity

Source entity identifies the user, team, account, service, system process, Execution Partner or external organisation initiating access.

It is a combined type-and-entity selector.

Display format:

<Type> · <Entity name>

Examples:

Internal user · OT Engineering Team

Execution Partner · SecureOps Ltd

Service account · Historian service account

Application account · Reporting integration account

### 12.1 Source Entity Type Options

Use controlled values:

Internal user
Operator
OT engineer
IT administrator
Execution Partner
External organisation
Service account
Application account
Shared account
Cloud / hosted service
Manual process
System process
Other
Unknown

### 12.2 Source Entity Rules

Source entity is required.

The source entity must not be free-text only.

The system should store:

- source entity type;

- source entity identifier, where selected from existing records;

- source entity display name.

Where Other is selected, the user should provide a custom source entity name.

## 13. Actor Type

Actor type describes the actor performing or initiating access.

Use controlled values:

User
Operator
Engineer
Administrator
Execution partner engineer
Service account
Application account
Shared account
Break-glass account
System process
Unknown

### 13.1 Actor Type Rule

Actor type must describe who or what performs access.

Do not use Actor type to record access method.

Correct:

Execution partner engineer

Incorrect:

VPN

## 14. Access Path Type

Access path type describes the category of access route.

Use controlled values:

Remote operations
Execution partner support
Engineering access
Privileged administration
Operator access
Service account access
Application access
Security monitoring access
Patch / update access
Backup / recovery access
Identity / directory access
Manual transfer
Emergency access
Physical access
Cloud / hosted service access
Other
Unknown

### 14.1 Access Path Type Rule

Access path type must describe the purpose or category of access.

Do not use it to record the technical method where Access method exists.

Example:

Access path type: Execution partner support
Access method: VPN

Example:

Access path type: Engineering access
Access method: Direct network access

## 15. Access Method

Access method describes the technical or operational method used to provide access.

Use controlled values:

VPN
Jump host / bastion
Remote desktop
SSH
Web portal
API
Cloud portal
Direct network access
Privileged access workstation
Physical console
Manual file transfer
Execution partner managed portal
Application-to-application connection
Not yet defined
Other
Unknown

### 15.1 Access Method Rule

Access method must describe the actual access route or mechanism.

It must not duplicate Actor type or Access path type.

Correct:

VPN
Jump host / bastion
Direct network access

Incorrect:

Engineer
Execution partner support

## 16. Remote Access

Remote access indicates whether the Access Path involves access from outside the local or expected OT operating environment.

Use the standard indicator model:

Present
Not present
Unknown

### 16.1 Remote Access Rule

Use Present where the access path involves:

- remote operator access;

- remote engineering access;

- Execution Partner remote support;

- VPN access;

- remote desktop access;

- cloud portal access;

- external support session.

Use Not present where access is local or internal only.

Use Unknown where remote access involvement has not been confirmed.

## 17. Execution Partner Access

Execution partner access indicates whether an Execution Partner is involved in the access path.

Use the standard indicator model:

Present
Not present
Unknown

### 17.1 Execution Partner Access Rule

Use Present where the source entity or access path involves:

- Execution Partner organisation;

- Execution Partner engineer;

- Execution Partner support portal;

- Execution Partner remote access service;

- Execution Partner managed account;

- Execution Partner support process.

Use Not present where no Execution Partner is involved.

Use Unknown where involvement is not yet confirmed.

Do not use execution partner, execution partner, execution partner or execution partner terminology in this field.

## 18. Privileged Access

Privileged access indicates whether the access path provides elevated or administrative capability.

Use the standard indicator model:

Present
Not present
Unknown

### 18.1 Privileged Access Rule

Use Present where access enables:

- administration;

- configuration change;

- engineering change;

- privileged monitoring;

- account management;

- firewall or network administration;

- system-level operation.

Use Not present where access is non-privileged.

Use Unknown where privilege level is not confirmed.

## 19. Authentication Method

Authentication method describes the authentication mechanism or expectation for the access path.

Use controlled values:

MFA
Named account
Shared account
Service account
Certificate-based
SSH key
Password only
Federated identity
Execution partner managed authentication
Unknown
Not applicable

### 19.1 Authentication Method Rule

If the access path involves remote access or privileged access, authentication method should not be Not applicable.

If authentication method is unknown for remote or privileged access, use:

Unknown

and create an assumption where appropriate.

## 20. Encryption Method

Encryption method describes the encryption mechanism or expectation for the access path.

Use controlled values:

TLS
IPsec
SSH
VPN tunnel
HTTPS
Encrypted application session
Not encrypted
Unknown
Not applicable

### 20.1 Encryption Method Rule

If Remote access is Present, encryption method should usually be known or explicitly marked as Unknown.

Do not use Not applicable for remote access unless the architecture genuinely makes encryption irrelevant.

## 21. Related Interface/Data Flow

Related interface/data flow links the Access Path to one or more Interface/Data Flow records.

Use:

Related interface/data flow

because this is contextual.

### 21.1 Modal Title

Select related Interface/Data Flow

### 21.2 Modal Subtitle

Select one or more Interface/Data Flow records associated with this Access Path.

### 21.3 Search Placeholder

Search by Interface key, description, Source entity, Target entity or Interface type

### 21.4 Primary Button

Select Interface/Data Flow

### 21.5 Modal Table Columns

Use:

Interface key
Description
Source entity
Target entity
Interface type
Direction
Remote access
Execution partner access
Boundary crossing

### 21.6 Relationship Rule

The selected Interface/Data Flow should represent the access relationship or communication path associated with the Access Path.

Example:

A SecureOps Remote Access to SCADA Access Path should relate to the Interface/Data Flow that describes remote operators accessing SCADA via secure VPN.

Do not link it to an unrelated PLC process data flow.

## 22. Related Dependency

Related dependency is optional for MVP but useful for traceability.

It links an Access Path to one or more Dependency records.

Use:

Related dependency

because this is contextual.

### 22.1 Related Dependency Rule

Where an Access Path depends on an access service, remote access service, identity service or Execution Partner service, link the relevant Dependency record.

Example:

SecureOps Remote Access to SCADA Access Path -> Related dependency -> Execution Partners VPN Dependency

This field may be deferred if MVP scope needs to remain lean.

## 23. Add Access Path Action

When the selected version is editable, show:

Add Access Path

The action creates a new editable row or opens the add interaction, depending on implementation pattern.

When the selected version is read-only, hide or disable this action.

Read-only states:

- Submitted for Review

- Released

- Superseded

- Archived

## 24. Table Behaviour

### 24.1 Search

Use:

Search by keywords...

Search should cover:

- Access path key

- Access path name

- Description

- Related object

- Source entity

- Actor type

- Access path type

- Access method

- Related interface/data flow

### 24.2 Editing

For editable versions, the register supports table editing.

For read-only versions, the register is view-only.

### 24.3 Horizontal Scrolling

The table should support horizontal scrolling.

Do not split the MVP register into multiple nested pages.

### 24.4 Row Drawer

Do not implement row drawers in MVP.

Use the wide editable table and controlled selector modals.

## 25. Validation Rules

### 25.1 Required Fields

Recommended required fields:

Access path key
Access path name
Description
Related object
Source entity
Actor type
Access path type
Access method
Remote access
Execution partner access
Privileged access
Authentication method
Encryption method

Related interface/data flow should be strongly encouraged where relevant.

Related dependency may be optional in MVP.

### 25.2 Required Field Error

Use:

This field is required.

### 25.3 Incompatible Values

The system should warn or block incompatible values.

Examples:

| Condition | Behaviour |
| --- | --- |
| Source entity type = Execution Partner and Execution partner access = Not present | Warn or block. |
| Actor type = Execution partner engineer and Execution partner access = Not present | Block. |
| Access method = VPN and Remote access = Not present | Warn or block. |
| Remote access = Present and Encryption method = Not applicable | Warn. |
| Privileged access = Present and Authentication method = Not applicable | Warn. |
| Related interface/data flow is unrelated to access context | Warn. |

## 26. Lifecycle Behaviour

### 26.1 Architecture

Access Paths are created and edited during Architecture.

### 26.2 SLT Assessment

During SLT Assessment, the Access Paths register remains visible for context.

Editing may remain allowed while the version is editable, but changes during SLT Assessment may affect proposed SLT.

If the platform supports stricter controls, changes to access path records during SLT Assessment should mark affected Zone or Conduit SLT records as needing review.

### 26.3 Review & Release

During Review & Release, the register should be view-only for submission readiness.

If changes are required, the user should return to the relevant earlier stage while the version is still editable.

### 26.4 Submitted or Released Versions

When the Release state is Submitted for Review, Released, Superseded or Archived, the register is read-only.

## 27. Data Quality Rules

### 27.1 Placeholder Data

Example rows in design screens may be placeholder content for developer implementation.

The product must still enforce valid field logic and controlled values.

### 27.2 Access Path Type Quality

Access path type must describe the purpose or category of the access route.

Correct:

Engineering access
Execution partner support
Privileged administration
Remote operations

Incorrect:

VPN
MFA
TLS

### 27.3 Access Method Quality

Access method must describe the mechanism used for access.

Correct:

VPN
Jump host / bastion
Direct network access
Privileged access workstation

Incorrect:

Engineer
Administrator
Execution partner support

### 27.4 Execution Partner Consistency

If the source entity is an Execution Partner or the actor type is Execution partner engineer, then:

Execution partner access = Present

If the access method is Execution partner managed portal, then:

Execution partner access = Present

### 27.5 Remote Access Consistency

If Access method is one of the following:

VPN
Remote desktop
Web portal
Cloud portal
Execution partner managed portal

then Remote access should normally be:

Present

unless the user explicitly explains otherwise.

### 27.6 Privileged Access Consistency

If Access path type is one of the following:

Privileged administration
Engineering access
Emergency access
Patch / update access
Identity / directory access

then Privileged access should be reviewed carefully.

The system should warn if Privileged access is set to Not present.

### 27.7 Related Record Consistency

Access Path records should relate to Interface/Data Flow records representing the same access, service or communication path.

Do not link unrelated records for convenience.

Correct:

SecureOps Remote Access to SCADA Access Path -> Remote operators access SCADA system via secure VPN connection

Incorrect:

SecureOps Remote Access to SCADA Access Path -> PLC network sends process data to SCADA for monitoring and alarms

## 28. Read-Only Behaviour

When the selected version is read-only:

- disable add action;

- disable inline editing;

- disable row deletion;

- disable selector changes;

- allow search;

- allow scrolling;

- allow view-only related record navigation where supported.

Read-only states:

- Submitted for Review

- Released

- Superseded

- Archived

## 29. Acceptance Criteria

The Access Paths capability is acceptable when:

- the tab displays the agreed MVP columns;

- records are managed as a global ZCD register;

- Related object and Source entity use type-and-object selectors;

- Actor type, Access path type and Access method use controlled values;

- Remote access uses Present, Not present and Unknown;

- Execution partner access uses Present, Not present and Unknown;

- Privileged access uses Present, Not present and Unknown;

- Authentication method and Encryption method are captured;

- Related interface/data flow uses a contextual selector;

- Related dependency is available where implemented;

- table editing is disabled for read-only versions;

- no risk scoring, control mapping, SLC or SLAC fields are introduced;

- records support traceability to Interfaces & Data Flows, Dependencies and SLT context.

## 30. Final Locked Rule

Access Paths are global ZCD architecture records.

An Access Path records how a source entity accesses or supports a related object, including actor type, access path type, access method, remote access, Execution Partner access, privileged access, authentication and encryption context.

Related object and Source entity use type-and-object selectors.

Related interface/data flow and Related dependency are contextual relationships.

Access Path records do not perform risk scoring, control mapping, SLC assessment or SLAC verification in ZCD MVP.

---

# 10. SLT Summary

## 1. Document Purpose

This document defines the SLT Summary capability within the ZCD workspace.

It covers:

- purpose of the SLT Summary tab

- what SLT Summary is and is not

- Zone and Conduit SLT coverage

- table columns

- field definitions

- controlled values

- rationale handling

- assumptions handling

- action behaviour

- lifecycle behaviour

- read-only behaviour

- data quality rules

- acceptance criteria

This document should be read after:

- 01_zcd_locked_principles.md

- 02_create_zcd_and_overview.md

- 03_lifecycle_navigation_and_stage_rules.md

- 04_workspace_tabs_and_registers.md

- 05_zones.md

- 06_conduits.md

- 07_interfaces_and_data_flows.md

- 08_dependencies.md

- 09_access_paths.md

## 2. Purpose

The SLT Summary tab provides a consolidated management view of proposed SLT status for Zones and Conduits in the selected ZCD Baseline version.

It helps users understand:

- which Zones have proposed SLT records;

- which Conduits have proposed SLT records;

- which records have missing SLT values;

- which records have missing or weak rationale;

- which records have assumptions recorded;

- which records still require assessment;

- where to open the relevant detailed SLT proposal.

SLT Summary is a worklist and management summary.

It is not the detailed SLT assessment workspace.

Detailed proposed SLT assessment remains inside:

- Zone setup: Proposed SLT step;

- Conduit setup: Proposed SLT step.

## 3. SLT Summary Scope

### 3.1 In Scope

SLT Summary includes:

- Zone proposed SLT status;

- Conduit proposed SLT status;

- SLT confidence;

- rationale visibility;

- assumptions count or status;

- action to open the relevant proposal;

- status indicators for incomplete assessment.

### 3.2 Out of Scope

SLT Summary must not perform:

- risk scoring;

- likelihood assessment;

- impact assessment;

- risk treatment;

- control mapping;

- SLC assessment;

- SLAC verification;

- PEC;

- evidence review;

- governance approval;

- detailed workflow review.

SLT Summary must not become a risk module.

## 4. SLT Summary Register Type

SLT Summary is a derived management view.

It is not a standalone source-of-truth register.

The source-of-truth records are:

- Zone Proposed SLT records;

- Conduit Proposed SLT records;

- Zone assumptions;

- Conduit assumptions.

SLT Summary aggregates and displays those records.

Users should not create separate SLT Summary records manually.

## 5. Table Columns

The current design shows:

Entity
Proposed SLT
SLT confidence
Rationale
Assumptions
Action

Use this column set for MVP unless the UI design is formally changed.

### 5.1 Recommended Column Set

For MVP, use:

Entity
Proposed SLT
SLT confidence
Rationale
Assumptions
Action

For later improvement, consider replacing Rationale with:

Rationale status

or:

Rationale preview

This avoids overloading the table with long text.

## 6. Column Definitions

| Column | Purpose |
| --- | --- |
| Entity | Zone or Conduit being assessed. |
| Proposed SLT | Proposed target security level for the entity. |
| SLT confidence | Confidence in the proposed SLT. |
| Rationale | Short rationale or rationale status for the proposed SLT. |
| Assumptions | Count or status of assumptions associated with the proposal. |
| Action | Opens the detailed Zone or Conduit Proposed SLT step. |

## 7. Entity Column

The Entity column identifies the Zone or Conduit.

Display both:

- entity key;

- entity name.

Recommended display:

<entity key>
<entity name>

Examples:

ZONE-01
Northfield OT Core Control Zone

COND-03
OT Core Zone to Historian Reporting Conduit

### 7.1 Entity Types

SLT Summary includes:

Zone
Conduit

Do not include Interfaces & Data Flows, Dependencies or Access Paths as direct SLT Summary entities in MVP.

Those objects may influence SLT context, but proposed SLT is captured at Zone and Conduit level.

## 8. Proposed SLT

Proposed SLT displays the proposed target security level for the Zone or Conduit.

### 8.1 Proposed SLT Options

Use:

SL 0
SL 1
SL 2
SL 3
SL 4
Not proposed

### 8.2 Display Rules

If proposed SLT has been selected, show the selected value.

Example:

SL 2

If proposed SLT has not been selected, show:

Not proposed

Do not leave the field blank.

### 8.3 Meaning

| Value | Meaning |
| --- | --- |
| SL 0 | No specific security level proposed. |
| SL 1 | Basic protection against casual or coincidental violation. |
| SL 2 | Protection against intentional violation using simple means. |
| SL 3 | Protection against intentional violation using sophisticated means. |
| SL 4 | Protection against intentional violation using sophisticated means and extended resources. |
| Not proposed | SLT assessment has not yet produced a proposed value. |

The platform should avoid over-explaining IEC 62443 inside this table. Detailed explanation belongs in help text or reference content.

## 9. SLT Confidence

SLT confidence shows how confident the assessor is in the proposed SLT.

### 9.1 Confidence Options

Use:

High
Medium
Low
Unknown

### 9.2 Display Rules

If confidence is set, show the selected value.

If confidence is not set, show:

Not assessed

or:

—

Use one pattern consistently.

### 9.3 Confidence Meaning

| Value | Meaning |
| --- | --- |
| High | The proposed SLT is well-supported by available architecture information. |
| Medium | The proposed SLT is reasonable but some information remains incomplete. |
| Low | The proposed SLT is tentative and relies on material assumptions. |
| Unknown | Confidence cannot yet be determined. |

### 9.4 Colour Treatment

If colour is used:

| Confidence | Recommended visual treatment |
| --- | --- |
| High | Positive / green |
| Medium | Warning / amber |
| Low | Risk / orange or red |
| Unknown | Neutral / grey |

Colour must not be the only means of communicating status.

## 10. Rationale

Rationale explains why the proposed SLT has been selected.

### 10.1 Rationale Display

The current design shows a Rationale column.

For MVP, this may display a short text preview.

Recommended behaviour:

- show a truncated preview;

- allow full rationale to be viewed in the detailed proposal;

- avoid forcing long rationale text into the table.

### 10.2 Rationale Preview

If using rationale preview, truncate long rationale text.

Example:

SL 2 is proposed because the Zone supports core OT control and monitoring...

### 10.3 Rationale Status Alternative

If the table becomes too wide or unreadable, use a status instead:

Complete
Missing
Needs review
Stale

Recommended values:

Complete
Missing
Needs review
Stale

### 10.4 Rationale Rules

Rationale must be object-specific.

Zone rationale must refer to the Zone.

Conduit rationale must refer to the Conduit.

Correct Zone rationale:

SL 2 is proposed because the Zone supports core OT control and monitoring functions, has moderate exposure, and includes remote access indicators requiring controlled authentication, segmentation and monitoring.

Correct Conduit rationale:

SL 2 is proposed because the Conduit transfers OT monitoring data across a defined boundary using controlled services, firewall-enforced segmentation and defined authentication expectations.

Incorrect Conduit rationale:

SL 2 is proposed because the Zone supports core OT control and monitoring functions.

### 10.5 Rationale Validation

Rationale should be required when Proposed SLT is not Not proposed.

Recommended validation:

| Rule | Behaviour |
| --- | --- |
| Required | Required when Proposed SLT is selected. |
| Minimum length | 20 characters. |
| Maximum length | 300 characters for MVP rationale field. |
| Spaces only | Not allowed. |
| Object wording | Zone rationale should refer to Zone; Conduit rationale should refer to Conduit. |

## 11. Assumptions

Assumptions displays the count or status of assumptions linked to the Zone or Conduit SLT proposal.

### 11.1 Display Options

Use one of the following patterns consistently.

#### Count Pattern

4
0

#### Status Pattern

Not created
Needs review
Confirmed none

The current design uses a mixture of numeric counts and Not created.

This is acceptable for MVP if documented clearly.

### 11.2 Recommended Rules

| Display | Meaning |
| --- | --- |
| Number greater than 0 | Assumptions exist and count is shown. |
| 0 | Assumptions step is complete and user confirmed none are required. |
| Not created | Assumptions step has not been completed. |
| Needs review | Assumptions exist but require review or have become stale. |

### 11.3 No Blank Assumptions

Do not leave assumptions blank.

Every SLT Summary row should show one of:

<count>
0
Not created
Needs review
Confirmed none

### 11.4 Assumptions Rule

If SLT confidence is Low or Unknown, assumptions should normally exist.

If no assumptions exist while confidence is Low or Unknown, the system should warn the user.

Suggested warning:

Low or unknown confidence usually requires assumptions. Confirm whether assumptions are required before completing assessment.

## 12. Action Column

The Action column opens the detailed proposal.

The current design uses:

Open

This is acceptable for MVP if table space is constrained.

Where space allows, use:

Open Proposal

or context-specific labels:

Open Zone Proposal
Open Conduit Proposal

### 12.1 Action Behaviour

For Zone rows, the action opens:

Zone setup -> Proposed SLT

For Conduit rows, the action opens:

Conduit setup -> Proposed SLT

If the selected version is read-only, the action opens the proposal in view-only mode.

## 13. SLT Summary Row States

### 13.1 Complete Row

A row is complete when:

- Proposed SLT is selected;

- SLT confidence is selected;

- rationale is complete;

- assumptions are recorded or explicitly confirmed as not required.

### 13.2 Incomplete Row

A row is incomplete when any required SLT assessment element is missing.

Examples:

- Proposed SLT = Not proposed;

- SLT confidence is blank or Not assessed;

- rationale is missing;

- assumptions = Not created;

- confidence is Low but assumptions are missing.

### 13.3 Stale Row

A row may become stale if architecture changes after SLT Assessment.

Examples:

- Zone boundary updated after proposed SLT was completed;

- Conduit Source or Target Zone changed;

- related remote access path changed;

- related Execution Partner access changed;

- dependency with SLT impact added or changed.

If stale-state handling is implemented, show:

Needs review

## 14. Lifecycle Behaviour

### 14.1 Architecture Stage

During Architecture, SLT Summary may be visible but should not be the primary work area.

Expected behaviour:

- show emerging status;

- allow users to see that SLT is not yet proposed;

- avoid forcing SLT completion before Architecture is complete.

Most rows may show:

Not proposed
Not assessed
Not created

### 14.2 SLT Assessment Stage

During SLT Assessment, SLT Summary becomes a primary worklist.

It should help the user complete proposed SLT records across Zones and Conduits.

Expected behaviour:

- highlight incomplete rows;

- allow quick navigation to detailed proposal steps;

- show confidence and assumptions status;

- support filtering or sorting where available.

### 14.3 Review & Release Stage

During Review & Release, SLT Summary becomes a final view of proposed SLT coverage.

It should show final values and allow users to inspect records.

Editing should only be allowed if the selected version is editable and lifecycle rules permit returning to SLT Assessment.

### 14.4 Submitted or Released Versions

When Release state is Submitted for Review, Released, Superseded or Archived, SLT Summary is read-only.

## 15. Filtering and Sorting

### 15.1 Search

Use:

Search by keywords...

Search should cover:

- entity key;

- entity name;

- proposed SLT;

- SLT confidence;

- rationale preview;

- assumptions status.

### 15.2 Recommended Filters

MVP may include filters where feasible:

Entity type
Proposed SLT
SLT confidence
Assumptions status
Rationale status

### 15.3 Sorting

Recommended sortable columns:

- Entity;

- Proposed SLT;

- SLT confidence;

- Assumptions.

## 16. Data Quality Rules

### 16.1 Zone and Conduit Rationale Must Not Be Mixed

Do not reuse Zone rationale text for Conduit rows.

A Conduit row must not say:

because the Zone supports...

A Conduit row should say:

because the Conduit transfers...

or:

because the Conduit supports...

### 16.2 Confidence Must Match Rationale

If SLT confidence is High, the rationale must not say confidence is low or unconfirmed.

Incorrect:

SLT confidence: High
Rationale: Confidence is low pending confirmation of authentication, logging and session control.

Correct options:

SLT confidence: Low
Rationale: Confidence is low pending confirmation of authentication, logging and session control.

or:

SLT confidence: High
Rationale: Confidence is high because authentication, logging and session control have been confirmed.

### 16.3 Not Proposed Must Be Treated as Incomplete

A row with Not proposed is incomplete unless the entity is explicitly out of SLT scope.

If out-of-scope handling is required later, introduce a separate value such as:

Out of scope

Do not overload Not proposed.

### 16.4 Assumptions Must Be Intentional

0 assumptions is valid only when the user has completed the assumptions step and confirmed no assumptions are required.

Blank assumptions are not valid.

## 17. Read-Only Behaviour

When the selected version is read-only:

- disable inline editing;

- disable direct changes to Proposed SLT;

- disable direct changes to SLT confidence;

- disable direct changes to rationale;

- disable assumption edits;

- keep row actions available in view-only mode;

- allow search and filtering.

Read-only states:

- Submitted for Review;

- Released;

- Superseded;

- Archived.

## 18. Anti-Patterns

Do not use SLT Summary as the main data-entry screen for all SLT detail.

Do not duplicate the full Zone or Conduit Proposed SLT workflow inside the summary table.

Do not include risk scoring.

Do not include control mapping.

Do not include SLC or SLAC fields.

Do not mix Zone and Conduit rationale wording.

Do not allow incomplete rows to pass Review & Release gating.

Do not leave assumptions blank.

## 19. Acceptance Criteria

The SLT Summary capability is acceptable when:

- the tab displays Zone and Conduit SLT rows;

- Entity displays key and name;

- Proposed SLT displays selected value or Not proposed;

- SLT confidence displays selected value or Not assessed;

- Rationale displays preview or status;

- Assumptions displays count or status;

- Action opens the relevant Zone or Conduit Proposed SLT step;

- incomplete rows are identifiable;

- Not proposed rows are treated as incomplete unless explicitly out of scope;

- Zone rationale refers to the Zone;

- Conduit rationale refers to the Conduit;

- confidence and rationale do not contradict;

- assumptions are captured or explicitly confirmed as not required;

- SLT Summary is read-only for submitted, released, superseded and archived versions;

- no risk scoring, control mapping, SLC or SLAC fields are introduced.

## 20. Final Locked Rule

SLT Summary is a consolidated management view of proposed SLT status for Zones and Conduits.

It is a worklist and summary, not the detailed SLT assessment workspace.

Zone and Conduit Proposed SLT steps remain the source of truth.

Every row must show Proposed SLT, SLT confidence, rationale status or preview, assumptions status and an action to open the detailed proposal.

Zone rationale must refer to the Zone.

Conduit rationale must refer to the Conduit.

SLT Summary does not perform risk scoring, control mapping, SLC assessment or SLAC verification in ZCD MVP.

---

# 11. Review & Release

## 1. Document Purpose

This document defines the Review & Release capability within the ZCD workspace.

It covers:

- purpose of Review & Release
- review completion model
- release package model
- baseline highlights
- submission notes
- Submit ZCD Baseline action
- governance review lock
- release state changes
- version read-only behaviour
- sent-back behaviour
- released version behaviour
- acceptance criteria

This document should be read after:

- `01_zcd_locked_principles.md`
- `02_create_zcd_and_overview.md`
- `03_lifecycle_navigation_and_stage_rules.md`
- `04_workspace_tabs_and_registers.md`
- `05_zones.md`
- `06_conduits.md`
- `07_interfaces_and_data_flows.md`
- `08_dependencies.md`
- `09_access_paths.md`
- `10_slt_summary.md`

---

## 2. Purpose

Review & Release is the final ZCD lifecycle stage.

It confirms that the selected ZCD Baseline version is ready to be submitted for governance review.

Review & Release provides a controlled checkpoint before the baseline becomes a formal project artefact.

It supports:

- Zone review completion visibility
- Conduit review completion visibility
- release package inventory
- baseline highlights
- submission notes
- submission for governance review
- version locking
- released version display

Review & Release is not a technical setup workspace.

It is not where users complete unfinished Zone, Conduit, Interface/Data Flow, Dependency, Access Path or SLT work.

---

## 3. Review & Release Scope

### 3.1 In Scope

Review & Release includes:

- Review Summary
- Release Package
- Highlights
- Submission notes
- Submit ZCD Baseline action
- submission confirmation modal
- Release state update
- read-only lock after submission
- released version display
- Create New Version behaviour after release

### 3.2 Out of Scope

Review & Release must not include:

- detailed Zone setup editing
- detailed Conduit setup editing
- Interface/Data Flow editing
- Dependency editing
- Access Path editing
- SLT assessment editing
- risk scoring
- control mapping
- SLC assessment
- SLAC verification
- evidence review
- detailed governance decision workflow per row

Review & Release is a controlled submission checkpoint, not a remediation workspace.

---

## 4. Review & Release Entry Rule

Users can enter Review & Release only when required Architecture and SLT Assessment work is complete.

The system must prevent entry into Review & Release where required upstream lifecycle work remains incomplete.

Minimum expected conditions:

- required Zones are ready or reviewed
- required Conduits are ready or reviewed
- required Interfaces & Data Flows are captured
- required Dependencies are captured
- required Access Paths are captured
- required Zone proposed SLT records are complete
- required Conduit proposed SLT records are complete
- assumptions are recorded or explicitly confirmed as not required
- no blocking lifecycle validation errors remain

This gating prevents Review & Release becoming a holding area for unfinished work.

---

## 5. Review & Release Tab Structure

The Review & release tab contains:

```text
Review Summary
Release Package
Highlights
Submission notes
Submit ZCD Baseline
```

The exact layout may vary by screen size, but these sections must remain logically separate.

---

## 6. Review Summary

### 6.1 Purpose

Review Summary shows whether required object-level reviews are complete.

It provides summary-level review status only.

It does not duplicate the full Zone or Conduit Review Summary screens.

### 6.2 Review Areas

Use:

```text
Zone reviews
Conduit reviews
```

### 6.3 Table Columns

Use:

```text
Review area
Reviewed
Action
```

### 6.4 Example Complete State

| Review area | Reviewed | Action |
| --- | --- | --- |
| Zone reviews | 5/5 | View |
| Conduit reviews | 4/4 | View |

### 6.5 Example Incomplete State

| Review area | Reviewed | Action |
| --- | --- | --- |
| Zone reviews | 5/5 | View |
| Conduit reviews | 2/4 | Complete |

### 6.6 Action Rules

Use `View` where the review area is complete.

Use `Complete` where the review area is incomplete.

Do not show `View` for incomplete review areas. That weakens the gating model and creates ambiguity.

### 6.7 Review Summary Completion Rule

The ZCD Baseline cannot be submitted unless all required review areas are complete.

Minimum submission condition:

```text
Zone reviews = complete
Conduit reviews = complete
```

---

## 7. Release Package

### 7.1 Purpose

Release Package summarises the content included in the selected ZCD Baseline version being submitted.

It provides a count-based inventory of baseline content.

It is not an editable table.

### 7.2 Release Package Items

Use:

```text
Zones
Conduits
Interfaces & data flows
Dependencies
Access paths
```

Recommended later additions: SLT records, Assumptions

### 7.3 Example

| Release package item | Count |
| --- | --- |
| Zones | 5 |
| Conduits | 4 |
| Interfaces & data flows | 8 |
| Dependencies | 5 |
| Access paths | 5 |

### 7.4 Count Rules

Counts must be derived from the selected ZCD Baseline version.

Do not count records from another version.

Do not count deleted or excluded records unless the product has an explicit retained-record display model.

### 7.5 Empty Counts

If a required package item has a count of zero, the system should treat this as a warning or blocker depending on baseline configuration.

For normal OT ZCD baselines, zero Interfaces & Data Flows should be challenged.

---

## 8. Highlights

### 8.1 Purpose

Highlights summarise key baseline characteristics that matter for governance review and downstream Solution Risk Assessment.

Highlights do not replace the detailed registers.

They provide rapid situational awareness.

### 8.2 Highlight Items

Use:

```text
Zones with SL 3 or above
Conduits with SL 3 or above
Remote access paths
Execution partner access paths
External dependencies
Assumptions recorded
```

### 8.3 Example

| Highlight | Count |
| --- | --- |
| Zones with SL 3 or above | 1 |
| Conduits with SL 3 or above | 1 |
| Remote access paths | 3 |
| Execution partner access paths | 2 |
| External dependencies | 2 |
| Assumptions recorded | 18 |

### 8.4 Highlight Rules

Highlights must be calculated from the selected ZCD Baseline version.

Do not manually enter highlight counts.

### 8.5 SL 3 or Above Rule

Use: `SL 3 or above` (not `SL-3 or above`)

Keep the format consistent across the platform.

### 8.6 Remote Access Paths

Remote access paths count records in Access Paths where `Remote access = Present`.

### 8.7 Execution Partner Access Paths

Execution partner access paths count records in Access Paths where `Execution partner access = Present`.

### 8.8 External Dependencies

External dependencies count records in Dependencies where `External dependency = Present`.

### 8.9 Assumptions Recorded

Assumptions recorded counts assumptions linked to Zones, Conduits, SLT proposals and architecture decisions where implemented.

---

## 9. Submit ZCD Baseline

### 9.1 Purpose

The Submit ZCD Baseline action submits the selected baseline version for governance review.

Submission locks the version.

The version cannot be edited while governance review is in progress.

### 9.2 Button Label

Use:

```text
Submit ZCD Baseline
```

Do not use: `Release ZCD Baseline` before governance approval.

Submission and release are not the same user action.

The user submits. Governance approves and releases.

### 9.3 Button Availability

The Submit ZCD Baseline button is enabled only when submission criteria are met:

- Zone reviews complete
- Conduit reviews complete
- Release Package populated
- required Architecture lifecycle completion achieved
- required SLT Assessment lifecycle completion achieved
- selected version is editable
- selected Release state allows submission

### 9.4 Disabled State

If submission criteria are not met, disable the button and provide clear reason text.

Example:

```text
Complete all required reviews before submitting the ZCD Baseline.
```

---

## 10. Submit Confirmation Modal

### 10.1 Modal Title

```text
Submit ZCD baseline?
```

### 10.2 Modal Body

```text
Submitting this ZCD Baseline will lock the selected version and send it for governance review. It cannot be edited while governance review is in progress.
```

Optional extended version:

```text
Submitting this ZCD Baseline will lock the selected version and send it for governance review. It cannot be edited while governance review is in progress. If changes are required, the baseline must be sent back for resubmission before edits can be made.
```

### 10.3 Submission Notes Label

```text
Submission notes (optional)
```

### 10.4 Submission Notes Helper Text

```text
Record any context or assumptions for the governance review.
```

### 10.5 Submission Notes Placeholder

```text
e.g. ZCD Baseline v1 is submitted for governance review as controlled input to Solution Risk Assessment. The baseline includes reviewed Zones, Conduits, Interfaces & Data Flows, Dependencies, Access Paths, SLT records and assumptions.
```

### 10.6 Character Limit

Use: `0/300`

### 10.7 Modal Buttons

Use: Cancel / Submit Baseline

### 10.8 Modal Behaviour

Selecting `Cancel` closes the modal without changing Release state.

Selecting `Submit Baseline` submits the selected version for governance review and locks the version.

---

## 11. Submission Behaviour

### 11.1 On Successful Submission

When the user submits the ZCD Baseline:

- Release state changes to Submitted for Review
- selected version becomes read-only
- submission notes are stored
- submitted by is stored
- submitted date is stored
- governance review is initiated
- all create, edit and delete actions are disabled

### 11.2 Release State After Submission

Use: `Submitted for Review`

### 11.3 Editing After Submission

Editing is not allowed while the version is Submitted for Review. This includes all record types.

### 11.4 View Access After Submission

Users may still view all workspace tabs and records.

---

## 12. Governance Review Outcomes

Governance review may produce one of two outcomes: Sent Back or Released.

### 12.1 Sent Back

Governance sends the version back where corrections are required.

Release state becomes: `Sent Back`

The version becomes editable again. The user may correct records and resubmit.

### 12.2 Released

Governance approves and releases the selected version.

Release state becomes: `Released`

The version remains read-only permanently. Post-release changes require a new version.

---

## 13. Sent Back Behaviour

### 13.1 Purpose

Sent Back allows controlled correction after governance review.

### 13.2 Behaviour

When governance sends the baseline back:

- Release state changes to Sent Back
- version becomes editable
- sent back by is stored
- sent back date is stored
- governance comments or return reason should be stored where available
- user may edit and resubmit

### 13.3 Resubmission

After corrections, the user submits again using: `Submit ZCD Baseline`

The same submission locking rules apply.

### 13.4 Sent Back Data Rule

The platform should preserve the prior submission history.

Do not overwrite the original submission event without audit history.

---

## 14. Released Behaviour

### 14.1 Purpose

Released indicates governance approval and release of the selected ZCD Baseline version.

### 14.2 Behaviour

When governance releases the baseline:

- Release state changes to Released
- version becomes permanently read-only
- approved and released by is stored
- approved and released date is stored
- release notes are stored where available
- version becomes available as controlled input to downstream activities

### 14.3 Approved and Released Metadata

Use:

```text
Approved and released by
Approved and released date
```

Do not split these into separate fields unless approval and release become separate workflow actions.

### 14.4 Editing Released Versions

Released versions must not be edited.

If changes are required, the user must create a new version.

---

## 15. Create New Version

### 15.1 Purpose

Create New Version allows controlled updates after a ZCD Baseline version has been released.

### 15.2 Availability

The current design principle is:

```text
If any version has not been released, the Create New Version button is not displayed.
```

This prevents parallel uncontrolled draft versions.

### 15.3 Modal Title

```text
Create new ZCD version?
```

### 15.4 Modal Body

```text
Creating a new version will copy the latest released ZCD Baseline into a new editable draft. The released version will remain locked and unchanged. Use the new version to make updates to Zones, Conduits, Interfaces & Data Flows, Dependencies, Access Paths, SLT records and assumptions.
```

### 15.5 Version Note Label

```text
Version note (optional)
```

### 15.6 Version Note Placeholder

```text
e.g. Create Version 2 to update the ZCD Baseline following changes to remote access, conduit boundaries and SLT assumptions.
```

### 15.7 Modal Buttons

Use: Cancel / Create New Version

### 15.8 New Version Behaviour

When a new version is created:

- latest released version remains locked
- new version becomes editable
- new version starts as Not released
- baseline content is copied into the new version
- copied records should retain traceability to prior version records where implemented
- lifecycle progress is recalculated or reset according to change rules

---

## 16. Superseded Versions

### 16.1 Purpose

When a newer version is released, the previous released version may become Superseded.

### 16.2 Behaviour

Superseded versions are read-only. They remain available for historical traceability.

### 16.3 Display

Where version history is shown, display:

```text
Version 2 Released
Version 1 Superseded
```

---

## 17. Read-Only Behaviour

The following Release states are read-only:

- Submitted for Review
- Released
- Superseded
- Archived

Read-only behaviour includes:

- disable Overview metadata editing
- hide or disable all create/add actions
- disable inline table editing
- disable delete actions
- disable setup completion changes
- disable SLT proposal changes
- disable assumptions editing
- allow view and search

Read-only behaviour must be consistent across all ZCD tabs.

---

## 18. Review & Release Validation

### 18.1 Required Validation

Before submission, validate:

- Zone reviews complete
- Conduit reviews complete
- required Release Package counts present
- required SLT records complete
- assumptions completed or explicitly confirmed as not required
- selected version is editable
- selected version is not already Submitted for Review
- selected version is not Released
- selected version is not Superseded
- selected version is not Archived

### 18.2 Validation Error Message

Use:

```text
The ZCD Baseline cannot be submitted yet.
```

Supporting text:

```text
Complete the required reviews and submission readiness checks before submitting this version for governance review.
```

### 18.3 No Duplicate Submission

If a version is already Submitted for Review, block duplicate submission.

Message:

```text
This ZCD Baseline version has already been submitted for governance review.
```

---

## 19. Audit Requirements

The system should capture audit events for:

- baseline submission
- sent back by governance
- resubmission
- approval and release
- new version creation
- superseded version state change
- archive action, where implemented

### 19.1 Submission Audit Fields

```text
submitted_by
submitted_at
submission_notes
```

### 19.2 Sent Back Audit Fields

```text
sent_back_by
sent_back_at
sent_back_reason
```

### 19.3 Release Audit Fields

```text
approved_and_released_by
approved_and_released_at
release_notes
```

### 19.4 Version Creation Audit Fields

```text
created_by
created_at
version_note
based_on_version
```

---

## 20. Data Quality Rules

### 20.1 Review Counts Must Be Trustworthy

Review counts must reflect all in-scope records in the selected baseline version.

### 20.2 Release Package Counts Must Be Version-Specific

Do not mix counts from different ZCD versions.

### 20.3 Highlights Must Be Derived

Highlights must be calculated from register values. Do not manually enter highlight counts.

### 20.4 Submission Notes Must Not Replace Assumptions

Submission notes are for governance context only.

### 20.5 Release Must Not Mutate Content

Approving and releasing a version must not change the baseline content. Release changes state and audit metadata only.

---

## 21. Anti-Patterns

- Do not call the pre-governance user action `Release`.
- Do not allow submission when Zone or Conduit reviews are incomplete.
- Do not allow editing while Submitted for Review.
- Do not allow editing after release.
- Do not create multiple open draft versions unless formally approved by product design.
- Do not duplicate the full technical registers inside Review & Release.
- Do not use submission notes to hide incomplete setup work.
- Do not make release package counts manually editable.

---

## 22. Acceptance Criteria

Review & Release is acceptable when:

- the Review & release tab contains Review Summary, Release Package, Highlights and Submit ZCD Baseline
- Zone reviews and Conduit reviews show reviewed counts
- incomplete review areas show `Complete`, not `View`
- Submit ZCD Baseline is disabled until submission criteria are met
- Submit ZCD Baseline opens a confirmation modal
- the confirmation modal includes submission notes
- submission changes Release state to Submitted for Review
- submitted versions are read-only
- governance can send back the version for correction
- governance can approve and release the version
- released versions are permanently read-only
- Create New Version is available only where version rules allow
- release package counts are derived from the selected version
- highlights are derived from register data
- no risk scoring, control mapping, SLC or SLAC fields are introduced

---

## 23. Final Locked Rule

Review & Release is the controlled submission stage for the selected ZCD Baseline version.

Users submit the ZCD Baseline for governance review.

Governance approves and releases it.

Submission locks the selected version.

Governance may send the version back for correction or approve and release it.

Released versions are read-only.

Post-release changes require a new version.

Review & Release does not replace incomplete architecture, SLT or assumptions work.


---

# 12. Selector Modals and Relationship Patterns

## 1. Document Purpose

This document defines the selector modal and relationship pattern standards for the ZCD workspace.

It covers:

- shared selector modal behaviour

- Source Zone selector

- Target Zone selector

- linked Conduit selector

- related Interface/Data Flow selector

- related Access Path selector

- related Dependency selector

- type-and-object selectors

- Linked versus Related terminology

- validation behaviour

- read-only behaviour

- acceptance criteria

This document should be read after:

- 01_zcd_locked_principles.md

- 02_create_zcd_and_overview.md

- 03_lifecycle_navigation_and_stage_rules.md

- 04_workspace_tabs_and_registers.md

- 05_zones.md

- 06_conduits.md

- 07_interfaces_and_data_flows.md

- 08_dependencies.md

- 09_access_paths.md

- 10_slt_summary.md

- 11_review_and_release.md

## 2. Purpose

ZCD uses selector modals to create controlled relationships between records.

Selector modals are required because ZCD records must remain traceable, structured and version-specific.

Users should not create critical relationships using uncontrolled free text.

Selector modals support:

- consistent relationship capture

- reduced data quality defects

- controlled record linking

- version-specific traceability

- search and filtering

- validation before selection

- clear Linked versus Related semantics

Selector modals are not separate workflows. They support the parent record being edited.

## 3. Core Relationship Principles

ZCD uses two relationship terms intentionally:

Linked
Related

### 3.1 Linked

Use **Linked** where the relationship is structural.

A structural relationship is part of the core ZCD architecture model.

Example:

Interface/Data Flow -> Linked conduit

This means the selected Conduit carries or represents the Interface/Data Flow.

### 3.2 Related

Use **Related** where the relationship is contextual.

A contextual relationship helps explain or trace the record, but it is not the primary structure.

Examples:

Dependency -> Related interface/data flow
Dependency -> Related access path
Access Path -> Related interface/data flow
Access Path -> Related dependency

### 3.3 Terminology Rule

Do not use Linked and Related interchangeably.

| Term | Use when | Example |
| --- | --- | --- |
| Linked | Structural relationship | Interface/Data Flow has Linked conduit. |
| Related | Contextual relationship | Dependency has Related access path. |

## 4. Shared Selector Modal Behaviour

All selector modals should follow the same basic pattern.

### 4.1 Standard Modal Structure

Each selector modal includes:

- modal title

- subtitle

- search field

- result table

- selected item state

- Cancel button

- primary selection button

### 4.2 Standard Layout

Recommended layout:

Modal title
Subtitle

Search field

Selectable table

Cancel | Select <object>

### 4.3 Search Behaviour

Search should support:

- key

- name

- description

- type

- source object

- target object

- owner where applicable

Search should be case-insensitive.

Search should support partial matches.

Search should not require exact key matching.

### 4.4 Table Selection

Selector tables may support:

- single select

- multi-select

The selection mode must match the field.

| Field | Selection mode |
| --- | --- |
| Source Zone | Single select |
| Target Zone | Single select |
| Linked conduit | Multi-select where flows can traverse multiple Conduits |
| Related interface/data flow | Multi-select |
| Related access path | Multi-select |
| Related dependency | Multi-select |

### 4.5 Empty State

If no results are found, show:

No matching records found.

Supporting text:

Adjust your search or confirm that the required record has been created in this ZCD Baseline version.

### 4.6 No Eligible Records State

If records exist but none are eligible, show:

No eligible records available.

Supporting text:

Records may be unavailable because they are excluded, deleted, from another version, or do not meet the selection rules for this field.

## 5. Version Scope Rule

Selector modals must only show eligible records from the selected ZCD Baseline version unless the modal is explicitly designed for cross-version comparison.

Default rule:

Only select records from the current ZCD Baseline version.

Do not allow a record from Version 1 to be selected into Version 2 unless the platform has a formal version traceability model that supports it.

## 6. Read-Only Behaviour

When the selected version is read-only, selector fields must be view-only.

Read-only states:

Submitted for Review
Released
Superseded
Archived

Read-only behaviour:

- disable opening selector modals for editing

- allow opening selected records in view-only mode where supported

- prevent adding, removing or changing selected relationships

- preserve displayed selected values

## 7. Source Zone Selector

### 7.1 Purpose

The Source Zone selector identifies the Zone where a Conduit originates.

It is used in Conduit setup.

### 7.2 Modal Title

Select source Zone

### 7.3 Modal Subtitle

Select the Zone where this Conduit originates.

### 7.4 Search Placeholder

Search by Zone key, name or type...

### 7.5 Primary Button

Select Source Zone

### 7.6 Table Columns

Use:

Zone key
Zone name
Zone type
Workflow state
Owner

### 7.7 Eligibility Rules

A Zone is eligible where:

- it belongs to the selected ZCD Baseline version

- it is active

- it has not been deleted

- it is not excluded

- user has permission to view it

### 7.8 Selection Rule

Source Zone is single-select.

The user must select exactly one Source Zone.

## 8. Target Zone Selector

### 8.1 Purpose

The Target Zone selector identifies the Zone where a Conduit terminates.

It is used in Conduit setup.

### 8.2 Modal Title

Select target Zone

### 8.3 Modal Subtitle

Select the Zone where this Conduit terminates.

### 8.4 Search Placeholder

Search by Zone key, name or type...

### 8.5 Primary Button

Select Target Zone

### 8.6 Table Columns

Use:

Zone key
Zone name
Zone type
Workflow state
Owner

### 8.7 Eligibility Rules

A Zone is eligible where:

- it belongs to the selected ZCD Baseline version

- it is active

- it has not been deleted

- it is not excluded

- user has permission to view it

### 8.8 Selection Rule

Target Zone is single-select.

The user must select exactly one Target Zone.

### 8.9 Same Zone Validation

Source Zone and Target Zone must not be the same.

If the user selects the same Zone, block completion.

Message:

Source Zone and Target Zone cannot be the same.

Supporting text:

Select two different Zones to define this Conduit relationship.

## 9. Linked Conduit Selector

### 9.1 Purpose

The Linked Conduit selector links an Interface/Data Flow to one or more Conduits.

It is structural because it identifies which Conduit carries or represents the Interface/Data Flow.

### 9.2 Modal Title

Select linked Conduit

### 9.3 Modal Subtitle

Select one or more Conduits that carry or represent this Interface/Data Flow. Linked Conduits help show how the flow crosses Zone boundaries or supports a defined communication path.

### 9.4 Search Placeholder

Search by Conduit key, name, type, Source Zone or Target Zone

### 9.5 Primary Button

Select Conduit

If multi-select is enabled, use:

Select Conduits

### 9.6 Table Columns

Use:

Conduit key
Conduit name
Conduit type
Source Zone
Target Zone
Direction
Owner

### 9.7 Eligibility Rules

A Conduit is eligible where:

- it belongs to the selected ZCD Baseline version

- it is active

- it has not been deleted

- it is not excluded

- user has permission to view it

### 9.8 Selection Rule

Linked Conduit may support multi-select where one flow traverses or is represented by multiple Conduits.

If the implementation is simplified for MVP, single-select is acceptable only if product design confirms that each Interface/Data Flow maps to one Conduit.

Strategically, multi-select is safer for OT architecture because a flow may cross multiple defined boundaries.

### 9.9 Consistency Warning

If selected Conduits do not align with the Source entity and Target entity context, show a warning.

Message:

The selected Conduit does not appear to match the Source and Target entity context.

Supporting text:

Confirm this relationship before saving.

## 10. Related Interface/Data Flow Selector

### 10.1 Purpose

The Related Interface/Data Flow selector links Dependencies and Access Paths to relevant Interface/Data Flow records.

It is contextual.

### 10.2 Modal Title

Select related Interface/Data Flow

### 10.3 Dependency Modal Subtitle

When used from Dependencies:

Select one or more Interface/Data Flow records that this dependency supports, relies on, or affects.

### 10.4 Access Path Modal Subtitle

When used from Access Paths:

Select one or more Interface/Data Flow records associated with this Access Path.

### 10.5 Search Placeholder

Search by Interface key, description, Source entity, Target entity or Interface type

### 10.6 Primary Button

Select Interface/Data Flow

### 10.7 Table Columns

Use:

Interface key
Description
Source entity
Target entity
Interface type
Direction
Remote access
Execution partner access
Boundary crossing

### 10.8 Eligibility Rules

An Interface/Data Flow is eligible where:

- it belongs to the selected ZCD Baseline version

- it is active

- it has not been deleted

- it is not excluded

- user has permission to view it

### 10.9 Selection Rule

Related Interface/Data Flow supports multi-select.

### 10.10 Contextual Relationship Rule

The selected Interface/Data Flow must be contextually relevant.

Examples:

Correct:

SecureOps Remote Access to SCADA Access Path -> Related Interface/Data Flow -> Remote operators access SCADA system via secure VPN connection

Incorrect:

SecureOps Remote Access to SCADA Access Path -> Related Interface/Data Flow -> PLC network sends process data to SCADA for monitoring and alarms

## 11. Related Access Path Selector

### 11.1 Purpose

The Related Access Path selector links Dependencies to relevant Access Path records.

It is contextual.

### 11.2 Modal Title

Select related Access Path

### 11.3 Modal Subtitle

Select one or more Access Paths linked to this dependency.

### 11.4 Search Placeholder

Search by Access path key, name, Related object, Source entity or Access method

### 11.5 Primary Button

Select Access Path

### 11.6 Table Columns

Use:

Access path key
Access path name
Related object
Source entity
Actor type
Access path type
Access method
Remote access
Execution partner access
Privileged access

### 11.7 Eligibility Rules

An Access Path is eligible where:

- it belongs to the selected ZCD Baseline version

- it is active

- it has not been deleted

- it is not excluded

- user has permission to view it

### 11.8 Selection Rule

Related Access Path supports multi-select.

### 11.9 Contextual Relationship Rule

The selected Access Path should represent a genuine dependency relationship.

Example:

Execution Partners VPN Dependency -> Related Access Path -> SecureOps Remote Access to SCADA Access Path

Do not link Access Paths to Dependencies simply because both mention the same general system.

## 12. Related Dependency Selector

### 12.1 Purpose

The Related Dependency selector links Access Paths to Dependency records.

It is contextual and optional for MVP.

### 12.2 Modal Title

Select related Dependency

### 12.3 Modal Subtitle

Select one or more Dependencies associated with this Access Path.

### 12.4 Search Placeholder

Search by Dependency key, name, Affected object, Dependency item or Dependency type

### 12.5 Primary Button

Select Dependency

### 12.6 Table Columns

Use:

Dependency key
Dependency name
Affected object
Dependency item
Dependency type
External dependency
Execution partner dependency
Boundary impact
SLT impact

### 12.7 Eligibility Rules

A Dependency is eligible where:

- it belongs to the selected ZCD Baseline version

- it is active

- it has not been deleted

- it is not excluded

- user has permission to view it

### 12.8 Selection Rule

Related Dependency supports multi-select.

### 12.9 MVP Rule

This selector may be deferred if MVP scope needs to remain lean.

However, if Related dependency is displayed in the Access Paths table, the selector must be implemented properly. Do not expose a free-text field pretending to be a relationship.

## 13. Type-and-Object Selector Pattern

Several fields use a type-and-object selector pattern.

Examples:

Source entity
Target entity
Affected object
Dependency item
Related object
Source entity

These fields should not be uncontrolled free-text fields.

### 13.1 Required Stored Components

For each type-and-object selector, store:

object_type
object_id
object_display_name

Where the selected item is not an existing system record, store:

object_type
custom_display_name

### 13.2 Display Format

Use:

<Type> · <Object name>

Examples:

Zone · Northfield OT Core Control Zone
SBS · Water Treatment PLC Network
Execution Partner · SecureOps Ltd
Shared service · Shared time service

### 13.3 Object Type Rules

Object type must be a controlled value.

Object display name must be populated.

If object type is Other, the user must provide a custom display name.

If object type is Unknown, the user should provide explanatory notes where the parent record requires it.

## 14. Type-and-Object Selector Controls

### 14.1 Control Structure

The control should include:

- object type selector

- object selector or free-text fallback depending on object type

- display preview

### 14.2 Existing Record Selection

Where object type maps to existing platform records, allow users to search and select the object.

Examples:

- Zone

- Conduit

- Interface/Data Flow

- Access Path

- Dependency

- SBS

- SBS

### 14.3 Named External Object Selection

Where object type maps to a known but external entity, allow controlled entity selection where available.

Examples:

- Execution Partner

- External organisation

- Cloud / hosted service

- Shared service

### 14.4 Custom Entry

Where object type is Other, allow custom entry.

Custom entry must be clearly marked as custom.

Display example:

Other · Temporary engineering support service

## 15. Multi-Select Behaviour

Where a selector supports multi-select, the selected records should display as chips, compact rows or a count with expandable details.

### 15.1 Chip Format

Recommended chip format:

<key> · <name>

Example:

COND-03 · OT Core Zone to Historian Reporting Conduit

### 15.2 Count Format

Where table space is limited, use:

3 selected

Selecting the value should open a view of selected records.

### 15.3 Removal

For editable versions, selected items may be removed.

For read-only versions, selected items may be viewed but not removed.

## 16. Validation Rules

### 16.1 Required Relationship Missing

Use:

This field is required.

### 16.2 Invalid Cross-Version Selection

Use:

This record belongs to a different ZCD Baseline version and cannot be selected.

### 16.3 Deleted or Excluded Record

Use:

This record is no longer available for selection.

### 16.4 Permission Restriction

Use:

You do not have permission to select this record.

### 16.5 Incompatible Selection

Use:

The selected record does not appear to match the context of this relationship.

Supporting text:

Review the source, target, direction and relationship purpose before saving.

## 17. Selector Audit and Traceability

Relationship changes should be auditable.

Capture:

- record updated

- relationship field updated

- old selected value

- new selected value

- updated by

- updated date

For multi-select relationships, audit:

- added relationships

- removed relationships

Audit logs must be version-specific.

## 18. Data Quality Rules

### 18.1 No Free-Text Relationship Substitutes

Do not use free text where a relationship should point to an existing ZCD record.

Incorrect:

Linked conduit: OT to Historian

Correct:

Linked conduit: COND-03 · OT Core Zone to Historian Reporting Conduit

### 18.2 No Cross-Version Leakage

Do not allow records from older or newer ZCD versions to be selected into the current version unless a formal comparison or carry-forward workflow exists.

### 18.3 Linked Must Mean Structural

Do not label contextual relationships as Linked.

### 18.4 Related Must Mean Contextual

Do not label structural Conduit mapping as Related.

### 18.5 Execution Partner Terminology

Selector tables and search results must use Execution Partner terminology.

Correct:

Execution Partner · SecureOps Ltd
Execution partner access
Execution partner dependency

Incorrect:

Execution Partner · SecureOps Ltd
Execution Partner access
Execution partner dependency

## 19. Anti-Patterns

Do not implement selector fields as plain text boxes.

Do not allow users to type record keys manually without validation.

Do not allow relationship selection across ZCD versions by accident.

Do not use the same selector modal copy for every field.

Do not use Linked and Related interchangeably.

Do not allow deleted or excluded records to remain selectable.

Do not allow editing selector values in read-only versions.

## 20. Acceptance Criteria

Selector modal and relationship patterns are acceptable when:

- Source Zone and Target Zone selectors use the agreed modal pattern;

- Source Zone and Target Zone are single-select;

- Source Zone and Target Zone cannot be the same;

- Linked Conduit selector uses structural relationship language;

- Related Interface/Data Flow selector uses contextual relationship language;

- Related Access Path selector uses contextual relationship language;

- Related Dependency selector is implemented where the field is exposed;

- selector tables show the correct columns;

- search works by key, name, description and relevant relationship context;

- selectors only show eligible records from the selected ZCD Baseline version;

- selected relationships are auditable;

- read-only versions prevent relationship changes;

- type-and-object fields store object type, object identifier and display name;

- no free-text relationship substitutes are used for core ZCD relationships.

## 21. Final Locked Rule

ZCD selector modals must create controlled, version-specific relationships between records.

Linked means structural.

Related means contextual.

Source Zone and Target Zone are single-select and cannot be the same.

Linked Conduit is a structural relationship from Interface/Data Flow to Conduit.

Related Interface/Data Flow, Related Access Path and Related Dependency are contextual relationships.

Core relationships must not be captured as uncontrolled free text.

Read-only versions prevent relationship changes.

---

# 13. Versioning, Release States and Audit

## 1. Document Purpose

This document defines the versioning, release state and audit model for the ZCD workspace.

It covers:

- ZCD Baseline versioning

- Release state behaviour

- editable and read-only rules

- submission lock

- sent-back workflow

- release workflow

- superseded and archived versions

- Create New Version behaviour

- audit requirements

- version-specific record handling

- acceptance criteria

This document should be read after:

- 01_zcd_locked_principles.md

- 02_create_zcd_and_overview.md

- 03_lifecycle_navigation_and_stage_rules.md

- 04_workspace_tabs_and_registers.md

- 05_zones.md

- 06_conduits.md

- 07_interfaces_and_data_flows.md

- 08_dependencies.md

- 09_access_paths.md

- 10_slt_summary.md

- 11_review_and_release.md

- 12_selector_modals_and_relationship_patterns.md

## 2. Purpose

ZCD versioning controls how a ZCD Baseline moves from draft preparation to governance review, release and post-release change.

The versioning model ensures that:

- draft work is editable;

- submitted work is locked;

- released work is controlled;

- post-release change happens through a new version;

- historical versions remain traceable;

- audit events are preserved;

- records do not leak across versions.

Versioning is not optional. It is required because a released ZCD Baseline becomes a controlled project artefact.

## 3. Core Versioning Principle

A ZCD Baseline may have multiple versions.

Each version represents a controlled snapshot of the baseline content at a point in time.

The selected version controls:

- displayed records;

- Release state;

- editability;

- lifecycle status;

- register counts;

- release package counts;

- highlights;

- selector eligibility;

- audit history.

The current UI design uses the label:

Release state

Keep this label unless formally changed.

## 4. Baseline and Version Model

### 4.1 ZCD Baseline

The ZCD Baseline is the parent object.

It represents the overall Zones & Conduits baseline for a project.

A baseline includes:

- baseline identity;

- project link;

- owner;

- scope note;

- target completion date;

- version list;

- current selected version;

- audit history.

### 4.2 ZCD Baseline Version

A ZCD Baseline Version is a version-specific snapshot of the baseline content.

A version includes:

- version number;

- Release state;

- lifecycle progress;

- Zones;

- Conduits;

- Interfaces & Data Flows;

- Dependencies;

- Access Paths;

- proposed SLT records;

- assumptions;

- review summaries;

- release package;

- highlights;

- submission and release audit metadata.

### 4.3 Version Number

Version numbers should be sequential integers.

Example:

Version 1
Version 2
Version 3

Do not use vague labels such as:

Draft A
Final
Latest
Updated final

The platform may display:

Version: 1

or:

Version 1

Use the pattern already established in the UI.

## 5. Release States

Use the following Release states:

Not released
Submitted for Review
Sent Back
Released
Superseded
Archived

### 5.1 Release State Table

| Release state | Editable? | Meaning |
| --- | --- | --- |
| Not released | Yes | Version is being prepared and has not yet been submitted or released. |
| Submitted for Review | No | Version has been submitted for governance review and is locked. |
| Sent Back | Yes | Governance returned the version for correction and resubmission. |
| Released | No | Governance approved and released the version. |
| Superseded | No | A newer released version has replaced this version. |
| Archived | No | Version is retained for history only. |

### 5.2 Release State Is Version-Specific

Release state applies to the selected version, not the baseline as a whole.

Example:

| Version | Release state |
| --- | --- |
| Version 1 | Superseded |
| Version 2 | Released |
| Version 3 | Not released |

The workspace must always make clear which version the user is viewing.

## 6. Editable States

The following Release states are editable:

Not released
Sent Back

Editable means authorised users may:

- edit Overview metadata;

- create Zones;

- edit Zones;

- create Conduits;

- edit Conduits;

- edit Interfaces & Data Flows;

- edit Dependencies;

- edit Access Paths;

- edit proposed SLT records;

- edit assumptions;

- complete setup steps;

- complete review summaries;

- submit the baseline when criteria are met.

Permissions still apply. Editable Release state does not mean every user can edit.

## 7. Read-Only States

The following Release states are read-only:

Submitted for Review
Released
Superseded
Archived

Read-only means users may view records, but must not change the selected version.

Read-only behaviour includes:

- disable Overview metadata editing;

- hide or disable Create Zone;

- hide or disable Create Conduit;

- hide or disable Add Interface/Data Flow;

- hide or disable Add Dependency;

- hide or disable Add Access Path;

- disable table editing;

- disable row deletion;

- disable selector changes;

- disable step completion changes;

- disable proposed SLT edits;

- disable assumption edits;

- keep search, filtering and view navigation available.

Read-only behaviour must be consistent across all ZCD tabs.

## 8. Initial Version Creation

### 8.1 Version 1 Creation

When a user creates a ZCD Baseline, the system creates Version 1 automatically.

Initial values:

| Field | Initial value |
| --- | --- |
| Version | 1 |
| Release state | Not released |
| Architecture | In progress |
| SLT assessment | Not started |
| Review & release | Not started |
| Created by | Current user |
| Created date | Current date |
| Last updated | Current date |

### 8.2 Transaction Rule

Creating the baseline and Version 1 must happen in one transaction.

If Version 1 creation fails, baseline creation must fail.

Do not allow orphan baseline records without a version.

## 9. Submission Lock

### 9.1 Submission Action

The user submits the selected version using:

Submit ZCD Baseline

### 9.2 Submission Result

On successful submission:

- Release state changes to Submitted for Review;

- selected version becomes read-only;

- submission notes are stored;

- submitted by is stored;

- submitted date is stored;

- governance review is initiated;

- all create, edit and delete actions are disabled.

### 9.3 Submission Is Not Release

Submission is not release.

The user submits.

Governance approves and releases.

Do not label the pre-governance user action as:

Release ZCD Baseline

That is wrong and will create process confusion.

## 10. Submitted for Review State

### 10.1 Purpose

Submitted for Review means the selected version is under governance review.

The version is locked while governance review is in progress.

### 10.2 Behaviour

When Release state is Submitted for Review:

- all content is view-only;

- lifecycle tabs remain navigable;

- register tabs remain searchable;

- selected relationships remain visible;

- submission notes remain visible;

- editing is blocked.

### 10.3 Editing Block Message

Use:

This version is read-only.

Supporting text:

This ZCD Baseline version has been submitted for governance review and cannot be edited while review is in progress.

## 11. Sent Back State

### 11.1 Purpose

Sent Back allows governance to return the selected version for correction.

It is the only route back to editing after submission.

### 11.2 Behaviour

When governance sends a version back:

- Release state changes to Sent Back;

- version becomes editable;

- sent back by is stored;

- sent back date is stored;

- sent back reason is stored where available;

- user may correct content;

- user may resubmit.

### 11.3 Sent Back Message

Use:

ZCD Baseline sent back for correction.

Supporting text:

Governance has returned this version for updates. Make the required corrections and resubmit the ZCD Baseline for review.

### 11.4 Resubmission

A Sent Back version is resubmitted using:

Submit ZCD Baseline

The system must preserve prior submission and sent-back audit events.

Do not overwrite the original submission history.

## 12. Released State

### 12.1 Purpose

Released means governance has approved and released the selected version.

Released versions are controlled baseline artefacts.

### 12.2 Behaviour

When Release state is Released:

- version is permanently read-only;

- approved and released by is stored;

- approved and released date is stored;

- release notes are stored where available;

- version becomes controlled input to downstream activities;

- Create New Version may become available if version rules allow.

### 12.3 Approval Equals Release

Governance approval and release are one action.

Use:

Approved and released by
Approved and released date

Do not show separate Approved by and Released by fields unless the workflow is formally split later.

### 12.4 Released Version Message

Use:

Version released.

Supporting text:

This ZCD Baseline version has been approved and released. It is read-only. Create a new version to make further changes.

## 13. Superseded State

### 13.1 Purpose

Superseded means a newer released version has replaced this released version.

### 13.2 Behaviour

When a newer version is released:

- previous released version may become Superseded;

- superseded version remains read-only;

- superseded version remains available for historical traceability;

- superseded version must not be edited.

### 13.3 Display Example

Version 1 — Superseded
Version 2 — Released

### 13.4 Superseded Message

Use:

This version has been superseded.

Supporting text:

A newer released version exists. This version is retained for historical traceability and cannot be edited.

## 14. Archived State

### 14.1 Purpose

Archived means the version is retained for history but is no longer active for normal working use.

### 14.2 Behaviour

Archived versions are read-only.

They may be hidden from default lists but should remain accessible where permissions allow.

### 14.3 Archive Rule

Archiving must not delete the version or its records.

Archive is a state change, not a deletion.

### 14.4 Archived Message

Use:

This version is archived.

Supporting text:

This ZCD Baseline version is retained for history and cannot be edited.

## 15. Create New Version

### 15.1 Purpose

Create New Version allows controlled post-release change.

A new version is created from the latest released version.

The released version remains locked and unchanged.

### 15.2 Availability Rule

Create New Version is available only where version rules allow.

The current locked rule is:

If any version has not been released, the Create New Version button is not displayed.

This prevents uncontrolled parallel drafts.

### 15.3 Modal Title

Use:

Create new ZCD version?

### 15.4 Modal Body

Use:

Creating a new version will copy the latest released ZCD Baseline into a new editable draft. The released version will remain locked and unchanged. Use the new version to make updates to Zones, Conduits, Interfaces & Data Flows, Dependencies, Access Paths, SLT records and assumptions.

### 15.5 Version Note

Label:

Version note (optional)

Placeholder:

e.g. Create Version 2 to update the ZCD Baseline following changes to remote access, conduit boundaries and SLT assumptions.

### 15.6 Modal Buttons

Use:

Cancel
Create New Version

### 15.7 New Version Result

When a new version is created:

- latest released version remains locked;

- new version number is incremented;

- new version Release state is Not released;

- new version is editable;

- records are copied from the latest released version;

- lifecycle progress is recalculated or reset according to change rules;

- audit event is recorded.

## 16. Record Copy Behaviour

### 16.1 Purpose

Creating a new version copies baseline records so users do not start from scratch.

### 16.2 Copied Records

The following records should be copied:

- Zones;

- Conduits;

- Interfaces & Data Flows;

- Dependencies;

- Access Paths;

- proposed SLT records;

- assumptions;

- review summaries, where applicable.

### 16.3 Copy Traceability

Copied records should retain traceability to the source version record.

Recommended fields:

source_version_id
source_record_id
copied_from_version

### 16.4 Record Keys

The product must decide whether copied records retain the same visible keys or receive new version-scoped keys.

Recommended MVP approach:

Retain visible keys within the new version and rely on version scope for uniqueness.

Example:

| Version | Zone key | Zone name |
| --- | --- | --- |
| Version 1 | ZONE-01 | Northfield OT Core Control Zone |
| Version 2 | ZONE-01 | Northfield OT Core Control Zone |

This is acceptable if keys are unique within version scope.

### 16.5 Cross-Version Record Identity

Do not treat copied records as the same database row.

They should be separate version-specific records with traceability to the previous version.

This avoids mutating released history.

## 17. Version-Specific Selector Behaviour

Selector modals must only show records from the selected version by default.

Example:

When editing Version 2, the user must select Version 2 records.

Do not allow accidental selection of Version 1 records.

### 17.1 Cross-Version Leakage Rule

Block cross-version selection unless a formal cross-version comparison or carry-forward workflow exists.

Message:

This record belongs to a different ZCD Baseline version and cannot be selected.

## 18. Lifecycle Progress Across Versions

### 18.1 New Version Initial Lifecycle State

When a new version is created from a released version, the lifecycle state should reflect that the copied content exists, but needs review for the new version.

Recommended initial state:

| Lifecycle area | Initial state for new version |
| --- | --- |
| Architecture | In progress or Needs review |
| SLT assessment | Not started or Needs review |
| Review & release | Not started |

The exact values depend on whether the platform supports Needs review.

### 18.2 MVP Recommendation

For MVP, use existing lifecycle values:

| Lifecycle area | MVP state |
| --- | --- |
| Architecture | In progress |
| SLT assessment | Not started |
| Review & release | Not started |

This is blunt but practical.

### 18.3 Future Enhancement

Later versions may introduce:

Needs review

This would allow copied content to be distinguished from newly created content.

Do not introduce this unless the workflow is fully designed.

## 19. Audit Model

### 19.1 Audit Purpose

Audit records must prove who changed what and when.

This matters because released ZCD Baselines are controlled project artefacts.

### 19.2 Audit Events

Capture audit events for:

- baseline creation;

- version creation;

- metadata update;

- Zone creation;

- Zone update;

- Zone deletion or exclusion;

- Conduit creation;

- Conduit update;

- Conduit deletion or exclusion;

- Interface/Data Flow creation or update;

- Dependency creation or update;

- Access Path creation or update;

- proposed SLT update;

- assumption creation or update;

- review completion;

- submission;

- sent back;

- resubmission;

- approval and release;

- superseded state change;

- archive action.

### 19.3 Audit Fields

Each audit event should capture:

event_id
tenant_id
project_id
zcd_baseline_id
zcd_version_id
record_type
record_id
event_type
old_value
new_value
performed_by
performed_at
reason_or_note

### 19.4 Audit Granularity

For high-value fields, capture old and new values.

High-value fields include:

- Release state;

- Version number;

- Owner;

- Source Zone;

- Target Zone;

- Linked conduit;

- Related interface/data flow;

- Related access path;

- Proposed SLT;

- SLT confidence;

- SLT rationale;

- External connectivity;

- Remote access;

- Execution partner access;

- External dependency;

- Execution partner dependency;

- Privileged access.

## 20. Submission Audit

### 20.1 Submission Fields

Capture:

submitted_by
submitted_at
submission_notes

### 20.2 Submission Event

Event type:

ZCD_BASELINE_SUBMITTED

### 20.3 Submission Audit Rule

Submission must be a distinct audit event.

Do not record it only as a generic update to Release state.

## 21. Sent Back Audit

### 21.1 Sent Back Fields

Capture:

sent_back_by
sent_back_at
sent_back_reason

### 21.2 Sent Back Event

Event type:

ZCD_BASELINE_SENT_BACK

### 21.3 Sent Back Audit Rule

Sent Back must preserve the governance return reason where available.

The user must be able to understand why the baseline was returned.

## 22. Release Audit

### 22.1 Release Fields

Capture:

approved_and_released_by
approved_and_released_at
release_notes

### 22.2 Release Event

Event type:

ZCD_BASELINE_RELEASED

### 22.3 Release Audit Rule

Release must be a distinct audit event.

Do not treat release as a normal edit.

Release changes control status and locks the version permanently.

## 23. New Version Audit

### 23.1 New Version Fields

Capture:

created_by
created_at
version_note
based_on_version

### 23.2 New Version Event

Event type:

ZCD_VERSION_CREATED

### 23.3 New Version Audit Rule

The audit event must identify the source version used to create the new version.

Example:

Version 2 created from Version 1.

## 24. Delete, Exclude and Archive

### 24.1 Delete

Delete removes a draft record from the active working version where allowed.

Delete must not be allowed in read-only versions.

### 24.2 Exclude

Exclude removes a record from active use while retaining it for traceability.

Exclude is safer than hard delete where records have relationships.

### 24.3 Archive

Archive applies to baseline versions or records retained for history.

Archive must not physically delete records.

### 24.4 Recommended MVP Rule

Use soft deletion for records.

Recommended fields:

deleted_at
deleted_by
deleted_reason

Use exclusion where business traceability is required:

excluded_at
excluded_by
excluded_reason

## 25. Data Quality Rules

### 25.1 No Editing Released Records

Released version records must never be edited in place.

Any post-release change must happen in a new version.

### 25.2 No Parallel Drafts

Do not allow multiple open draft versions unless the product design formally supports branching.

The current rule blocks Create New Version when any version is not released.

### 25.3 No Cross-Version Record Mutation

Editing Version 2 must not mutate Version 1 records.

### 25.4 Version-Specific Counts

Release package counts and highlights must be calculated from the selected version only.

### 25.5 Audit Must Be Immutable

Audit records must not be editable by normal users.

Correction should be handled through new audit events, not audit mutation.

## 26. Anti-Patterns

Do not edit released versions.

Do not overwrite submitted versions during governance review.

Do not allow a user to bypass Sent Back and edit a Submitted for Review version.

Do not create a new version from an unreleased draft.

Do not allow selector relationships to point accidentally to records from another version.

Do not manually update release package counts.

Do not treat governance release as a normal field update.

Do not delete audit records.

## 27. Acceptance Criteria

Versioning, Release States and Audit are acceptable when:

- Version 1 is created automatically with a new ZCD Baseline;

- Release state is shown for the selected version;

- Not released versions are editable;

- Submitted for Review versions are read-only;

- Sent Back versions are editable;

- Released versions are permanently read-only;

- Superseded and Archived versions are read-only;

- Submit ZCD Baseline changes Release state to Submitted for Review;

- governance can send a submitted version back;

- governance can approve and release a submitted version;

- released versions cannot be edited;

- Create New Version copies the latest released version into a new editable draft;

- Create New Version is hidden when any version is not released;

- selectors only show records from the selected version;

- audit events are captured for submission, sent back, release and new version creation;

- release package counts and highlights are calculated from the selected version;

- no released content is mutated by post-release change.

## 28. Final Locked Rule

ZCD Baseline versions are controlled snapshots.

Release state applies to the selected version.

Not released and Sent Back versions are editable.

Submitted for Review, Released, Superseded and Archived versions are read-only.

Submission locks the selected version for governance review.

Governance may send the version back or approve and release it.

Released versions are never edited in place.

Post-release change requires Create New Version.

Selector relationships, release package counts and highlights must be version-specific.

Audit events must be captured for all state-changing actions.

---

# 14. Validation Rules and Error Messages

## 1. Document Purpose

This document defines the validation model and error message standards for the ZCD workspace.

It covers:

- validation principles

- field-level validation

- step-level validation

- lifecycle validation

- submission validation

- version-state validation

- relationship validation

- duplicate prevention

- warning versus blocking logic

- error message standards

- acceptance criteria

This document should be read after:

- 01_zcd_locked_principles.md

- 02_create_zcd_and_overview.md

- 03_lifecycle_navigation_and_stage_rules.md

- 04_workspace_tabs_and_registers.md

- 05_zones.md

- 06_conduits.md

- 07_interfaces_and_data_flows.md

- 08_dependencies.md

- 09_access_paths.md

- 10_slt_summary.md

- 11_review_and_release.md

- 12_selector_modals_and_relationship_patterns.md

- 13_versioning_release_states_and_audit.md

## 2. Purpose

Validation ensures the ZCD Baseline is structured, complete, traceable and safe to submit for governance review.

ZCD validation must prevent:

- incomplete baseline creation

- incomplete Zone setup

- incomplete Conduit setup

- invalid Source Zone and Target Zone combinations

- duplicate Conduits

- missing proposed SLT records

- missing rationale

- missing assumption status

- invalid relationship selections

- inconsistent indicator values

- editing read-only versions

- submitting incomplete baselines

Validation must support users without turning the workflow into bureaucracy.

The goal is to block material defects and warn on material uncertainty.

## 3. Validation Principles

### 3.1 Block What Breaks the Baseline

Use blocking validation where the issue would make the ZCD Baseline structurally incomplete, misleading or unsafe to submit.

Examples:

- Owner missing when creating a baseline

- Source Zone missing for a Conduit

- Target Zone missing for a Conduit

- Source Zone and Target Zone are the same

- duplicate Conduit relationship

- Proposed SLT missing during SLT Assessment completion

- rationale missing where Proposed SLT is selected

- assumptions not recorded or explicitly confirmed as not required

- submission attempted before required reviews are complete

- edit attempted on a read-only version

### 3.2 Warn Where Judgement Is Required

Use warning validation where the issue may be valid but requires user judgement.

Examples:

- Source entity and Target entity are the same

- Linked Conduit does not appear to match Source/Target context

- Remote access is Present but encryption method is Unknown

- Execution Partner is selected but Execution partner access is Not present

- SLT confidence is Low but no assumptions exist

- architecture record changed after SLT Assessment started

### 3.3 Do Not Over-Validate Placeholder Examples

Some screen data is placeholder content for developer implementation.

Do not hard-code sample values as business rules.

Validate against the controlled field model, not against example row content.

### 3.4 Validate by Lifecycle Stage

Validation must reflect the active lifecycle stage.

Do not require SLT fields during early Architecture setup unless the user is completing the SLT Assessment stage.

Do not require Review & Release fields before the user reaches Review & Release.

### 3.5 Release State Overrides Everything

If the selected version is read-only, validation must prevent editing regardless of lifecycle stage.

Read-only states:

Submitted for Review
Released
Superseded
Archived

## 4. Validation Severity

Use three validation severities:

Blocking error
Warning
Information

### 4.1 Blocking Error

A blocking error prevents the user from completing the action.

Use for:

- missing required fields

- invalid relationships

- duplicate Conduits

- edit attempts on read-only versions

- submission before readiness criteria are met

### 4.2 Warning

A warning allows the user to continue only where the issue may be legitimate.

Use for:

- unusual but possible relationships

- incomplete contextual information

- low confidence with missing assumptions

- potential mismatch between selected related records

### 4.3 Information

Information messages explain state or outcome.

Use for:

- successful save

- read-only version notice

- submitted for review notice

- released version notice

## 5. Standard Error Message Style

Error messages must be plain, specific and action-oriented.

Do not use vague messages.

### 5.1 Good Error Message Pattern

Use:

<Problem>. <Action needed>.

Example:

Source Zone is required. Select a Source Zone before completing this step.

### 5.2 Bad Error Message Examples

Do not use:

Invalid input.

Something went wrong.

Error.

Please check.

These are not acceptable for a controlled GRC platform.

### 5.3 Tone

Use direct, professional language.

Do not blame the user.

Do not use casual language.

Do not use technical stack language.

Bad:

Foreign key constraint failed.

Good:

The selected record is no longer available. Select another record before saving.

## 6. Common Field Validation

### 6.1 Required Field

Message:

This field is required.

Use for simple required fields.

For high-value fields, use field-specific messages.

Example:

Owner is required. Select an owner before creating the ZCD Baseline.

### 6.2 Minimum Length

Message:

Enter at least <number> characters.

Example:

Enter at least 20 characters.

### 6.3 Maximum Length

Message:

Maximum length is <number> characters.

Example:

Maximum length is 500 characters.

### 6.4 Spaces Only

Message:

Enter a value, not only spaces.

### 6.5 Invalid Characters

Message:

Use only permitted characters.

For keys:

Use only letters, numbers, hyphens and underscores.

### 6.6 Duplicate Key

Message:

This key already exists in the selected ZCD Baseline version.

Supporting text:

Use a different key or select the existing record.

## 7. Create ZCD Baseline Validation

### 7.1 Required Fields

Required:

Owner

Optional:

Target completion date
Scope note

### 7.2 Owner Missing

Blocking error:

Owner is required. Select an owner before creating the ZCD Baseline.

### 7.3 Scope Note Maximum Length

If Scope note exceeds the configured limit:

Maximum length is 600 characters.

### 7.4 Create Baseline Transaction Failure

If baseline creation fails:

The ZCD Baseline could not be created.

Supporting text:

No baseline has been saved. Try again or contact support if the issue continues.

### 7.5 Orphan Version Prevention

The system must not create a baseline without Version 1.

If Version 1 creation fails, baseline creation must fail.

## 8. Zone Validation

### 8.1 Zone Details Required Fields

Required fields:

Zone name
Zone type
Owner
Operational purpose

### 8.2 Zone Name Validation

Minimum length:

3 characters

Maximum length:

100 characters

Messages:

Zone name is required.

Zone name must be at least 3 characters.

Zone name must not exceed 100 characters.

### 8.3 Zone Type Missing

Blocking error:

Zone type is required. Select a Zone type before completing this step.

### 8.4 Zone Owner Missing

Blocking error:

Owner is required. Select an owner for this Zone.

### 8.5 Included SBS Missing

Where the Zone requires included SBS records, use:

At least one SBS record is required for this Zone.

If the Zone type allows no SBS records, require explicit confirmation.

Message:

Confirm that no SBS records are required for this Zone.

### 8.6 Grouping Criteria Missing

Blocking error:

Grouping criteria are required. Add at least one grouping criterion before completing this step.

### 8.7 Boundary & Exposure Missing

Use field-specific errors for required boundary fields.

Examples:

Boundary type is required.

Boundary confidence is required.

External connectivity status is required.

### 8.8 Zone Proposed SLT Missing

Blocking error:

Proposed SLT is required. Select a proposed SLT before completing this step.

### 8.9 Zone SLT Confidence Missing

Blocking error:

SLT confidence is required. Select a confidence level before completing this step.

### 8.10 Zone SLT Rationale Missing

Blocking error:

SLT rationale is required. Explain why this SLT is proposed for the Zone.

### 8.11 Zone Rationale Wording Warning

Warning:

The rationale does not appear to refer to the Zone.

Supporting text:

Review the rationale and confirm it explains why the proposed SLT applies to this Zone.

### 8.12 Zone Assumptions Missing

Blocking error:

Assumption status is required. Add assumptions or confirm that no assumptions are required.

## 9. Conduit Validation

### 9.1 Conduit Details Required Fields

Required fields:

Conduit name
Conduit key
Conduit type
Conduit owner
Conduit description
Operational purpose

### 9.2 Conduit Name Validation

Messages:

Conduit name is required.

Conduit name must be at least 3 characters.

Conduit name must not exceed 100 characters.

### 9.3 Conduit Key Validation

Messages:

Conduit key is required.

Conduit key must be at least 3 characters.

Conduit key must not exceed 12 characters.

Use only letters, numbers, hyphens and underscores.

This Conduit key already exists in the selected ZCD Baseline version.

### 9.4 Source Zone Missing

Blocking error:

Source Zone is required. Select a Source Zone before completing this step.

### 9.5 Target Zone Missing

Blocking error:

Target Zone is required. Select a Target Zone before completing this step.

### 9.6 Same Source and Target Zone

Blocking error:

Source Zone and Target Zone cannot be the same.

Supporting text:

Select two different Zones to define this Conduit relationship.

### 9.7 Direction Missing

Blocking error:

Direction is required. Select a direction before completing this step.

### 9.8 Hard Duplicate Conduit

Blocking error title:

Existing Conduit found

Body:

A Conduit with this Source Zone, Target Zone, Direction and Conduit type already exists in this ZCD Baseline version.

Actions:

Open Existing Conduit
Change Selection

Do not allow Continue Anyway for hard duplicates.

### 9.9 Possible Duplicate Conduit

Warning title:

Similar Conduit found

Body:

Check whether this is a separate communication path or a duplicate of an existing Conduit.

Actions:

View Similar Conduit
Continue Anyway

### 9.10 Conduit Boundary Fields Missing

Blocking errors:

Boundary crossing is required.

IT/OT boundary presence is required.

Trust relationship is required.

Segmentation approach is required.

Boundary confidence is required.

### 9.11 Conduit Proposed SLT Missing

Blocking error:

Proposed SLT is required. Select a proposed SLT before completing this step.

### 9.12 Conduit SLT Confidence Missing

Blocking error:

SLT confidence is required. Select a confidence level before completing this step.

### 9.13 Conduit SLT Rationale Missing

Blocking error:

SLT rationale is required. Explain why this SLT is proposed for the Conduit.

### 9.14 Conduit Rationale Wording Warning

Warning:

The rationale does not appear to refer to the Conduit.

Supporting text:

Review the rationale and confirm it explains why the proposed SLT applies to this Conduit.

### 9.15 Incorrect Conduit Rationale Pattern

Warn where the rationale says:

because the Zone supports

Message:

Conduit rationale should refer to the Conduit, not the Zone.

### 9.16 Conduit Assumptions Missing

Blocking error:

Assumption status is required. Add assumptions or confirm that no assumptions are required.

## 10. Interfaces & Data Flows Validation

### 10.1 Required Fields

Recommended required fields:

Interface key
Description
Source entity
Target entity
Interface type
Flow purpose
Direction
Connectivity type
External connectivity
Remote access
Execution partner access
Boundary crossing
Linked conduit

### 10.2 Description Missing

Blocking error:

Description is required. Describe the interface or data flow before saving.

### 10.3 Source Entity Missing

Blocking error:

Source entity is required. Select where the interface or data flow originates.

### 10.4 Target Entity Missing

Blocking error:

Target entity is required. Select where the interface or data flow terminates.

### 10.5 Same Source and Target Entity

Warning:

Source and Target entity are the same.

Supporting text:

Confirm this is an internal flow and not a selection error.

### 10.6 Linked Conduit Missing

Blocking error where required:

Linked Conduit is required. Select the Conduit that carries or represents this Interface/Data Flow.

### 10.7 Linked Conduit Mismatch

Warning:

The selected Conduit does not appear to match the Source and Target entity context.

Supporting text:

Confirm this relationship before saving.

### 10.8 Remote Access Method Inconsistency

Warning or blocking error:

Remote access method conflicts with Remote access status.

Supporting text:

If a remote access method is selected, Remote access should usually be Present.

### 10.9 Execution Partner Access Inconsistency

Warning or blocking error:

Execution Partner involvement conflicts with Execution partner access status.

Supporting text:

If an Execution Partner is selected as Source or Target, Execution partner access should usually be Present.

## 11. Dependencies Validation

### 11.1 Required Fields

Recommended required fields:

Dependency key
Dependency name
Description
Affected object
Dependency item
Dependency type
Direction
Dependency relevance
Failure mode
External dependency
Execution partner dependency
Boundary impact
SLT impact

### 11.2 Affected Object Missing

Blocking error:

Affected object is required. Select the object affected by this dependency.

### 11.3 Dependency Item Missing

Blocking error:

Dependency item is required. Select what the affected object depends on.

### 11.4 Dependency Type Missing

Blocking error:

Dependency type is required. Select the category of dependency.

### 11.5 Failure Mode Missing

Blocking error:

Failure mode is required. Select the expected consequence if the dependency fails.

### 11.6 Invalid Dependency Type

Blocking error:

Dependency type must be a dependency category.

Supporting text:

Use values such as Remote access dependency, Time synchronisation dependency or Firewall / enforcement dependency.

### 11.7 Execution Partner Dependency Inconsistency

Warning or blocking error:

Execution Partner dependency status conflicts with the selected dependency item.

Supporting text:

If the dependency item is an Execution Partner or Execution Partner service, Execution partner dependency should be Present.

### 11.8 External Dependency Inconsistency

Warning:

External dependency status may not match the selected dependency item.

Supporting text:

If the dependency item is external to the OT project boundary, External dependency should usually be Present.

### 11.9 Related Record Mismatch

Warning:

The selected related record may not match this dependency context.

Supporting text:

Review the related Interface/Data Flow or Access Path before saving.

## 12. Access Paths Validation

### 12.1 Required Fields

Recommended required fields:

Access path key
Access path name
Description
Related object
Source entity
Actor type
Access path type
Access method
Remote access
Execution partner access
Privileged access
Authentication method
Encryption method

### 12.2 Related Object Missing

Blocking error:

Related object is required. Select the object this access path relates to.

### 12.3 Source Entity Missing

Blocking error:

Source entity is required. Select who or what initiates the access.

### 12.4 Access Path Type Missing

Blocking error:

Access path type is required. Select the category of access path.

### 12.5 Access Method Missing

Blocking error:

Access method is required. Select how access is provided.

### 12.6 Remote Access Inconsistency

Warning or blocking error:

Access method conflicts with Remote access status.

Supporting text:

If the access method is VPN, remote desktop, web portal or cloud portal, Remote access should usually be Present.

### 12.7 Execution Partner Access Inconsistency

Warning or blocking error:

Execution Partner access status conflicts with the selected source entity or actor type.

Supporting text:

If the source entity is an Execution Partner or the actor type is Execution partner engineer, Execution partner access should be Present.

### 12.8 Privileged Access Inconsistency

Warning:

Privileged access status may not match the selected access path type.

Supporting text:

Engineering access, privileged administration and emergency access should be reviewed for privileged access.

### 12.9 Authentication Method Inconsistency

Warning:

Authentication method may not be valid for this access path.

Supporting text:

Remote or privileged access should not normally use Not applicable for authentication.

### 12.10 Encryption Method Inconsistency

Warning:

Encryption method may not be valid for this access path.

Supporting text:

Remote access should usually have an encryption method or be marked as Unknown.

## 13. SLT Summary Validation

### 13.1 Proposed SLT Missing

Blocking error during SLT Assessment completion:

Proposed SLT is required. Complete the proposed SLT for this entity.

### 13.2 SLT Confidence Missing

Blocking error:

SLT confidence is required. Select a confidence level for the proposed SLT.

### 13.3 Rationale Missing

Blocking error:

SLT rationale is required. Provide a rationale for the proposed SLT.

### 13.4 Assumptions Missing

Blocking error:

Assumption status is required. Add assumptions or confirm that no assumptions are required.

### 13.5 Low Confidence Without Assumptions

Warning:

Low or unknown confidence usually requires assumptions.

Supporting text:

Confirm whether assumptions are required before completing the assessment.

### 13.6 Not Proposed Row

Blocking error during Review & Release gating:

Proposed SLT is incomplete.

Supporting text:

Complete the SLT proposal or confirm that the entity is out of scope if that option is supported.

## 14. Lifecycle Validation

### 14.1 Architecture to SLT Assessment

Blocking message:

Architecture stage is not complete.

Supporting text:

Complete the required Zones, Conduits and architecture registers before moving to SLT Assessment.

### 14.2 SLT Assessment to Review & Release

Blocking message:

SLT Assessment stage is not complete.

Supporting text:

Complete the required proposed SLT records, rationale and assumptions before moving to Review & Release.

### 14.3 Review & Release Submission

Blocking message:

The ZCD Baseline cannot be submitted yet.

Supporting text:

Complete the required reviews and submission readiness checks before submitting this version for governance review.

## 15. Release State Validation

### 15.1 Edit Attempt on Submitted Version

Blocking message:

This version is read-only.

Supporting text:

This ZCD Baseline version has been submitted for governance review and cannot be edited while review is in progress.

### 15.2 Edit Attempt on Released Version

Blocking message:

This version is released and read-only.

Supporting text:

Create a new version to make further changes.

### 15.3 Edit Attempt on Superseded Version

Blocking message:

This version has been superseded.

Supporting text:

A newer released version exists. This version is retained for historical traceability and cannot be edited.

### 15.4 Edit Attempt on Archived Version

Blocking message:

This version is archived.

Supporting text:

This ZCD Baseline version is retained for history and cannot be edited.

## 16. Submission Validation

### 16.1 Required Conditions

Before submission, validate:

- selected version is editable

- Release state is Not released or Sent Back

- Architecture lifecycle criteria are complete

- SLT Assessment lifecycle criteria are complete

- Zone reviews are complete

- Conduit reviews are complete

- Release Package counts are available

- required assumptions are complete

- no blocking errors remain

### 16.2 Already Submitted

Blocking message:

This ZCD Baseline version has already been submitted for governance review.

### 16.3 Already Released

Blocking message:

This ZCD Baseline version has already been released.

### 16.4 Missing Reviews

Blocking message:

Complete all required reviews before submitting the ZCD Baseline.

### 16.5 Missing Release Package Content

Warning or blocking message depending configuration:

The release package appears incomplete.

Supporting text:

Review the package counts before submitting this ZCD Baseline for governance review.

## 17. Relationship Validation

### 17.1 Cross-Version Selection

Blocking message:

This record belongs to a different ZCD Baseline version and cannot be selected.

### 17.2 Deleted or Excluded Record

Blocking message:

This record is no longer available for selection.

### 17.3 Permission Restriction

Blocking message:

You do not have permission to select this record.

### 17.4 Incompatible Selection

Warning:

The selected record does not appear to match the context of this relationship.

Supporting text:

Review the source, target, direction and relationship purpose before saving.

## 18. Warning Confirmation

Warnings should require user acknowledgement where the user is allowed to continue.

### 18.1 Warning Confirmation Pattern

Use:

Continue Anyway

only where continuing is allowed.

Do not show Continue Anyway for blocking errors.

### 18.2 Warning Audit

Where a user continues despite a warning, capture:

- warning type

- record id

- user id

- date/time

- acknowledgement action

This is important for governance-grade traceability.

## 19. Success Messages

### 19.1 Save Success

Use:

Changes saved.

### 19.2 Step Complete

Use:

Step completed.

### 19.3 Baseline Created

Use:

ZCD Baseline created.

### 19.4 Baseline Submitted

Use:

ZCD Baseline submitted for review.

### 19.5 New Version Created

Use:

New ZCD version created.

### 19.6 Released

Use:

ZCD Baseline released.

## 20. Anti-Patterns

Do not use generic Invalid input errors.

Do not expose database or API exception messages to users.

Do not allow users to bypass blocking validation.

Do not show Continue Anyway for hard duplicate Conduits.

Do not allow read-only version edits through inline tables or selector modals.

Do not validate SLT fields too early during Architecture unless the user is completing SLT Assessment.

Do not treat placeholder sample data as business logic.

Do not leave assumptions blank.

## 21. Acceptance Criteria

Validation is acceptable when:

- required fields block completion where needed;

- warnings allow continuation only where continuation is safe;

- hard duplicate Conduits are blocked;

- possible duplicate Conduits warn but allow continuation;

- Source Zone and Target Zone cannot be the same;

- read-only Release states block editing everywhere;

- lifecycle progression is gated;

- Review & Release submission is blocked until readiness criteria are met;

- error messages are specific and action-oriented;

- system exceptions are not exposed to users;

- warning acknowledgements are auditable where implemented;

- validation reflects lifecycle stage rather than enforcing everything upfront.

## 22. Final Locked Rule

ZCD validation must block structural defects, warn on material uncertainty and explain exactly what the user must fix.

Validation is lifecycle-specific.

Release state overrides editability.

Hard duplicate Conduits are blocked.

Possible duplicate Conduits warn.

Read-only versions cannot be edited.

Submission is blocked until Architecture, SLT Assessment and review readiness criteria are complete.

Error messages must be specific, professional and action-oriented.