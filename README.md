# Functional Programming in Lean (mdBook Edition)

This repository contains an **mdBook** conversion of *Functional Programming in Lean*.

## Attribution & Upstream Source

- **Title**: *Functional Programming in Lean*
- **Author**: David Thrane Christiansen
- **Copyright**: Copyright Microsoft Corporation 2023 and Lean FRO, LLC 2023–2026
- **Upstream Repository**: https://github.com/leanprover/fp-lean
- **License**: Creative Commons Attribution 4.0 International License (CC BY 4.0) — see [LICENSE](LICENSE)

## Modifications

This edition preserves the existing Verso text and examples and adapts navigation, links and compiler output for mdBook. Use `verso2mdbook` to export a new edition from upstream.

## Rendering Locally

```bash
mdbook serve --dest-dir "$(mktemp -d)"
```
