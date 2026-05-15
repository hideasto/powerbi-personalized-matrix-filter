# Power BI — personalized dual-matrix filtering with DAX

A DAX pattern for showing each logged-in user their own data in one matrix, while a second matrix on the same page stays unfiltered for comparison — without Row-Level Security (RLS).

> I built this to solve a specific problem at my institution and it has been running in production. I'm not a Power BI expert — if you see improvements, open an issue.

---

## The problem

Each faculty member or counselor needs to see their own data alongside college-wide or department data for comparison. Standard RLS cannot do this — it filters at the model level, applying the same restriction to every visual on the page equally.

---

## What this builds

```
┌─────────────────────────────┐    ┌─────────────────────────────┐
│  TOP MATRIX                 │    │  BOTTOM MATRIX              │
│  Filtered by FacultyFilter  │    │  No user filter applied     │
│  → Shows only this user's   │    │  → Shows department or      │
│    courses and students      │    │    college-wide data        │
└─────────────────────────────┘    └─────────────────────────────┘
```

A faculty member sees their own data in the top matrix and uses the bottom matrix as a benchmark. The bottom matrix requires no special measure — leaving it unfiltered is intentional and is exactly what makes this pattern useful.

---

## Screenshots

**Panel view — faculty member logged in:**

![Dashboard mockup showing dual-matrix layout](screenshot.png)

*Bugs Bunny is a fictional instructor. All data is fabricated for illustration.*

---

## Requirements

- Power BI Desktop and Power BI Service (published report)
- Users must log in with a Microsoft work account — `USERPRINCIPALNAME()` returns the correct email only in Power BI Service, not in Desktop preview
- One Excel permission file stored in a shared folder:

**Faculty permission list** (`1 Faculty Permission List.xlsx`):

| Name | Email | isAdmin |
|------|-------|---------|
| Bugs Bunny | bbunny@college.edu | 0 |
| Daffy Duck | dduck@college.edu | 1 |

Updating access requires only editing this Excel file — no need to republish the report.

---

## Setup

1. Connect your Excel faculty permission list to your Power BI model
2. Create the three measures in `measures.dax`
3. Add a Faculty Name slicer to the page, fed by the Name column from the permission list
4. Apply `FacultyFilter` to the slicer's visual-level filters pane, set condition to `is 1`
5. Add a Card visual and assign `SelectYourNameMessage` as its field
6. Publish to Power BI Service

---

## The measures

### `CurrentUserEmail`
The foundation for all other measures. Always reference this instead of calling `USERPRINCIPALNAME()` directly in other measures.

```dax
CurrentUserEmail = 
VAR user = USERPRINCIPALNAME()
RETURN
IF(ISBLANK(user), "Unknown", user)
```

---

### `FacultyFilter`
Apply to the Faculty Name slicer via the visual-level filters pane, set to `is 1`. Admins see all names; regular faculty see only their own name; unrecognized users see nothing.

```dax
FacultyFilter = 
VAR currentUserEmail = [CurrentUserEmail]
VAR isAdmin = 
    LOOKUPVALUE(
        '1 Faculty Permission List'[isAdmin],
        '1 Faculty Permission List'[Email], currentUserEmail,
        0
    )
RETURN
IF(
    isAdmin = 1,
    1,
    IF(
        CONTAINS(
            '1 Faculty Permission List',
            '1 Faculty Permission List'[Email], currentUserEmail
        ),
        1,
        0
    )
)
```

---

### `SelectYourNameMessage`
Place on a Card visual. Guides the user on what to do when they first open the dashboard. Disappears once the slicer is filtered.

```dax
SelectYourNameMessage = 
VAR CurrentEmail = [CurrentUserEmail]
VAR CurrentName =
    LOOKUPVALUE(
        '1 Faculty Permission List'[Name],
        '1 Faculty Permission List'[Email], CurrentEmail
    )
VAR IsAdmin =
    LOOKUPVALUE(
        '1 Faculty Permission List'[isAdmin],
        '1 Faculty Permission List'[Email], CurrentEmail,
        0
    ) = 1
RETURN
IF(
    ISFILTERED('1 Faculty Permission List'[Name]),
    "",
    IF(
        IsAdmin,
        "*NOTE: You are currently in the ADMIN view",
        IF(
            ISBLANK(CurrentName),
            "*NOTE: Your account is not registered. Contact your administrator.",
            "*NOTE: Hello " & CurrentName & ", please unselect 'ALL' and reselect your name in the slicer to view your data."
        )
    )
)
```

---

## Permission list schema

| Column | Type | Notes |
|--------|------|-------|
| Name | Text | Display name, used in slicer and welcome message |
| Email | Text | Must match Microsoft work account email exactly |
| isAdmin | Number | 1 = admin sees all data, 0 = sees own data only |

---

## Why not just use RLS?

RLS filters at the model level — it applies equally to every visual on the page. That makes it impossible to show a user their own data in one matrix while simultaneously showing unfiltered aggregate data in another matrix on the same page. This DAX pattern solves exactly that problem.

| | Standard RLS | This pattern |
|---|---|---|
| Filters at model level | ✅ | ❌ |
| True data security | ✅ | ❌ |
| One visual filtered, another not | ❌ | ✅ |
| Admin override without republishing | ❌ | ✅ |
| Non-technical staff can manage roster | ❌ | ✅ |

---

## Important limitation

> **This is a UX-level personalization pattern, not a security control.**

This pattern assumes users access data only through the published Power BI report. A user with Power BI Desktop and workspace access could connect directly to the dataset and bypass this filtering. For use cases where that is acceptable, this pattern works well. For sensitive data requiring true security, use RLS.
