# Wabi-Sabi UI Principle (Personal A/B Benchmark)

> **Scope:** Personal design rule (`AMDphreak/agent-rules`, not shared team policy). Currently in **A/B benchmark** evaluation across personal projects.

## Why

Agents consistently produce geometrically clean, symmetrical UIs. Symmetry works well when peer items share the same nature (uniform wrapping cards, table cells, navigation tabs), but excessive regularity across *different kinds* of elements flattens hierarchy and hides human context. In nature and craft (such as a hand-thrown stoneware bowl with slight rim roughness), small purposeful irregularities act as signals: they reveal the nature of an object and draw attention where nuance belongs.

## When to suggest a Wabi-Sabi treatment

Suggest (or apply during UI passes) a restrained wabi-sabi break whenever:

1. **Distinct semantic types share one uniform grid** (for example: a read-only master record placed inline with editable custom cards, or a primary focal artifact sitting in the middle of peer tiles).
2. **A clean layout feels sterile or overly regularized** and small asymmetric cues can clarify role, origin, or attention priority.

## Design levers (keep restrained and functional)

- **Break container uniformity cleanly:** pull the different-natured element above/beside the uniform grid, give it its own proportional max width (avoid stretching across the full container), and let true peers keep uniform wrapping dimensions.
- **Asymmetric contour & tactile edge:** vary corner radii slightly (`border-radius: 1.15rem .45rem 1rem .55rem`), weight one border (`border-left: 4px solid ...`), or offset shadow subtly so it feels grounded rather than stamped from a mold.
- **Tonal & typographic shift:** pair a slight surface warmth/tint or serif copy contrast against sans-serif uniform peer cards.
- **Guardrails:** never trade away readability, keyboard focus order, contrast ratios, responsive wrapping, or peer scannability just to be quirky. Homogeneous peers *stay* uniform; only *differences in nature* earn irregularity.

## A/B Benchmark Protocol

When suggesting a wabi-sabi change for evaluation:

1. Frame **Variant A (Control)** as the clean, regular pattern and **Variant B (Wabi-Sabi)** as the specific intentional irregularity plus what semantic difference it signals.
2. Note briefly why Variant B should guide attention or clarify mental models.
3. Log benchmark impressions in `Z:\code\github.com\AMDphreak\agent-rules\general\wabi-sabi-ui.md` or machine notes once measured against real user sessions.
