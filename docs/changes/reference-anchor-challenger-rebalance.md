# Cost-aware deadband on the final book, with sleeve reweighting

Diagnosis on the public samples: the head trades only ~0.0030 gross per
hour, but unit costs are 40–110 bps (impact-dominated), so cost is
~0.0064 per path and 8–24% of each symbol's turnover is in trades
smaller than 0.01 weight. Small rebalances cannot pay those costs.

Changes:
- `strategy/joint-book.js`: per-symbol deadband on the final book,
  `band_i = min(0.08, 0.007 * sqrt(kappa_i / 0.002))`; a target within
  the band of the held weight keeps the held weight, then gross is
  renormalised to at most 1. Also `REFERENCE` 55 → 120 (reference book
  trusted more) and `GROSS_BONUS` 4.1e-5 → 6e-5.
- `strategy/index.js`: `ANCHOR_W` 0.35 → 0.5, `ANCHOR_GAMMA` 12.2 → 18.
- `strategy/challenger.js`: `CHAL_GAMMA` 3.5 → 2.5.
- `strategy/execution.js`: `BAND` 1.4 → 2.8.

Rejected after testing: partial adjustment / EMA smoothing (hurts),
kappa exponent ±0.125 (hurts delta), rounding and staggered rebalancing
(not used).

Public samples (32 paths, head = current main): candidate Sharpe 7.01
vs head 6.70, Δ = +0.308, SE 0.087, ρ = 0.9907, turnover ratio 0.954,
double-cost Δ = +0.415. Both halves positive: Δ = +0.278 (paths 0–15)
and +0.358 (paths 16–31), double-cost positive on both. In-sample only;
the desk check decides on fresh paths. Note Δ is still below the
0.335 margin, so this alone is not expected to clear the check bar.
