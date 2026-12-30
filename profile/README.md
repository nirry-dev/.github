<h1 align="center">Nirry Labs</h1>

<p align="center"><em>Independent, local-first AI research — matched-budget studies, open verification tools, and living worlds.</em></p>

<p align="center">
  <a href="https://nirry.net"><strong>nirry.net</strong></a>
  &nbsp;·&nbsp;
  <a href="https://nirry.net/research/">Research</a>
  &nbsp;·&nbsp;
  <a href="https://nirry.net/research/playable-preview/">Playable Preview</a>
  &nbsp;·&nbsp;
  <a href="https://nirry.net/test-kit/">Test Kit</a>
  &nbsp;·&nbsp;
  <a href="https://nirry.net/journey/">Journey</a>
  &nbsp;·&nbsp;
  <a href="https://zenodo.org/communities/nirry-labs">Zenodo</a>
  &nbsp;·&nbsp;
  <a href="https://orcid.org/0009-0007-7201-1234">ORCID</a>
  &nbsp;·&nbsp;
  <a href="mailto:labs@nirry.net">labs@nirry.net</a>
</p>

---

I run **Nirry Labs** independently to test when a team of affordable AI models can solve as many problems as one frontier model for less—and when one model working alone does just as well. I keep our costs, wrong turns, and failed checks in the open, and publish the small, dependency-light verification libraries that fall out of that work so anyone can inspect or reuse them on ordinary hardware.

### Scientific & Verification Toolkit (PyPI & GitHub)

All ten packages below are published on PyPI with automated CI across Python versions and clean-room unit tests.

| Package | PyPI | What it does |
| --- | --- | --- |
| **[pairedstat](https://github.com/nirry-dev/pairedstat)** | [`pairedstat`](https://pypi.org/project/pairedstat/) | Exact Wilcoxon / sign-flip tests, paired BCa bootstrap intervals, Holm–Bonferroni corrections, and power sizing for matched AI evaluations. |
| **[evalbox](https://github.com/nirry-dev/evalbox)** | [`nirrylabs-evalbox`](https://pypi.org/project/nirrylabs-evalbox/) | Rootless, offline, read-only container grading with mutation-kill scoring so weak test suites cannot pass buggy solutions. |
| **[canaryseal](https://github.com/nirry-dev/canaryseal)** | [`canaryseal`](https://pypi.org/project/canaryseal/) | Benchmark canary embedding, contamination checks, and sealed holdout Merkle-root manifests. |
| **[residprobe](https://github.com/nirry-dev/residprobe)** | [`residprobe`](https://pypi.org/project/residprobe/) | Lightweight residual-stream hooks, linear-attention / MoE probe recipes, and GGUF inspection helpers. |
| **[labgate](https://github.com/nirry-dev/labgate)** | [`nirrylabs-labgate`](https://pypi.org/project/nirrylabs-labgate/) | Unified pre-push and CI hygiene scanner catching secrets, local paths, email leaks, and commit-identity mismatches. |
| **[nirry-inspect-bridge](https://github.com/nirry-dev/nirry-inspect-bridge)** | [`nirry-inspect-bridge`](https://pypi.org/project/nirry-inspect-bridge/) | Bidirectional adapter and patch-applying scorer connecting Nirry benchmarks to UK AISI Inspect AI, plus a zero-CDN replay exporter. |
| **[vramlease](https://github.com/nirry-dev/vramlease)** | [`vramlease`](https://pypi.org/project/vramlease/) | Cooperative GPU memory leasing by VRAM budget with crash-safe TCP-bound leases, priority, and preemption. Pure stdlib. |
| **[sealedlog](https://github.com/nirry-dev/sealedlog)** | [`nirrylabs-sealedlog`](https://pypi.org/project/nirrylabs-sealedlog/) | Append-only SHA-256 hash-chained event logs and verification helpers for reproducible experiments. |
| **[evalkit](https://github.com/nirry-dev/evalkit)** | [`nirrylabs-evalkit`](https://pypi.org/project/nirrylabs-evalkit/) | Dependency-free helpers for comparing model outputs, paired rubrics, and reproducible scoring sheets. |
| **[tokrate](https://github.com/nirry-dev/tokrate)** | [`tokrate`](https://pypi.org/project/tokrate/) | Token, cache-duration, and matched-budget cost accounting across model runs. |

### Living Worlds, Multi-Model Systems & Micro-Tools

| Repository | What it does |
| --- | --- |
| **[lype](https://github.com/nirry-dev/lype)** | A small autonomous AI that lives on one graphics card, keeps a 3D town from letters and memories, and updates itself overnight. |
| **[llm-council](https://github.com/nirry-dev/llm-council)** | Multi-model consensus: propose → blind peer review → chair synthesis over any OpenAI-compatible endpoint. |
| **[chainscope](https://github.com/nirry-dev/chainscope)** | Read-only map of public blockchain transfers connecting wallets and flows. |
| **[northbook](https://github.com/nirry-dev/northbook)** | Historical and simulated market research desk for testing—and falsifying—trading ideas. |
| **[ggufpeek](https://github.com/nirry-dev/ggufpeek)** / **[gguftok](https://github.com/nirry-dev/gguftok)** / **[oneslot](https://github.com/nirry-dev/oneslot)** | Inspect GGUF metadata and quantization, check tokenizer behavior, and test single-slot local serving. |
| **[vulntriage](https://github.com/nirry-dev/vulntriage)** / **[promptscreen](https://github.com/nirry-dev/promptscreen)** / **[svgscrub](https://github.com/nirry-dev/svgscrub)** / **[jsonmend](https://github.com/nirry-dev/jsonmend)** | Dependency CVE prioritization (OSV + CISA KEV + EPSS), prompt screening, SVG sanitization, and broken-JSON repair. |
| **[headerscope](https://github.com/nirry-dev/headerscope)** / **[certpeek](https://github.com/nirry-dev/certpeek)** / **[netprobe](https://github.com/nirry-dev/netprobe)** / **[inscope](https://github.com/nirry-dev/inscope)** | HTTP security headers, TLS certificates, network checks, and authorized-audit scope enforcement. |

### Open Research & Contact

- **Site & field journal** — [nirry.net](https://nirry.net) · [Study 01 plan](https://nirry.net/research/) · [Experiments](https://nirry.net/experiments/) · [Journey](https://nirry.net/journey/)
- **Interactive exercises** — [Test Kit](https://nirry.net/test-kit/) · [Synthetic 5-arm replay preview](https://nirry.net/research/playable-preview/)
- **Archive & identity** — [Zenodo community (`nirry-labs`)](https://zenodo.org/communities/nirry-labs) · [ORCID `0009-0007-7201-1234`](https://orcid.org/0009-0007-7201-1234)
- **Contact** — [labs@nirry.net](mailto:labs@nirry.net)
