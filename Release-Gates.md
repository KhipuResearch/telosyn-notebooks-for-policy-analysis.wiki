# Release Gates

Nine gates run against every notebook in the corpus on every push. They are ordinary pytest modules under `tests/`, named `test_gate_*.py`, and `make gates` runs only them. A notebook that fails a gate is not in the corpus; there is no advisory tier and no exemption list.

| Gate file | What its tests enforce |
|---|---|
| `test_gate_pedagogy.py` | The teaching contract: the artifact class is declared in the `krl` metadata block, and the required sections (objectives, prerequisites, provenance, limitations, takeaways) are present |
| `test_gate_executable.py` | Every code cell compiles, and no code is parked in a markdown cell where it would read as run without running |
| `test_gate_security.py` | No key material in committed outputs; no absolute developer paths; no code path that bypasses the licence posture |
| `test_gate_no_synthetic.py` | No metric is derived from a random generator; no randomness on the analysis path; no hard-coded metric inside an exception handler (the pattern by which a failed retrieval quietly becomes a plausible number); no bare `except` |
| `test_gate_statistical.py` | The target variable is named and validated, never selected by column position; preprocessing is not fitted before the train/test split |
| `test_gate_claims.py` | No hard-coded performance claim in the prose; categorical assertions ("the rate fell", "the top decile is …") are computed, not typed; and the gate's own detectors are themselves tested against a planted violation so they cannot pass silently |
| `test_gate_evidence.py` | Every code cell carries an execution count; the counts form a single ordered run (no cell executed out of sequence or twice); a notebook that reports results stores some output |
| `test_gate_vintage.py` | The vintage flag is present; `false` or not-applicable carries a justification that reaches the reader; a digest claim is backed by an actual pin in the notebook; a notebook calling an unpinnable source does not claim otherwise; the handbook's list and the notebooks' flags agree |
| `test_gate_license_consistency.py` | One licence, declared once; no file declares a licence the project does not; no surface offers contributors an open licence; no document grants a permission the LICENSE withholds; the LICENSE states that visibility is not a grant |

## Why they exist

Each gate was written because a notebook was found that read as authoritative while being wrong in a way a reader could not see. The methodology handbook's self-audit (§11) records the defects that motivated them — 37 at last count — what each one was, what caught it, and what changed. Several were caught only because a check was written and then deliberately attacked, which is why the claims gate carries tests of its own detectors.

## What the gates do not do

They do not run the notebooks. The suite is offline and needs no keys; it reads the committed `.ipynb` files, their outputs and their provenance records. Re-executing a notebook against its live source is a separate act (`make verify-provenance`, with your own keys), and [Reproducibility](Reproducibility) says what that does and does not promise.

They also do not certify that a source is right. A gate can confirm that a notebook reports what it computed and computed what its provenance says it retrieved. Whether the publisher's number means what a reader assumes is the subject of the notebooks themselves.

## If you think a gate is wrong

Open an issue naming the gate, the test and the notebook. A gate that fails a correct notebook is a defect in the gate, and it goes in the self-audit like any other.
