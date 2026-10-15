# Reproducibility

"Can I reproduce this?" is two questions, and they have different answers. The repository's own statement, `docs/reproducibility.md`, is the authority; this page is the short form.

## Can I see the results without running anything?

Yes, completely. Every notebook is committed with its output. A gate checks that every figure in a notebook's prose appears in that notebook's stored output, so what you read on GitHub is what the code produced.

## Can I re-run it and get the same numbers?

Mostly, and the exceptions are listed rather than hidden.

What is held fixed: the code is deterministic (every use of randomness is seeded; there is no unseeded `np.random` in the corpus); every retrieval is pinned by a SHA-256 digest recorded in its provenance record; and replay was measured rather than assumed. `scripts/verify_provenance_reproducibility.py` replays every record. At last measurement, 35 of 40 retrievals replayed byte-for-byte, one is pinned to a local file, four are not replayable, and none differed.

What a re-run cannot promise:

| Case | What happens |
|---|---|
| A publisher that serves no prior vintage (BLS, QCEW, CBP, CHAS, BDS, BEA regional, FBI CDE, TRI, the IRS BMF, Socrata endpoints) | You get today's values, and the digest pin raises instead of passing silently |
| The two Zillow files used by D27 | The notebook stops until you supply them; they are not committed because Zillow overwrites in place and redistribution is not ours to grant. `data/zillow/2026-08/SOURCES.md` says where to get them |
| Four of forty retrievals | Not replayable: endpoint or parameter semantics changed after retrieval. The verifier lists them by name |
| Credentialed sources | You need your own keys; see [API Keys](API-Keys) |

## The vintage policy

Methodology handbook §5. Each notebook records whether a re-run returns the same numbers and why: the publisher serves prior vintages, or it does not and the retrieval is pinned to a verified digest so that a change raises, or neither, with the reason stated. A notebook that must pin and does not is a defect, and the vintage gate fails it.

## The design choice behind all of this

Stop loudly rather than continue quietly. A retrieval that cannot reproduce its digest raises. A missing key stops the notebook. A value outside its declared plausible range stops the notebook. Nothing substitutes, estimates or falls back so that the cells below can keep running. That is a deliberate trade: fewer notebooks that run unattended, in exchange for none that run wrong.

## Verifying it yourself

```bash
make test               # the suite
make gates              # the nine release gates only
make verify-provenance  # replay every provenance record against its digest (needs your keys)
make readmes            # regenerate the derived READMEs and check nothing drifted
```
