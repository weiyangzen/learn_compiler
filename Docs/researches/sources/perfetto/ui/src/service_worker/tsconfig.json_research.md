# Research: sources/perfetto/ui/src/service_worker/tsconfig.json

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/service_worker/tsconfig.json`
- Purpose: TypeScript config for compiling the service worker separately from main UI code.
- Important config: extends `../../tsconfig.base.json`, outputs to `../../out/tsc/service_worker`, uses libs `webworker` and `es2020`, excludes `../gen/`, and clears `types`.
- Integration role: ensures service-worker code is built with the correct global typings and output location.
- Risk/study note: empty `types` prevents ambient Node/test typings from leaking into the worker build.
