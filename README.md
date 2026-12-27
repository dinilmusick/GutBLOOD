# GutBLOOD

Native **Blood** (`.blood`) variant of the Skipo **Gut** foundation library (`Gut -> Krnl -> Frnl -> Kloks -> Floks -> Skipo`).

## Modules

- `gut_blood.identity` — Role-tagged identity references (`application`, `deployment`, `oauth_client`, `user`, `workspace`, `ui_session`) and ASCII wire-format validators.
- `gut_blood.path_safety` — Storage-relative path normalization and percent-encoding traversal guards.
- `gut_blood.rounding` — Exponent-aware decimal rounding with ties-to-positive-infinity semantics and precision validation.
- `gut_blood.strings` — Unicode-safe string truncation, slugification, whitespace normalization, and chunking utilities.
- `gut_blood.arrays` — Portable `OneOrMany` flattening, fixed-size chunking, and deduplication.

## Verification

```sh
blood check
blood test
```
