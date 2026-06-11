# Research: sources/perfetto/ui/BUILD.gn

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/ui/BUILD.gn`
- Purpose: GN entrypoint for building the web UI and its wasm dependencies from the main build graph.
- Important symbols/config: asserts `enable_perfetto_ui`; `group("ui")` depends on `ui_build` plus wasm targets (`proto_utils`, `trace_processor`, memory64 variant, `traceconv`); `nodejs_bin` points at repo `tools/node`.
- Integration role: bridges GN/Ninja world to Node-based UI build by invoking `build.mjs` through `build_tool_wrapper.py`; `deprecation_warning` prints a banner before the actual build action.
- Risks/study notes: outputs are dummy “always execute” stamps, so GN cannot reason about fine-grained UI artifacts; relies on side effects in `build.mjs` writing into `.`.
