# API Keys

The notebooks fetch live data. Six of the sources require a registered key. All six are free, and none is needed to run the test suite or to read the committed results.

## The six keys

| Variable | Source | Used by | Register at |
|---|---|---|---|
| `CENSUS_API_KEY` | U.S. Census Bureau | ACS, CBP, BDS | https://api.census.gov/data/key_signup.html |
| `FRED_API_KEY` | Federal Reserve Bank of St. Louis | FRED | https://fred.stlouisfed.org/docs/api/api_key.html |
| `BLS_API_KEY` | Bureau of Labor Statistics | LAUS, QCEW | https://data.bls.gov/registrationEngine/ |
| `BEA_API_KEY` | Bureau of Economic Analysis | ACPSA | https://apps.bea.gov/API/signup/ |
| `HUD_API_KEY` | HUD USER | Fair Market Rents, CHAS | https://www.huduser.gov/portal/dataset/fmr-api.html |
| `DATA_GOV_API_KEY` | api.data.gov | FBI Crime Data Explorer | https://api.data.gov/signup/ |

These six names are the complete set the corpus will read. They are declared as a closed set (`ALLOWED_KEYS` in `src/krl_tutorials_data/sources.py`), and a test checks that `.env.example` names exactly those six and nothing else.

## Where to put them

Not in the repository. Copy the template somewhere outside the tree and point the corpus at it:

```bash
mkdir -p ~/.config/telosyn-notebooks
cp .env.example ~/.config/telosyn-notebooks/keys.env     # fill in your keys
export KRL_SECRETS_PATH=~/.config/telosyn-notebooks/keys.env
```

A file that also holds other secrets is safe to point at: only the six names above are ever read, and anything else in the file is never opened. If a notebook needs only `CENSUS_API_KEY`, that is the only key it loads.

## What the corpus promises about your keys

Keys are never logged, echoed or written into a notebook's output. One gate scans committed output for key material; another checks that the client redacts credentials from any error it surfaces, including the query-string parameter names each publisher uses (`key` at Census, `api_key` at FRED, `UserID` at BEA, `registrationkey` at BLS). A filled-in `.env` is ignored by git.

## If a key is missing

The notebook stops at the retrieval cell with a message naming the variable it needs. It does not substitute a cached or synthetic value so that the cells below can keep running. That is the real-data rule, and it is enforced by a gate rather than by convention.
