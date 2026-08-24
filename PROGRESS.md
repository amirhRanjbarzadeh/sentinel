=== BACKEND TRACK STATE ===
Date: 2026-08-24
Week: 0 / 40
Phase: 0 — Baseline (complete)
Current module: — (next: 1.1 Python)
Current project slice: — (next: Lab 1 tinytools)
Hours logged last week: —
 
SKILL LEDGER (evidence: /gate 0, 2026-08-24)
Python: L2         Linux: L1          Git: L2           HTTP: L2
Data modelling: L1 SQL: L1            Indexing: L1      Transactions: L0
ORM: L2            Migrations: L1     Django: L2        DRF: L2
API design: L1     Auth: L0           Testing: L2       Async: L1
Caching: L1        Queues: L1         Reliability: L1   Docker: L2
CI/CD: L1          Observability: L0  Security: L0      Performance: L0
Architecture: L1   System design: L?  Tech writing: L?  DSA: L?
Distributed: L1    Realtime: L0
 
GATES
M0 diagnostic: COMPLETE 2026-08-24 — baseline established
  Top 3 weaknesses: (1) transactions/concurrency L0
  (2) SQL + data modelling L1 — can state rules, can't apply them
  (3) authZ/IDOR unknown — highest-severity production gap
M1 foundations: —   M2 data: —   M3 apis: —
M4 distributed: —   M5 production: —   M6 certification: —
 
OPEN REMEDIATION ITEMS
- Read the .NET→Django migration code you shipped; list every decision
  you cannot justify. Those become study targets. Before Week 32 resume rewrite.
- Resume: do NOT expand the migration bullet until the above is done.
- Resume: Postgres / Celery / Redis / CI-CD / "query optimization" flagged
  as undefendable at L3. Revisit Week 32.
SPACED REPETITION QUEUE
- Generators: what a generator function returns when called (Domain 1 ❌)
- def f(x=[]) — evaluation time + __defaults__ (Domain 1 ⚠️)
- Threads + GIL: I/O vs CPU vs NumPy releasing the GIL (Domain 1 ✅, verify retention)
- Git: commit object = tree + parent + metadata (Domain 3 ❌)
- Git: why never rebase shared history (Domain 3 ❌)
- CORS + preflight (Domain 4 ❌)
- Many-to-many + junction tables (Domain 5 ❌)
- NULL in LEFT JOIN WHERE clause (Domain 5 ❌ — applied 3VL)
- "Most recent per user": window fn / DISTINCT ON (Domain 5 ❌)
- B-tree mechanism + left-prefix rule (Domain 6 ⚠️)
- What a transaction is (Domain 6 ❌)
- Django request lifecycle, all boxes, incl. reverse middleware (Domain 7 ❌)
- QuerySet laziness + evaluation triggers (Domain 7 ❌)
- select_related vs prefetch_related (Domain 7 partial)
- DRF validate() vs validate_<field>() (Domain 7 ⚠️)
- IDOR + queryset-level authZ (Domain 8 ❌)
- Password hashing: why not SHA-256 (Domain 8 ❌)
- Celery: broker + worker process model (Domain 8 ⚠️)
- Container memory limits / OOM (Domain 8 ❌)
BLOCKERS / QUESTIONS
- Linux is the thinnest foundation. Lab 2 (bare VM, no Docker) is essential,
  not optional.
- Rule established: no AI assistance in any /gate, /drill, or /spaced session.
NEXT ACTION
- Env setup + commit PROGRESS.md + write starting statement, then /lesson 1.1
=== END STATE ===