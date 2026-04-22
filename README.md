# LLM Sampling Parameters Explorer

![preview](screenshot.png)

Interactive browser-based tool for visualizing how LLM sampling parameters transform raw logits into a token distribution. No backend, no build step.

## What's inside `index.html`

A single self-contained file (HTML + vanilla JS + Chart.js + Tailwind CSS) that simulates next-token prediction for the prompt *"The cat sat on the ___"* across 12 candidate tokens.

Six parameters are interactive via sliders:

| Parameter | What it does |
|---|---|
| **Temperature** | Divides logits before softmax — low = peaked (greedy), high = flat (random) |
| **Top-k** | Keeps only the k most probable tokens |
| **Top-p** (nucleus) | Keeps the smallest set of tokens whose cumulative prob ≥ p |
| **Min-p** | Keeps tokens where prob ≥ min-p × max_prob (adaptive threshold) |
| **Typical-p** | Keeps tokens closest to the distribution's expected entropy |
| **Repetition penalty** | Suppresses tokens already sampled (own panel with live logit diff table) |

The chart updates live on every slider move and shows four states of the distribution: base reference → after temperature → after top-k → after all remaining filters.

## How to launch

```bash
git clone <repo-url>
open llm_foundation/index.html   # macOS
# or just double-click index.html in any file manager
```

Requires an internet connection on first load for CDN assets (Chart.js, Tailwind CSS).

**Online (GitHub Pages):** enable Pages from *Settings → Pages → Deploy from branch* and the file is served directly at `https://<username>.github.io/<repo>/`.
