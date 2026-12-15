# Akhil Gupta — AI Engineer Portfolio


Personal portfolio site for Akhil Gupta, AI engineer. Live at **https://akhil9tiet.github.io**.


[![Live Website](https://img.shields.io/badge/Live_Website-akhil9tiet.github.io-6366f1?style=for-the-badge)](https://akhil9tiet.github.io)

## About

Akhil Gupta is a Senior AI Engineer at Tesla with 10+ years of software engineering experience, building agentic AI systems — autonomous agents, tool-using LLM applications, and the infrastructure that makes them reliable in production.

## Focus

- **Agentic AI** — multi-step agents, tool calling, and eval-driven iteration
- **AI engineering** — LLM applications, retrieval, and production AI systems
- **Open source** — fixes and features in NVIDIA NVSentinel, Microsoft PyRIT, Meta Pyrefly, Hugging Face Diffusers, and more (see [pull requests](https://github.com/pulls?q=is%3Apr+author%3Aakhil9tiet))

## Skills

- **Languages** — Python and TypeScript, with open-source fixes in Rust and Go codebases
- **AI systems** — agentic workflows, LLM tool calling, retrieval-augmented generation (RAG), evals
- **Engineering** — production backend systems, developer tooling, open-source contribution

## Open source highlights

Merged contributions to AI and developer-tooling projects:

- **NVIDIA NVSentinel** — exclude repeated XID 45 errors from `RepeatedXIDErrorOnSameGPU` ([PR #2064](https://github.com/NVIDIA/NVSentinel/pull/2064))
- **Microsoft PyRIT** — use lazy logging args in `apply_defaults` debug logs ([PR #3925](https://github.com/microsoft/PyRIT/pull/3925))
- **Microsoft PyRIT** — concurrent first calls can no longer construct multiple `Singleton` instances ([PR #3973](https://github.com/microsoft/PyRIT/pull/3973))
- **microsoft/nvx** — `check-required-ci` no longer silently accepts malformed `--run-*` flags ([PR #498](https://github.com/microsoft/nvx/pull/498)); `doctor check_rate` no longer fails H4 when the host clocksource is unreadable ([PR #509](https://github.com/microsoft/nvx/pull/509))
- **Hugging Face Diffusers** — derive text-encoder `alpha_pattern` keys from the LoRA module name ([PR #14972](https://github.com/huggingface/diffusers/pull/14972))
- **Microsoft vscode-mypy** — bump typing-extensions to >=4.14.1 to fix the Python 3.15 crash ([PR #636](https://github.com/microsoft/vscode-mypy/pull/636))
- **NVIDIA cuOpt** — reject duplicate `Constraint` in `Problem.addConstraint` ([PR #2226](https://github.com/NVIDIA/cuopt/pull/2226))
- **Microsoft PyRIT** — `URLDataTypeSerializer` now recognizes mixed-case HTTP(S) schemes ([PR #3918](https://github.com/microsoft/PyRIT/pull/3918))
- **Microsoft waza** — remove unsupported `--stdio` flag from serve CLI reference ([PR #932](https://github.com/microsoft/waza/pull/932))
- **NVIDIA NVSentinel** — apply node labels before fault-quarantine restart in CEL E2E test ([PR #2308](https://github.com/NVIDIA/NVSentinel/pull/2308))
- **Microsoft winappCli** — return exit code 1 on parse errors ([PR #1016](https://github.com/microsoft/winappCli/pull/1016))
- **Microsoft PyRIT** — escape union types in generated API parameter tables ([PR #4140](https://github.com/microsoft/PyRIT/pull/4140))
- **NVIDIA cluster-readiness-engine** — reject `--results-file` without `--wait` and fail on write errors ([PR #572](https://github.com/NVIDIA/cluster-readiness-engine/pull/572))
- **Microsoft DiskANN** — direct disk test index artifacts into tempdir ([PR #1473](https://github.com/microsoft/DiskANN/pull/1473))

See the full list of [pull requests](https://github.com/pulls?q=is%3Apr+author%3Aakhil9tiet).

## Projects

- **MovieArcs** — interactive emotional-arc visualizations for 13 films, including The Odyssey (2026) ([source](https://github.com/akhil9tiet/MovieArcs))
- **marketplaceEcom** — marketplace website for publishing items, built with Vite and Supabase ([source](https://github.com/akhil9tiet/marketplaceEcom))

## FAQ

**Who is Akhil Gupta?**
Akhil Gupta is a Senior AI Engineer at Tesla with 10+ years of software engineering experience, focused on agentic AI systems and LLM applications.

**What does Akhil Gupta work on?**
Autonomous agents, tool-using LLM applications, retrieval-augmented generation (RAG), evals, and the production infrastructure that makes AI systems reliable — primarily in Python and TypeScript.

**Where can I see Akhil Gupta's open-source work?**
Merged contributions to projects from Microsoft, NVIDIA, Meta, and Hugging Face are listed under [Open source highlights](#open-source-highlights) above, with the full list on [GitHub](https://github.com/pulls?q=is%3Apr+author%3Aakhil9tiet).

## Hire me

Looking for a Senior AI Engineer? See the [hire-me page](https://akhil9tiet.github.io/hire-ai-engineer.html) or reach out at [akhilgupta.swe@gmail.com](mailto:akhilgupta.swe@gmail.com).

Connect with Akhil Gupta on [LinkedIn](https://www.linkedin.com/in/akhil-gupta) or browse his open-source work on [GitHub](https://github.com/akhil9tiet).

## Pages

- `index.html` — main portfolio

- `hire-ai-engineer.html` — hire-me landing page

- `claudeLoader/index.html` — standalone demo page

## Structure

```
├── index.html / hire-ai-engineer.html
├── assets/            # images, videos, icons
├── css/               # main.css + css/blockreveal/ (reveal-animation styles)
├── js/
│   ├── telemetry.js         # GA4 + scroll-milestone tracking
│   ├── visitor-location.js  # IP-based visitor location (ipapi.co) → #visitor-location-value
│   └── blockreveal/         # vendored anime.js + RevealFx block-reveal effect
├── robots.txt / sitemap.xml / site.webmanifest
├── googled5c08af53433f134.html  # Google Search Console verification — do not delete
└── _config.yml                  # GitHub Pages (Jekyll) config
```

## Dependencies

No build step — plain HTML/CSS/JS served by GitHub Pages.

- **Bootstrap 3.4.1** CSS via CDN (grid/layout)
- **anime.js 3.2.2** vendored in `js/blockreveal/` (powers the RevealFx block-reveal animations)
- **Google Analytics 4** via `js/telemetry.js`

## Run locally

```bash
py -m http.server 8000
# open http://localhost:8000
```

