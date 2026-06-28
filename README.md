# Switchboard — in practice

A field report + white paper on **[Switchboard](https://github.com/novajaialai/switchboard)**, a self-improving model-routing agent. The thesis: when your model access is mostly **flat-rate subscriptions and free tiers**, the scarce resource isn't dollars — it's **quota**. So route each subtask to the cheapest box that can do it, gate the output, and escalate only when you must. On a benchmark run, most subtasks cost **$0**.

## Read it

- **Field report (web):** <https://novajaialai.github.io/switchboard-in-practice/> — editorial walkthrough with the measured results.
- **White paper (PDF):** [`whitepaper.pdf`](whitepaper.pdf) — the formal write-up (`Quota Arbitrage: Cost-Optimal Routing of Decomposed Tasks Across Subscription, Free, and Local LLM Backends`).
- **The code:** <https://github.com/novajaialai/switchboard> — every figure here is reproducible with `route eval`.

> If GitHub Pages isn't built yet, the report also renders via
> [htmlpreview](https://htmlpreview.github.io/?https://github.com/novajaialai/switchboard-in-practice/blob/main/index.html).

## Build the PDF

```bash
pdflatex whitepaper.tex && pdflatex whitepaper.tex   # twice, to resolve refs
```

## Contents

| File | What |
|---|---|
| `index.html` | The field report (self-contained; print to PDF via ⌘/Ctrl-P). |
| `whitepaper.tex` / `whitepaper.pdf` | The formal white paper (LaTeX source + build). |

Sibling study: [`novajaialai/rlm-in-practice`](https://github.com/novajaialai/rlm-in-practice). MIT licensed · J&M AI Services · prepared with Claude Opus 4.8 (1M context).
