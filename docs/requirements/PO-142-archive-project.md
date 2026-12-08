# PO-142 — Archive a project from Project Details

| Field | Value |
|---|---|
| Type | Story |
| Status | Ready for QA |
| Reporter | Product Manager |
| Component | Projects |
| Test cases | [`docs/test-cases/PO-142-archive-project.md`](../test-cases/PO-142-archive-project.md) |

## Story

As a **project admin**, I want to **archive a finished project** from its details view,
so that the projects list shows which work is still live.

## Business context

Archived projects are kept for audit and reporting. Only projects that actually ran
(**Active**) can be archived. A **Draft** project never started: it should be activated or
deleted, not archived.

## Acceptance Criteria

- **AC-1.** Clicking a project in the Projects list opens the **Project Details** overlay
  with the project's **Name**, **Owner** and **Status**. The list stays visible behind it.
- **AC-2.** Clicking **Archive** on an **Active** project closes the overlay, returns the
  user to the Projects list, and the list shows the project as **Archived**.
- **AC-3.** The **Archived** status is saved: it is still there after the page reloads.
- **AC-4.** **Archive** is available **only for Active projects**. For **Draft** and
  **Archived** projects the Archive button is disabled.
- **AC-5.** Clicking **Close (×)** returns the user to the Projects list without any change.

## Out of scope

Unarchiving and deleting projects.
