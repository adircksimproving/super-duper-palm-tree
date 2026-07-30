# Feature Parity — User Story Generation Reference Guide

> **Purpose:** This document is a reference for AI agents when generating User Stories for a feature parity or modernization initiative. Given a parent Feature (including its title, tags, and acceptance criteria), use this guide to produce a correctly structured, correctly named, and correctly scoped set of child User Stories for frontend and backend developers.
>
> **Scope:** This guide applies exclusively to the in-scope areas confirmed for this project. Do not generate User Stories for functionality outside those areas.
>
> **Project setup:** Before using this guide, complete the `[PROJECT]` placeholders in Sections 2 and 3 to reflect your project's naming conventions and verticals.

---

## 1. Source of Truth

The sources available for this project are established during the onboarding interview in `README.md` Section 5. Apply only the rules that correspond to what was confirmed.

**If a legacy codebase is available:** Use it as the primary source of truth for User Story requirements. Only write stories based on active, production code — not commented-out, dead, or non-production paths. Do not modify the codebase; it is reference only.

**If no legacy codebase is available:** Work from the approved parent Feature's acceptance criteria, the PM artifact, or design files confirmed in the onboarding interview. The parent Feature's AC is always the proximate source of truth for stories regardless of what other sources exist.

User Stories must never introduce AC that is not grounded in either the parent Feature or the confirmed project source of truth.

---

## 2. Backlog Context

### Work Item Hierarchy
```
Theme
 └── Epic          (business capability / vertical)
      └── Feature  (UI component or functional area, scoped to a single view)
           └── User Story  (single implementable unit of work for one discipline)
                └── Task    (optional developer sub-task)
```

User Stories always live under a Feature. They are never created without a parent Feature. The Feature's acceptance criteria are the authoritative source for what User Stories must cover.

### Active Epics (Verticals)

> **Project setup:** Replace this table with your project's actual epics and verticals.

| Epic | Vertical Key | Status | Notes |
|------|-------------|--------|-------|
| `[project].[domain].[vertical1]` | `[vertical1]` | New | Primary target |
| `[project].[domain].[vertical2]` | `[vertical2]` | Active | Reference implementation — use resolved stories as style models |
| `[project].[domain].[vertical3]` | `[vertical3]` | Active | Secondary vertical |

---

## 3. Feature Naming Convention (Required Context for Story Titles)

Feature titles use a strict dot-separated camelCase path:

```
[project].[domain].[vertical].[view].[component][.[subComponent][.[detail]]]
```

When writing User Story titles, the Feature path is translated into a human-readable breadcrumb using Title Case and hyphens as separators (see Section 6). Parse the Feature title to construct this breadcrumb correctly.

### Segment-to-Label Translation

> **Project setup:** Populate this table with the segment-to-label mappings for your project's views, components, and sub-components. The examples below show the pattern to follow.

| Feature Segment | Human-Readable Label |
|----------------|---------------------|
| `[view]` | `[View Label]` |
| `[component]` | `[Component Label]` |
| `[subComponent]` | `[Sub Component Label]` |

**General rules:**
- Split camelCase segments at word boundaries: `cartView` → `Cart View`, `orderSummary` → `Order Summary`.
- Capitalize acronyms in labels: `EDD` → `EDD`, `API` → `API`, `FSA` → `FSA`.
- Vertical keys translate to Title Case: `standard` → `Standard`, `digital` → `Digital`.

---

## 4. User Story Types

Every Feature produces User Stories across four types. The number of stories per type is not fixed — generate as many stories per type as the work genuinely requires. Use the Fibonacci sequence for story point sizing, where **1 story point = 1 normal day of work** (1, 2, 3, 5, 8, 13...). No single story should exceed 8 points; split rather than oversize. Aim for stories completable and demonstrable within a single sprint.

Do not omit a story type unless a specific exception rule in Section 5 applies.

