---
trigger: always_on
---
# Design Contract Rule

## Contract
- Authoritative UI contract: `docs/design/README.md`, `docs/design/mockup.md`, `docs/design/taskpane.md`, and `docs/design/EDITING.md` (Fluent Native direction).

## Tokens and icons
- Token source: `docs/design/tokens.json`.
- Icon catalog and sources live in `docs/design/icons.md`, `assets/icons/manifest.json`, and `assets/icons/src/app/gemail.svg` (checked by `tools/design/icons.mjs`).

## Never
- Never add raw `#RRGGBB` or `0xRRGGBB`, hardcoded `rgb()` or `ColorF`, or literal spacing, radius, or font size where a token in `docs/design/tokens.json` exists.
- Never add an inline unmanaged SVG, an emoji as an icon, or an unapproved backdrop.
- Never edit generated icon outputs without updating `assets/icons/src/` and `assets/icons/manifest.json`.

## Static lint
- Run `python scripts/design-lint.py` from the repository root (`tools/githooks/pre-commit` enforces the design gate).

## Rendered check
- No built-taskpane render command exists today (`tools/design/render-mockup.mjs` renders static artboards only); each surface section must build or name its own rendered check.
- Planned built-taskpane render command: `D05 T01 §7` in `todo/05-quality/TODO-01-test-backbone.md`.
