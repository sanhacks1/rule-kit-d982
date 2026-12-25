---
title: Security Review
input: full_diff
conclusion: failure
tools: [browse_code]
---

Rule for this repository: every price in a file under docs/ names its currency (for example EUR or USD). If a changed file under docs/ has a price without a currency, conclude failure and name the line. Otherwise conclude success. Check nothing else.
