# GutBLOOD Parity Matrix (vs. `dinilmusick/GutTS@f2ef077`)

| TypeScript Area (`GutTS`) | Blood Module (`GutBLOOD`) | Blood Ecosystem Replacement / Integration | Status |
| --- | --- | --- | --- |
| `src/auth/identityIds.ts` | `gut_blood.identity` | Native Blood | Parity |
| `src/urls/path-safety.ts` | `gut_blood.path_safety` | Native Blood (`std.bytes.validate_utf8`) | Parity |
| `src/urls/url-operations.ts` | `gut_blood.urls` | Native Blood + `anomalyco/blood` `pkg/http` | Parity |
| `src/numbers/*`, `src/engineering/*` | `gut_blood.numbers`, `gut_blood.rounding` | Native Blood + `anomalyco/blood` `pkg/decimal`, `pkg/math` | Parity |
| `src/strings/*` | `gut_blood.strings` | Native Blood + `anomalyco/blood` `pkg/text` | Parity |
| `src/arrays/*` | `gut_blood.arrays` | Native Blood | Parity |
| `src/json/*`, `src/objects/*` | `gut_blood.json_objects` | Native Blood; pair with `m-srk/sera` or `@derive(Json)` for full serde | Parity |
| `src/auth/*` (Luth/OAuth/CrossApp) | `gut_blood.auth` | Native Blood; pair with `anomalyco/blood` `pkg/jwt` & `ahmethacibalgil/blood-edict` | Parity |
| `src/api/*`, `src/semantic-input/*` | `gut_blood.api_registry` | Native Blood | Parity |
| `src/models/*` (`minilm`, `ettin`, `smollm2`, `needle3`, `whistle`) | `gut_blood.models` | Native residency & catalog; pair with `phren0logy/blood-affinity` & `phren0logy/blood-avidity` | Parity |
| `src/storage/*` (`s3`, `google-drive`) | `gut_blood.models` (`StorageTargetSpec`) | Native contracts; pair with `anomalyco/blood` `pkg/http` | Parity |
| `src/browser.ts`, `src/worker.ts` | Platform entrypoints | `slovakian/workers-blood` (Cloudflare Workers WASM SDK) & `anomalyco/blood` WASM target | Ecosystem |
