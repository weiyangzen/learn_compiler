# Research: sources/perfetto/ui/src/chrome_extension/chrome_tracing_controller.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/chrome_extension/chrome_tracing_controller.ts`
Implements the Chrome extension-side tracing control plane by bridging Perfetto UI RPCs to Chrome DevTools Protocol tracing commands. Key responsibilities include command dispatch, trace-config conversion (`convertDictKeys()`, `convertToDevToolsConfig()`, `extractChromeConfig()`), buffered stream reading, session timeout/cancellation, and fallback behavior for older Chrome versions. Risks are substantial: recursive async `readBuffers()`, dependency on allowlisted debugger access, version-gated behavior branches, and loose runtime typing around decoded proto/config JSON.
