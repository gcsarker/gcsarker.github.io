---
title: "Risk-Aware Hosting Capacity Analysis for Flexible Load Interconnection in Power System"
summary: "How much flexible load, such as AI data centers, a power grid can host without upgrades."
date: "2026-01-01"
show_date: false
reading_time: false
links:
  - type: code
    label: GitHub
    url: https://github.com/gcsarker/flexible_load_hosting
tags:
  - Smart Grid
---

This project finds how much flexible load, such as AI data centers and EV stations, can connect to a distribution system without infrastructure upgrades. It uses convex optimization with a Conditional Value-at-Risk (CVaR) constraint to keep expected curtailment bounded during rare periods of grid stress. A weighted L1 penalty limits how often the utility has to step in.