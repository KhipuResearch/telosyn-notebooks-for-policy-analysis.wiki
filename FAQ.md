# FAQ

**Is this open source?**
No. The repository is publicly visible so the work can be read, cited and checked. The licence is proprietary: the Software is the property of Deloatch, Williams, Faison & Parker, LLLP, licensed exclusively to Telosyn, Inc., and visibility grants nothing. See [Licensing and Marks](Licensing-and-Marks).

**Can I use a notebook in my own work?**
You can read it, cite it, and reproduce its reasoning with your own code against the same public sources — the sources are public and the methods are described in full. You cannot copy, modify or redistribute the notebooks or the package. For any other arrangement, write to contact@telosyn.co.

**Do I need API keys to run the tests?**
No. The suite is offline. Keys are needed only to re-execute a notebook against its live source; see [API Keys](API-Keys). All six are free.

**Why did the notebook stop instead of continuing?**
Because something it needed was missing or wrong — a key, a reachable endpoint, a digest that matched, a value inside its declared plausible range — and the corpus rule is to stop loudly rather than continue quietly. The message at the stopping cell says which. There is no synthetic fallback anywhere, by design and by gate.

**I re-ran a notebook and got different numbers. Is it broken?**
Possibly not. Some publishers serve only the current release, so a re-run returns today's values and the digest pin raises to tell you so. [Reproducibility](Reproducibility) lists which sources behave this way. If the digest matched and the prose still disagrees with the output, that is a defect; open an issue with the notebook, the cell and both numbers.

**What is `krl_tutorials_data`? I thought this was Telosyn.**
It is the package name, and it predates the current repository name. It is a stable import path that the notebooks and tests depend on, and renaming it would be churn without benefit. The package is self-contained and requires nothing private.

**What does "fail-closed" mean here?**
That a client which cannot establish what it needs — a credential, a response, a digest, a plausible value — raises rather than returning something that looks like data. The opposite design, where a client returns an empty frame or a cached guess so that downstream cells keep running, is how a retrieval failure becomes a published number.

**What is a "data regime"?**
The methodology handbook's term for a distinct way a public source publishes a number that is not what it looks like: a modelled estimate, a suppressed cell, an administratively set value, a custom tabulation, a noise-infused count. §1 of the handbook names fourteen. Each notebook says which regime its source belongs to.

**Is D30 synthetic?**
Yes, and it is the only one. D30 exists to score an analysis against a truth known by construction, which requires a simulated truth. It is marked `data_mode: illustrative`, its generator is seeded, and the no-synthetic gate excludes it by name rather than by pattern so that nothing else can slip through under the same label.

**Why are there two HUD files in `data/`?**
Because the HUD API does not serve them. They are the only committed data in the repository, and `data/README.md` records their provenance.

**Where are the Zillow files?**
Not committed. Zillow overwrites them in place and redistribution is not ours to grant. `data/zillow/2026-08/SOURCES.md` says where to get them and the notebook (D27) stops until you do.

**Can I contribute?**
Issues and Discussions, yes. Code, not at present; `CONTRIBUTING.md` explains why.

**Who maintains this?**
Telosyn, Inc. It is the methods foundation behind Khipu, our analyst workspace for socioeconomic planning and public policy. Contact: contact@telosyn.co.
