# Research: sources/mold/src/lto-unix.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/lto-unix.cc`

- Purpose: Unix-side bridge to GCC/LLVM linker plugins for LTO object claiming, symbol exchange, backend invocation, and produced-object reintegration.
- Important symbols/configuration:
  - global state: `gctx`, `lto_objects`, `phase`, `plugin_symbols`, callback pointers, and `is_gcc_linker_api_v1`.
  - callback implementations cover message reporting, hook registration, symbol exchange (`add_symbols`, `get_symbols_v2/v3`), plugin-produced object ingestion (`add_input_file`), file views, and many stubbed API surface points.
  - `read_lto_object()` claims IR files through `claim_file_hook`, receives `PluginSymbol` data, synthesizes an `ObjectFile` with pseudo ELF symbols, and records COMDAT keys.
  - `run_lto_plugin()` marks which LTO symbols are referenced by regular objects, handles `--wrap` and forced-undefined symbols, passes GCC offload inputs through the plugin, and triggers `all_symbols_read_hook()`.
  - `restart_process()` is a compatibility hack for old plugins lacking v3 symbol APIs.
- Dependencies: `mold.h`, `lto.h`, `dlopen`/`dlsym`, `execv`, TBB, plugin `.so` ABI.
- Integration role: converts compiler IR inputs into regular ELF object files late enough that normal symbol resolution still guides whole-program optimization.
- Risks:
  - plugin interaction is intentionally global and not thread-safe;
  - many linker-plugin callbacks are present only as stubs/no-ops;
  - the restart path is invasive and depends on re-execing mold with internal flags;
  - correctness depends on plugin ABI details matching `lto.h`.
- Study notes: `supports_v3_api()` treats any LLVM plugin and GCC API v1 as “modern enough” to avoid the restart workaround.
