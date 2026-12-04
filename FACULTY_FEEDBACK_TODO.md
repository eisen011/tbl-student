# Faculty Feedback Integration — Student Portal

**Status:** Deferred — placeholder for future build  
**Portal:** [eisen011.github.io/tbl-student](https://eisen011.github.io/tbl-student)  
**Last updated:** 2026-12-04

---

## What's Built

The student portal already has a **"Feedback from Faculty"** tab in the navigation. It renders per-thread accordion cards with the same styling as the peer feedback tab. Currently it reads from `EMBEDDED_FACULTY_REVIEWS` (an empty array) and shows "Not yet available" placeholders for each thread.

Deadline gating is already wired: faculty feedback for a given thread stays locked until that thread's deadline passes (test account sees everything).

## What Needs to Happen

### 1. Power Automate Flow — Get Faculty Feedback (Flow E)

Create a new flow that a student's portal calls on login to retrieve their faculty scores.

- **Trigger:** HTTP request (same pattern as Flow D)
- **Input:** `{ studentEmail, className }`
- **Action:** Query `TBL_Faculty_Submissions` SharePoint list filtered by `AboutEmail eq studentEmail`
- **Return:** Array of objects, one per thread reviewed:

```json
{
  "thread": "Thread 1",
  "facultyName": "Dr. Smith",
  "behaviors": 3,
  "tone": 3,
  "descriptive": 2,
  "formatting": 3,
  "qualTotal": 11,
  "feedback": "Faculty narrative feedback text...",
  "submittedAt": "2026-12-16T14:30:00Z"
}
```

### 2. Portal JS Changes

- Add `PA_GET_FACULTY_URL` constant alongside existing PA endpoints
- Create `restoreFacultyFromSharePoint()` — called after login, fetches faculty reviews via Flow E
- Populate `EMBEDDED_FACULTY_REVIEWS` (or a parallel runtime array) with the returned data
- `renderFacultyFeedbackArchive()` already handles rendering — just needs live data

### 3. SharePoint Field Mapping

The faculty portal's `TBL_Faculty_Submissions` list columns that map to student-facing display:

| SharePoint Column | Student Portal Display |
|---|---|
| `AboutName` / `AboutEmail` | Match to logged-in student |
| `Thread` | Thread grouping |
| `behaviors` | "Are specific behaviors clearly described?" |
| `tone` | "Are content and tone constructive?" |
| `descriptive` | "Is feedback descriptive rather than evaluative?" |
| `formatting` | "Are formatting requirements met?" |
| Faculty narrative field | Shown as "Faculty Observations" |

### 4. Faculty Assignment Config

Kate needs to provide faculty-to-team assignments for Class of 2030. The `config_2030.json` file currently has placeholder names (Faculty 1–6). Once real names are assigned:

- Update `config_2030.json` with actual faculty names and team assignments
- Faculty assignments may change thread to thread

### 5. Remaining Thread Deadlines

Only Thread 1's deadline is set (12/15/2026 at noon). When known, add:

- Thread 2 deadline
- Thread 3 deadline  
- Thread 4 deadline

These go in the `isThreadReleased()` function and the `LATE_CODES` config.

## Dependencies

- Faculty portal must have submitted reviews for the thread
- `TBL_Faculty_Submissions` SharePoint list must be queryable by student email
- Kate's Power Automate premium trial (expires ~March 2027) must be active

## Quick Start When Ready

Tell Claude: *"Let's wire up the faculty feedback tab in the student portal."* Everything above is the scope.
