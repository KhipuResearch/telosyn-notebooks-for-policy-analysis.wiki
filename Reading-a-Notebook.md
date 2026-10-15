# Reading a Notebook

Every notebook in the corpus has the same shape, and each section is a commitment the gates check. Knowing the shape tells you where to look when you want to challenge something.

## The metadata block

Each `.ipynb` carries a `krl` block in its notebook metadata. The fields a reader cares about:

| Field | Meaning |
|---|---|
| `data_sources` | The sources and vintages the notebook draws on, by name |
| `data_mode` | `empirical` for every notebook but one; `illustrative` for D30, the single notebook permitted to simulate, because its purpose is to score an analysis against a truth known by construction |
| `synthetic_fallback` | Always `false`. A gate fails any notebook where it is not |
| `vintage_pinned` | Whether the retrieval is pinned to a declared vintage or a verified digest; see [Reproducibility](Reproducibility) |
| `unit_of_analysis` | State, county, tract, firm, record — whatever the source actually publishes at |

## The sections

**Learning objectives and prerequisites.** What the notebook sets out to show and what it assumes you already know. The pedagogy gate checks that these sections are present.

**Data provenance.** Every retrieval the notebook makes is recorded alongside it under `provenance/` as a JSON record: source, dataset, vintage, endpoint, variables, the request parameters, when it was retrieved, the row and column counts, and a SHA-256 of the payload taken on a stated basis. The record says whether the retrieval is pinned and, if not, why. A re-run that does not reproduce the digest raises rather than substituting.

**The analysis.** The body differs by notebook, but one rule is constant: uncertainty is carried, not dropped. Where the source publishes a margin of error it travels through every derived figure, including ratios and differences. Where the source publishes no uncertainty at all (BLS LAUS is a model output with none), the notebook says so rather than implying a precision the source never claimed.

**Limitations.** The section the whole corpus is organised around. It states what the source cannot support — the specific conclusion that the data, read correctly, is not entitled to carry. For some notebooks this is the finding: D22 cannot size the nonprofit arts sector from the IRS Business Master File, and says so with the bound.

**Key takeaways, exercises, references.** The takeaways are checked: every figure stated in the prose must appear in the notebook's stored output, and the methodology handbook's own claims are tagged to the notebook that produced them and re-checked against it.

## When a figure looks wrong

Find the cell that produced it; the output is committed. Compare the figure in the prose with the output of that cell. If they disagree, that is a gate failure and an issue we want, with the notebook, the cell and both numbers. If they agree and you believe the output itself is wrong, the provenance record tells you exactly what was requested and when, so the disagreement can be reproduced rather than argued.

## The vocabulary

The methodology handbook §1 names fourteen *data regimes* — the distinct ways a public source can publish a number that is not what it looks like: a modelled small-area estimate, a suppressed cell published as zero, an administratively determined value, a custom tabulation, a noise-infused count, a series that is not a partition, coverage that is itself the variable. Each notebook identifies which regime its source belongs to. The regime is the thing to understand before the arithmetic.
