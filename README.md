# EV Charger Breaker & Wire Size Calculator

A zero-dependency, single-file static web utility by Setay Labs that calculates NEC Article 625 continuous-load breaker sizing (125% rule), NEC Table 310.16 conductor ampacity (60°C NM-B vs. 75°C THHN/THWN-2), NEC Chapter 9 Table 8 voltage drop upsizing, panel capacity headroom, and Level 2 charging speed.

- **Live URL:** https://setaylabs.org/ev-charger-breaker-calculator/
- **Architecture:** Single-file `index.html` with inline CSS/JS, pure `window.calcEngine` (Layer 1) + DOM/URL controller (Layer 2).
- **Verification:**
  - `node "<path-to-audit_utility.mjs>" . --require-calc-engine`
  - `node --test .agents/tests/calc.test.mjs`
  - `node --test .agents/tests/content.test.mjs`
