# llm_foundation — LLM Sampling Parameters Explorer

## Purpose

Interactive single-page educational tool for understanding how LLM sampling
parameters transform raw logits into a final token distribution. Covers:

- **Temperature** — scales logit sharpness before softmax
- **Top-k** — hard count filter on most probable tokens
- **Top-p (nucleus)** — keeps smallest cumulative-mass set ≥ p
- **Min-p** — adaptive relative threshold (keeps tokens ≥ min-p × max_prob)
- **Typical sampling** — entropy-based filter; keeps tokens closest to expected surprise
- **Repetition penalty** — logit-space penalty for tokens already sampled (own panel)

No backend. No build step. Open `index.html` directly in any modern browser.

## File Structure

```
llm_foundation/
├── index.html   # Entire application — HTML, JS, and CSS in one file
└── CLAUDE.md    # This file
```

## Tech Stack

- Vanilla HTML5 / JavaScript (no framework, no bundler)
- Chart.js 4.4 (jsDelivr CDN) — grouped bar chart
- Tailwind CSS (cdn.tailwindcss.com Play CDN) — utility styling

## How to Run

Open `index.html` in Chrome, Firefox, Safari, or Edge.
Requires an internet connection on first load for CDN assets (Chart.js + Tailwind).

For fully offline use: download `chart.umd.min.js` locally and update the `<script src>`.

## Simulation

Vocabulary: 12 tokens for next-word prediction after "The cat sat on the ___".
Raw logits are fixed constants chosen to produce a realistic long-tail distribution.

| Token | Raw logit | Base prob (approx) |
|-------|-----------|--------------------|
| mat   | 3.2       | ~41%               |
| floor | 2.8       | ~28%               |
| roof  | 2.1       | ~14%               |
| chair | 1.9       | ~11%               |
| couch | 1.4       | ~7%                |
| ...   | ...       | long tail          |

## Math Reference

```
rep_penalty:   logit / penalty   (if logit > 0)
               logit * penalty   (if logit ≤ 0)
               only for tokens in generation history

temperature:   scaled_logits = penalized_logits / T
softmax:       p_i = exp(x_i − max(x)) / Σ exp(x_j − max(x))

top-k:         keep top-k indices by prob; zero rest; renormalize
top-p:         sort desc; cumsum until ≥ p; zero rest; renormalize
min-p:         threshold = minP × max_prob; keep tokens ≥ threshold; renormalize
typical:       H = −Σ p·log(p); sort by |−log(p) − H| asc;
               cumsum until ≥ p; zero rest; renormalize

pipeline order: rep_penalty → temperature → top-k → top-p → min-p → typical
```

## Dev Notes

- All logic lives in `update()`, called on every slider `input` event + `DOMContentLoaded`.
- `chart.update('none')` during slider drag (no animation jank).
- `chart.update('active')` on slider `change` (smooth final render).
- Tokens are always sorted by base probability descending — order never changes.
- Resample uses inverse-CDF sampling (`Math.random()` against cumulative final distribution).
- Each Resample adds the sampled token index to a `Set` (history) and a log array (last 5 shown).
- Top-p / min-p / typical are applied in sequence for visual completeness.
  In real inference these are used as alternatives — a note in the UI explains this.
- Penalized tokens in the chart are shown in orange to distinguish them from unpenalized tokens.
