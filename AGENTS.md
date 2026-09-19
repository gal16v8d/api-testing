# AGENTS.md

## Commands

- `npm run test:local-dw1` - runs artillery load test against local env: `artillery run -e local ./dw1/card.yml`
- `artillery run -e <env> ./dw1/<file>.yml` - runs test with specified environment (local/prod)

## Key conventions

- YAML tests use `ifTrue: "isLocal"` to conditionally run steps only in local env (card.yml:20,37,52,69,82). Omitting this runs all steps against prod.
- `processor: '../processor.js'` is referenced in YAML config; processor exports `beforeRequest` and `scenarioSetup` functions.
- `scenarioSetup` sets `context.vars.isLocal` based on `context.vars['$environment'] === 'local'`.
- `beforeRequest` logs `requestParams` and context data to stdout.

## Environment config

- `local` target: `http://localhost:8100`
- `prod` target: `https://dw1-svc-production.up.railway.app`
- Environments defined in both `dw1/card.yml` and `dw1/health.yml`

## Gotchas

- `.npmrc` has `engine-strict=true` and `min-release-age=7` — may block installs with Node versions outside `>=24.0.0 < 25.0.0`.
- `package.json` `preinstall` sets `ignore-scripts true`, `postinstall` sets it back false. Do not override `ignore-scripts` manually during installs.
- `test:local-dw1` script uses `-e local` flag; running `artillery run ./dw1/card.yml` without `-e` defaults to the last defined env or prompts for one.