# Test cases — PO-142 Archive a project

Source of truth: the Acceptance Criteria in
[`docs/requirements/PO-142-archive-project.md`](../requirements/PO-142-archive-project.md).
Autotests: [`ui/specs/projects.details.spec.ts`](../../ui/specs/projects.details.spec.ts),
linked by tag. Run them all with `npx playwright test --grep @PO-142`.

## Traceability

| Test case | AC | Autotest tag | Result |
|---|---|---|---|
| TC-ARCH-01 | AC-1 | `@TC-ARCH-01` | ✅ Pass |
| TC-ARCH-02 | AC-2, AC-3 | `@TC-ARCH-02` | ✅ Pass |
| TC-ARCH-03 | AC-4 | `@TC-ARCH-03` | ✅ Pass |
| TC-ARCH-04 | AC-4 | `@TC-ARCH-04` | ❌ Fail: bug [PO-151](../bugs/PO-151-draft-project-can-be-archived.md) (`test.fail`) |
| TC-ARCH-05 | AC-5 | `@TC-ARCH-05` | ✅ Pass |

## TC-ARCH-01 — Details overlay shows the project

- **Covers:** AC-1
- **Precondition:** an Active project exists.
- **Steps:** open Projects → click the project row.
- **Expected:** the overlay shows the project's Name, Owner and Status; Archive is enabled;
  the list is still visible behind the overlay.

## TC-ARCH-02 — Archive an Active project

- **Covers:** AC-2, AC-3
- **Precondition:** an Active project exists.
- **Steps:** open the project → click **Archive**.
- **Expected:** the overlay closes; the Projects list is shown; the project's row shows
  **Archived**; the saved status is **Archived**.

## TC-ARCH-03 — Archive is disabled for an Archived project

- **Covers:** AC-4
- **Precondition:** seed project "Demo Project 3" (Archived).
- **Steps:** open the project.
- **Expected:** Status is **Archived**; Archive is **disabled**.

## TC-ARCH-04 — Archive is disabled for a Draft project

- **Covers:** AC-4
- **Precondition:** seed project "Demo Project 2" (Draft).
- **Steps:** open the project.
- **Expected:** Status is **Draft**; Archive is **disabled**.
- **Actual:** Archive is enabled → bug **PO-151**.

## TC-ARCH-05 — Close returns to the list

- **Covers:** AC-5
- **Precondition:** seed project "Demo Project 1".
- **Steps:** open the project → click **Close (×)**.
- **Expected:** the overlay closes and the Projects list is shown.
