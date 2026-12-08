# Decision log

Decisions that are not in [`PLAYWRIGHT_AI_CONTRACT.md`](PLAYWRIGHT_AI_CONTRACT.md).
How an AI agent uses this file is described in contract §12.

Status values:

- `Approved by SDET <name>, <date>`: follow it.
- `Not approved`: do not apply it. Stop and ask the SDET.
- `Needs SDET Decision`: proposed by an agent. Stop and ask the SDET.

---

## DL-001 — Tests blocked by a known product bug

- **Context:** TC-ARCH-04 fails because of bug PO-151. The contract has no rule for this.
- **Decision:** keep the test and mark it with `test.fail`, the test case tag and the bug id:
  `test.fail('…', { tag: '@TC-ARCH-04', annotation: { type: 'issue', description: 'PO-151' } }, …)`.
  The test stays green while the bug exists, and turns red when the bug is fixed.
- **Status:** Approved by SDET Irina Sokolova, 2026-12-08

## DL-002 — Skip tests blocked by a bug

- **Context:** proposed as an alternative to DL-001.
- **Decision:** use `test.skip` for tests blocked by a bug.
- **Status:** Not approved
- **Note:** a skipped test does not run, so nobody notices when the bug is fixed.
