# Research: sources/perfetto/gn/standalone/wasm_typescript_declaration.d.ts

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/wasm_typescript_declaration.d.ts`
- TypeScript declaration for Emscripten-generated modules, modeling the async module factory, runtime methods (`ccall`, `callMain`, `addFunction`, `HEAPU8`, `FS`), and the optional `instantiateWasm` hook.
- Integration documents the JS/WASM ABI expected by Perfetto’s web-side code. Study note: the types assume `WASM_ASYNC_COMPILATION=1` and always model the loader as promise-returning.