### Type 1: UI Development
**Owner:** Frontend developer
**Purpose:** Implement the visual component, apply UX designs, wire up state management, and handle all user interactions. Do not author accessibility or analytics acceptance criteria.

**Title format:**
```
UI Development - <Vertical Label> - <View Label> - <Component Label(s)>
```

**Tags:** `Frontend`

---

### Type 2: API Integration
**Owner:** Frontend developer
**Purpose:** Wire the UI component to the backend API. Covers service calls from the frontend layer, request/response handling, error states, and data mapping between the API contract and the UI component.

**Title format:**
```
API Integration - UI and Backend - <Vertical Label> - <View Label> - <Component Label(s)>
```

**Tags:** `Frontend`

---

### Type 3: Backend
**Owner:** Backend developer
**Purpose:** Implement or extend the server-side endpoint(s) the feature depends on. Covers business logic, data access, API contract adherence, and error handling at the service layer.

**Title format:**
```
Backend - <Vertical Label> - <View Label> - <Component Label(s)>
```

**Tags:** `Backend`

---

### Type 4: QA
**Owner:** QA engineer
**Purpose:** Execute functional test cases against the implemented component in a staging environment. This is test *execution* only — test plan authoring is not a separate story.

**Title format:**
```
QA - Functional Component Test Execution - <Vertical Label> - <View Label> - <Component Label(s)>
```

**Tags:** `QA`

---

## 5. Exception Rules

### "No dev / QA only" Features
If the parent Feature is tagged `No dev` or `QA only`, generate **only the QA story**. Do not create UI Development, API Integration, or Backend stories.

### "As-is; no changes" Features
If the Feature is tagged both `As-is` and `no changes`, generate the QA story and the UI Development story only. No backend work is expected for a pure port with no behaviour change.

### Features tagged "Needs UX"
Generate all four stories but add a note in the UI Development story description: *"UX designs are outstanding. Do not begin implementation until designs are approved and linked to this story."*

---

## 6. Title Construction — Step by Step

Given a Feature title, follow these steps:

1. Split the dot-separated path into segments.
2. Drop the fixed prefix segments (project, domain constants — typically the first 3 segments).
3. The next segment is the **vertical** — translate to label.
4. The next segment is the **view** — translate to label.
5. All remaining segments are **component labels** — translate each and join with ` - `.
6. Assemble the full breadcrumb: `<Vertical> - <View> - <Component> [- <SubComponent> ...]`
7. Prepend the story-type prefix.

**Example:**

Feature: `journey.cart.standard.cartView.orderSummary.promoCode`

Segments after stripping prefix: `standard` / `cartView` / `orderSummary` / `promoCode`

Breadcrumb: `Standard - Cart View - Order Summary - Promo Code`

Resulting titles:
- `UI Development - Standard - Cart View - Order Summary - Promo Code`
- `API Integration - UI and Backend - Standard - Cart View - Order Summary - Promo Code`
- `Backend - Standard - Cart View - Order Summary - Promo Code`
- `QA - Functional Component Test Execution - Standard - Cart View - Order Summary - Promo Code`

---

## 7. Acceptance Criteria — Format Rules

### Source of Truth
The parent Feature's acceptance criteria are the **sole source** for User Story AC. Read the Feature's AC in full before writing any story. Do not invent AC that is not grounded in the Feature.

### AC Format — Mandatory
Every AC item is written as a numbered line starting with `AC` followed by its number. Sub-criteria use decimal notation:

```
AC 1: <top-level acceptance criterion>
AC 1.1: <sub-criterion of AC 1>
AC 1.1.1: <further sub-criterion of AC 1.1>
AC 2: <next top-level criterion>
AC 2.1: <sub-criterion of AC 2>
```

Each AC line is a single, clear, testable statement in plain prose. Do not use Given/When/Then, bullet points, tables, or free-form paragraphs.

### AC Distribution by Story Type

