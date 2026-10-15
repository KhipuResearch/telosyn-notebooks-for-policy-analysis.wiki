# Getting Started

Two levels of engagement, and you choose how far to go.

## Level 1 — read the results

You need nothing. Every notebook is committed with its output, and a release gate checks that every figure in a notebook's prose appears in that notebook's stored output. Open any `.ipynb` under `projects/` on GitHub and the evidence is in the file. No keys, no environment, no install.

The project index at `docs/project-index.md` lists every notebook with its thesis. Each project folder has a README generated from its notebooks that says, per notebook, what it shows, which sources it draws on and where it stops.

## Level 2 — run the suite and open a notebook

Python 3.11 or 3.12.

```bash
git clone https://github.com/KhipuResearch/telosyn-notebooks-for-policy-analysis.git
cd telosyn-notebooks-for-policy-analysis
pip install -e '.[notebooks,test]'
pytest tests/          # 1,500+ tests; no network, no keys
jupyter lab projects/
```

`make setup` does the install and registers a kernel. `make check` runs what CI runs: the suite plus a check that the generated READMEs have not drifted from the notebooks.

The suite passes with no network and no credentials; that is deliberate, and it is what CI verifies on every push. Re-executing a notebook end to end is different: the notebooks fetch live data, and the credentialed sources need your own keys. See [API Keys](API-Keys).

## What the extras are

| Extra | Supplies |
|---|---|
| `notebooks` | JupyterLab, matplotlib, statsmodels, scikit-learn — what the notebooks import beyond the package |
| `test` | pytest, pytest-cov, nbval, pyyaml |
| `dev` | the above plus formatting and lint tools |
| `connectors` | the optional Telosyn connector package; nothing in this repository requires it |

The package itself (`src/krl_tutorials_data`) depends only on numpy, pandas, scipy, requests and openpyxl. A test checks that every runtime dependency is actually imported and that nothing imported is undeclared, so the list above is the list.

## Make targets

```
make setup              install the package, a kernel, and the test tools
make test               the full suite; no network, no keys
make gates              the nine release gates only
make verify-provenance  replay every provenance record against its digest (needs your keys)
make readmes            regenerate the derived READMEs and confirm nothing drifted
make check              what CI runs
make lint               format and lint the package and scripts
```
