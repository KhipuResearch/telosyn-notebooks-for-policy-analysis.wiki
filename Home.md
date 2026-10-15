# Telosyn Notebooks for Policy Analysis

A reproducible portfolio of public-data case studies in Python. For each of eighteen U.S. federal and institutional sources: what it measures, what it withholds, and the specific conclusion it cannot carry.

This wiki is a reader's guide. It does not restate the repository; it tells you where in the repository each answer lives, and it is kept short on purpose so that it cannot drift far from the code. Where a number appears here it is the README's number as of 15 October 2026, and the README is the one that is gate-checked.

## Pages

| Page | Read it when |
|---|---|
| [Getting Started](Getting-Started) | You want the tests passing and a notebook open |
| [API Keys](API-Keys) | You want to re-run a notebook against the live source |
| [Reading a Notebook](Reading-a-Notebook) | You want to know what each section of a notebook is committing to |
| [Reproducibility](Reproducibility) | You want to know what a re-run does and does not reproduce |
| [Release Gates](Release-Gates) | You want to know what the suite checks before a notebook is allowed to exist |
| [FAQ](FAQ) | You have a question another reader has probably had |
| [Licensing and Marks](Licensing-and-Marks) | You want to know what you may do with this |

## The repository in one table

| Path | What it is |
|---|---|
| `projects/` | Eight numbered projects; each notebook sits with its provenance records and each project has a generated README |
| `src/krl_tutorials_data/` | Fail-closed clients for each source, with provenance, uncertainty, bracket and tabulation helpers |
| `data/` | Provenance documentation and the two HUD schedules the API does not serve |
| `docs/` | The methodology handbook, reproducibility statement, project index, source map, migration record and the audit of record |
| `tests/` | The suite, including the nine release gates that run against every notebook |
| `scripts/` | Verification and generation tools |
| `DECISIONS/` | Architecture decision records |

## Where to ask

Questions about reasoning or method go in [Discussions](../discussions). Something that is wrong — a figure that does not match its output, a digest that no longer replays, a broken link — goes in [Issues](../issues), with the notebook and cell named. Security problems go to contact@telosyn.co, never to a public issue.

---

© 2026 Deloatch, Williams, Faison & Parker, LLLP. All rights reserved. Property of Deloatch, Williams, Faison & Parker, LLLP; exclusively licensed to Telosyn, Inc. Khipu℠ is a service mark of Telosyn, Inc.
