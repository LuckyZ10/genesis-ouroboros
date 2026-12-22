# Method: the "teach once" page pattern

A pattern for resolving uncertain configuration items in a single pass with a domain expert. Instead of making an expert fill an entire table, the system does the first pass and asks only about what it cannot decide.

1. **The system pre-fills first.** Values come from dictionaries, conventions, and previously applied decisions; every item that still has a suggestion is pre-filled with its default.
2. **Only uncertain items are flagged.** Rows whose value is empty, or whose status is not "confirmed", are highlighted; everything already confirmed stays out of sight. A "show all" toggle is kept.
3. **One-click acceptance.** An "accept all" button adopts every pre-filled default in one submission; per-row submission is kept as well. The pre-filled set and the accepted set are the same set (prefill = adoption), locked by a test that compares the two.
4. **Empty state comes first.** The target state — nothing uncertain left — arrives before the user finishes; the page renders an explicit empty state (no table, an explanatory caption, remaining controls as usual), locked by an "all-confirmed repo" fixture.
5. **Decisions are append-only.** Submissions are written as timestamped record files and are never overwritten or deleted; the consumer picks which record to apply.
6. **The source of truth changes only through a reviewed PR.** The page never edits the source of truth directly; accepted records become a PR, and a status change happens at merge time.
7. **A redaction gate on submission.** Records are scanned field by field: relative paths only; drive letters, private-network addresses, token shapes, and holdout references are rejected; error messages state the type only and never echo the matched content.

Evidence: implemented and independently reviewed inside a self-evolving agent team (design v0.1 -> v0.2 -> empty-state fix; private-repo commits `6b016fa`, `678c196`, `f49abeb`).
