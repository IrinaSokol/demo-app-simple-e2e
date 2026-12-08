# PO-151 — Draft project can be archived

| Field | Value |
|---|---|
| Type | Bug |
| Status | Open |
| Breaks | PO-142 **AC-4** |
| Found by | TC-ARCH-04 (`@TC-ARCH-04`) |

**Steps:** Projects → open "Demo Project 2" (status **Draft**).

**Expected (AC-4):** the Archive button is disabled.

**Actual:** the Archive button is enabled, and clicking it archives the Draft project.

**Autotest:** marked `test.fail` with annotation `issue: PO-151`. When the bug is fixed the
test starts failing with "expected to fail, but passed": then change `test.fail` back to `test`.
