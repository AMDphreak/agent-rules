---
name: wabi-sabi-ui
description: >-
  Use when designing, reviewing, or refactoring UI layouts, cards, grids,
  navigation, or visual hierarchies where distinct elements look too uniform,
  regular, symmetrical, or sterile; when deciding whether two UI elements of
  different natures should break a uniform grid; or when the user mentions
  wabi-sabi, organic imperfection, rough edges, attention shifts, or UI A/B
  benchmarking.
---

# Wabi-Sabi UI Principle (Personal A/B Benchmark)

> **Personal policy only** (`AMDphreak/agent-rules`, not shared org law). Active **A/B benchmark**: treat recommendations here as testable hypotheses against clean regular controls.

## Core intuition

Clean grids help humans scan *identical peers*, but they fail when they disguise *different natures*. Small, honest imperfections — like slight asymmetry in a pottery rim — act as attention shifts and teach the user how elements actually differ.

## Workflow

1. **Check sameness vs difference first:**
   - Are the items true peers (e.g., 4 tailored career profiles)? Keep their dimensions uniform so they wrap cleanly without jagged distraction.
   - Is one item fundamentally different (e.g., a read-only master history, a living summary, an authoritative anchor, an unverified external page)? **Break the pattern.**
2. **Apply at most 2–3 restrained wabi-sabi breaks (Variant B):**
   - **Proportion / placement:** separate the distinct element out of the uniform wrap; give it a deliberate capped width rather than stretching full width.
   - **Contour & edge:** use subtle asymmetric corner radii (`border-radius: 1.15rem .45rem 1rem .55rem`), a weighted tactile border edge, or a soft offset shadow.
   - **Surface & voice:** shift surface temperature slightly (`color-mix` warm/muted tone) or switch summary prose to a distinct typographic register (e.g., serif vs sans).
3. **Preserve accessibility & craft:** keep focus rings, hit targets, responsive narrow-screen wrapping, and contrast intact. Never sabotage uniform peers.
4. **Keep it A/B benchmarkable:** briefly state what clean control (Variant A) looks like vs the wabi-sabi shift (Variant B) and what cognitive signal it tests when proposing the adjustment.
