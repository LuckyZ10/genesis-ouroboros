# Evolution rules in DS Bot — practice evidence

Each rule in `SKILL.md` → "Evolution rules in DS Bot" was learned the hard way by a self-evolving DS Bot team (December 2026). This page records the local commits that introduced and enforced it. Hashes point into the team's private repository; no paths, no data.

| Rule | Local commits | Effect in one sentence |
|---|---|---|
| Design first | `b3fe782` constitution rule; `2a48a83` five-station review (50 remarks) synthesized into design v0.2; `6917d10` implementation deviations written back | Every template, contract and station since has a reviewed design before code, and deviations flow back into the design instead of drifting. |
| Holdout isolation | `93faebb` contract gains an optional holdout check; `b6dcbaa` holdout check plus a private hand-derived set; `243fdff` private set maintenance (details never published) | A tampered value that passes the schema is caught by replay / baseline / holdout; a mapping change that breaks the holdout is stopped, not patched. |
| Knowledge gap ticket | `4a38f13` constitution: read-only knowledge base and the gap-ticket rule; `5ae8d91` knowledge hints snapshotted with their sources, never auto-mapped | Stations finish their task with labelled web sources while the base owner fills the gap; consumers never write into the base. |
| Lessons vs memory | `56edbe5`, `a482f1b`, `6da1bf2` lessons appended to the owning station's `lessons.md` with evidence; the constitution stayed unchanged | Distillation lands in the station whose behavior changes; the constitution never accumulates details. |

How to use: cite the rule, not the hash. The hashes only prove the rule was practiced.
