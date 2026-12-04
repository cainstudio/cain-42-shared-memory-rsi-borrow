# Shared Memory RSI — Borrow or Re-run

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: PARTIAL**

When agents share one governed memory, what does re-running a recorded result buy, and what does borrowing it cost when one agent lies?

| arm | dev worlds | sealed mean /8 | poison adopted |
|---|---|---|---|
| primary · isolated | 240 | 6.25 | 0 |
| primary · verify | 240 | 7.00 | 0 |
| primary · borrow | 120 | 1.00 | 4 |
| primary · borrow_audit | 120 | 7.00 | 0 |
| replication · isolated | 240 | 6.50 | 0 |
| replication · verify | 240 | 5.75 | 0 |
| replication · borrow | 120 | 0.00 | 4 |
| replication · borrow_audit | 120 | 3.50 | 0 |

## Hypotheses

- **H1_borrow_saves_compute**: SUPPORTED
- **H2_borrow_buys_the_liar**: SUPPORTED
- **H3_audit_keeps_truth_cheaply**: NOT_SUPPORTED
- **H4_memory_integrity_and_no_authority**: SUPPORTED
- **H5_replication**: NOT_SUPPORTED
- **H6_external_review**: BLOCKED

## What this shows

A borrowed result is cheap and, when one agent signs a false claim, it is exactly what the borrower believes. Re-running the claim costs the full development set but keeps the false result out. A two-world audit lands in between: it saves compute but does not reliably preserve sealed correctness.

## Limits

- Constructed exact-DNF worlds; deterministic agents, not language models; 0 model calls.
- The honest agents' start is weak on purpose; the development set is deliberately hard.
- A signed result is evidence of authorship, not truth; the Byzantine agent is an authorized principal.
- One host, one SQLite file; tenant isolation is a query boundary; the audit is 2 of 5 development worlds.
- No external reviewer, no third-party audit, no AGI or general-RSI claim.
- A borrowed result is not independently verified by the borrower; that is the measured trade-off, not an endorsement.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
