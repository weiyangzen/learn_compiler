# Research: sources/perfetto/ui/src/base/logging.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/logging.ts`
- Purpose: normalize runtime errors into structured reports and fan them out to registered handlers.
- Important symbols: `ErrorType`, `ErrorStackEntry`, `ErrorDetails`, `addErrorHandler`, `reportError`.
- Dependencies: generated `VERSION`, local `exists`, browser `location`, `ErrorEvent`, `PromiseRejectionEvent`.
- Integration role: bridge between browser exceptions/rejections and UI/analytics error reporting.
- Risks: stack parsing is heuristic across browser formats; handler failures are not isolated. Uses global mutable handler list without removal API.
- Study notes: strips base URL and version prefix from stack locations to reduce noise; special-cases wasm `RuntimeError` titles using `perfetto::` symbols when available.