**UI Development story AC** covers:
- Correct rendering of the component (structure, layout, visual states)
- All interactive behaviours (clicks, inputs, toggles, transitions)
- Loading, empty, and error display states visible to the user
- Responsive behaviour at mobile and desktop breakpoints

> Do not write accessibility or analytics acceptance criteria in any story type. Both remain engineering responsibilities tracked outside AC.

**API Integration story AC** covers:
- Correct API endpoint called with the right request payload
- UI component correctly reflects data returned in the success response
- UI component correctly handles and displays API error responses
- Loading state displayed while the request is in flight
- Retry or fallback behaviour if specified

**Backend story AC** covers:
- Endpoint exists and returns the correct response contract
- Business logic rules enforced server-side (validation, limits, eligibility)
- Correct HTTP status codes returned for success and error cases
- Data integrity and persistence where applicable

**QA story AC** covers:
- End-to-end functional scenarios that validate the Feature works as specified from the user's perspective
- Cross-browser / cross-device scenarios if specified
- Regression checks on sibling components in the same view
- QA AC mirrors the Feature-level AC items directly, phrased as verification steps

### AC Granularity Rule
User Story AC must be **more specific and implementation-focused** than the parent Feature AC. A Feature-level AC item becomes multiple story-level AC items split across story types, each scoped to one observable detail.

---

## 8. Story Description Template

Every User Story description follows this structure:

```
**Parent Feature:** <Feature dot-path title>

**Story Type:** <UI Development | API Integration | Backend | QA>

**Overview:**
<1–2 sentences describing what this story delivers and why it matters in the context of the Feature.>

**Acceptance Criteria:**
AC 1: <top-level criterion>
AC 1.1: <sub-criterion if needed>
AC 2: <next criterion>
[...continue as needed]

**Definition of Done:**
- [ ] AC items verified by the assignee before moving to QA
- [ ] Unit tests written and passing (UI Dev and Backend stories)
- [ ] No console errors or warnings introduced
- [ ] Design requirements are met (if applicable)
- [ ] Translations wired if parent Feature is tagged `Needs Translations`
- [ ] QA sign-off in staging environment
- [ ] No regressions on sibling components confirmed
```

---

## 9. Quick Reference Checklist

Before submitting generated User Stories, verify:

- [ ] Each title matches the correct type prefix and the correct human-readable breadcrumb derived from the Feature path
- [ ] Stories are sized using the Fibonacci sequence (1 point = 1 day); no story exceeds 8 points
- [ ] Large work areas are split into multiple stories of the same type rather than one oversized story
- [ ] UI Development and API Integration stories are tagged `Frontend`
- [ ] Backend story is tagged `Backend`
- [ ] QA story is tagged `QA`
- [ ] All AC items use `AC 1`, `AC 1.1`, `AC 1.1.1` numbering — no Given/When/Then, no bullets, no tables
- [ ] AC items are more granular than the parent Feature's AC
- [ ] AC is distributed correctly across story types per Section 7
- [ ] "Needs UX" note added to UI Development description if Feature is tagged `Needs UX`
- [ ] Definition of Done checklist is included in every story

---

## 10. Saving Newly Created User Stories

When a new User Story `.md` file has been created, save it automatically — you do not need to wait for explicit user approval to write the file. Save it directly inside the parent Feature's folder (see feature guide Section 11 for where parent Feature folders live) as a sibling of the Feature file — do not create a subfolder for it.

- **Naming convention for the file:** `<feature-folder-name>--<story-type>.md`, where `<story-type>` is one of `ui-development`, `api-integration`, `backend`, or `qa` (e.g., `order-summary-promo-code--ui-development.md`).
- **After saving:** Surface the file so the human can review and refine it. The saved file is a draft, not a finished work item.
- **Do not overwrite** an existing User Story file. If a file with the same name already exists (e.g., a second UI Development story is genuinely needed), append a distinguishing suffix (e.g., `--ui-development-2.md`) rather than overwriting.
