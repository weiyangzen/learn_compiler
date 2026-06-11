# Research: sources/systemtap/translate.cxx

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/systemtap/translate.cxx`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/systemtap/translate.cxx/chunk-ec5039b5a47f-00001-of-00002_research.md` |
| 2 | 262144-289683 | `Docs/researches/chunks/sources/systemtap/translate.cxx/chunk-ec5039b5a47f-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ec5039b5a47f-00001-of-00002`

## `sources/systemtap/translate.cxx`

This chunk implements much of SystemTap’s translation pass from elaborated script AST to generated C runtime/module code, plus the beginning of symbol/unwind metadata extraction. The central abstraction is `c_unparser`, a visitor/unparser that walks statements and expressions and emits C through `translator_output`.

Important symbols and structures:

- `c_unparser`: main code generator. Tracks `systemtap_session`, current probe/function, temporary counters, action counters, compiled printf state, loop labels, foreach cached values, and global-lock pushdown sets.
- `c_tmpcounter`: shadow generator used to discover and emit temporary/local declarations without keeping its generated expression output.
- `var`, `tmpvar`, `aggvar`, `mapvar`, `itervar`: helper wrappers for generated C references to locals, globals, statistics, maps, aggregation temporaries, and map iterators.
- `c_unparser_assignment`: handles lvalue assignment expansion for symbols, target registers/derefs, and array elements.
- `max_action_info`: estimates finite statement counts for `MAXACTION` enforcement.
- `unwindsym_dump_context` and related `dump_*` helpers: collect ELF/DWARF build-id, section, symbol, line, and unwind-table data for generated runtime metadata.

Key generated-code responsibilities:

- Emits common runtime context layout with probe locals, function locals, compiled printf locals, map instantiations, refresh workqueue/timer state, and namespace/runtime includes.
- Emits global declarations, initialization, module parameters, dyninst/global setters, lock metadata, and teardown.
- Emits module lifecycle functions: `systemtap_kernel_module_init`, `systemtap_kernel_module_exit`, `systemtap_module_init`, `systemtap_module_refresh`, and `systemtap_module_exit`.
- Emits probe handlers and function bodies with labels for `out` and `deref_fault`, `MAXNESTING`, `MAXACTION`, `STAP_RETURN`, `STAP_NEXT`, embedded-C macros, locals initialization, lock/unlock handling, and duplicate probe elision.
- Emits expressions and statements including blocks, try/catch, loops, foreach over maps/histograms, delete, assignments, function calls, print/printf formatting, regex queries, array access, stats operations, target dereference/register access, and arithmetic with division-by-zero checks.

Dependencies visible in this chunk:

- Internal headers: `staptree.h`, `elaborate.h`, `translate.h`, `session.h`, `tapsets.h`, `staputil.h`, `dwarf_wrappers.h`, `setupdwfl.h`, `task_finder.h`, `runtime/k_syms.h`, `dwflpp.h`, `stapregex.h`, `stringtable.h`.
- Runtime-generated C interfaces include or reference `common_probe_context.h`, `runtime_context.h`, `alloc.c`, `map-gen.c`, `map.c`, `namespaces.h`, `timer.h`, `linux/stp_tracepoint.c`.
- External ABI/tooling dependencies include ELF/DWARF/libdwfl/libdw, `GElf_*`, `Dwfl_Module`, `Elf_Data`, `.debug_frame`, `.eh_frame`, `.debug_line`, build-id notes, `/proc/kallsyms`, and kernel symbols such as `_stext`.

Integration role:

- This file bridges the high-level SystemTap AST/session model to low-level C code compiled as a kernel module or dyninst/usermode runtime.
- It is tightly coupled to runtime data structures and macros such as `Stat`, `PMAP`, `_stp_map_*`, `_stp_pmap_*`, `_stp_stat_*`, `global(...)`, `session_state()`, probe timing/alibi counters, print buffers, and unwind/symbol registration structures.
- Probe groups participate through virtual-style hooks such as `emit_module_decls`, `emit_module_init`, `emit_module_refresh`, `emit_module_exit`, and kernel init/exit emission.
- DWARF/ELF extraction emits static C arrays and `_stp_module`, `_stp_section`, `_stp_symbol` records consumed by runtime symbol lookup, stack unwinding, and line-data support.

Notable behavior and risks:

- Generated C depends heavily on statement-expression extensions, local labels, macro scoping, and precise indentation/output sequencing.
- Lock pushdown (`pushdown_lock`, `pushdown_unlock`) is delicate: correctness depends on `locks_needed_p`, global read/write collection, probe condition updates, and `c->locked` state transitions.
- Map/stat code has many runtime-specific conventions: parallel stats maps invert read/write lock semantics, pmap aggregation must happen before reads, and map key/value type strings select generated helper names.
- String optimization passes function string arguments and returns by pointer when safe; incorrect write detection could alias mutable storage.
- `MAXACTION` optimization relies on static statement counting; loops, recursion, and unknown paths force conservative handling.
- Embedded C access uses pragma-generated macros for global read/write; malformed or unsafe embedded code can bypass normal AST guarantees.
- Print handling has two paths: compiled printf and legacy printf. Format parsing, dynamic width/precision, `%m/%M` memory dumps, and buffer bounds are security-sensitive.
- ELF/DWARF parsing uses raw section buffers and manual layout parsing. The code includes bounds checks in line-table validation and size caps for unwind tables, but unaligned casts and target endianness handling are important ABI hazards.
- Symbol dumping has architecture-specific filtering and ppc64 function descriptor handling, so regressions may be platform-specific.
- Kernel/user mode behavior diverges throughout; many branches are guarded by `runtime_usermode_p()` and generated preprocessor symbols.

Study notes:

- Start with `c_unparser::emit_common_header`, `emit_function`, and `emit_probe` to understand generated C structure.
- Then study `var`/`mapvar`/`itervar`; most expression visitors are easier once their generated names and runtime helper calls are clear.
- For concurrency, trace one global read/write probe through `emit_probe`, `emit_lock_decls`, `visit_block`, `locks_needed_p`, `emit_lock`, and `emit_unlock`.
- For stats/maps, compare scalar `var::init/fini`, map `mapvar::init/fini`, `<<<` assignment, `load_aggregate`, `visit_stat_op`, and histogram printing/indexing.
- For binary-tooling behavior, focus on `get_unwind_data`, `dump_section_list`, `dump_symbol_tables`, `dump_unwindsym_cxt_table`, and `dump_unwindsym_cxt`.

### Chunk 2: `chunk-ec5039b5a47f-00002-of-00002`

## `sources/systemtap/translate.cxx` Chunk Notes

**Purpose:** This chunk covers late translation-pass work for SystemTap: preparing unwind/symbol metadata, emitting generated C runtime scaffolding, calculating recursion/nesting limits, defining runtime macros, emitting probes/functions/globals, and finalizing module metadata.

**Important symbols and functions:**
- `prepare_symbol_data(systemtap_session&)`: pre-translation hook that augments `s.unwindsym_modules` using `ldd` and VDSO discovery when needed.
- `emit_symbol_data(systemtap_session&)`: writes symbol/unwind C data to `s.symbols_source`; processes kernel modules through `setup_dwfl_kernel`, user modules through `setup_dwfl_user`, and falls back to `/proc/kallsyms` for missing kernel data.
- `emit_symbol_data_done(...)`: emits `_stp_modules`, `_stp_num_modules`, `_stp_kretprobe_trampoline`, and warnings for unresolved unwind modules.
- `self_unwind_declarations(...)`: emits a dummy `_stp_module_self` symbol/unwind structure.
- `recursion_info`: AST visitor that estimates max function-call nesting and detects direct or mutual recursion.
- `translate_runtime(systemtap_session&)`: emits translated runtime diagnostic message macros.
- `prepare_translate_pass(...)`: calls symbol preparation and converts semantic errors into pass failure.
- `translate_pass(...)`: main code-generation pass for the translated SystemTap C source.

**Generated configuration and runtime macros:**
- Compatibility handling parses `s.compatible` into `STAP_COMPAT_VERSION`.
- Emits privilege constants and `stp_required_privilege` into `STAP_PRIVILEGE_SECTION`.
- Defines `MAXNESTING` from recursion analysis, with extra allowance when recursion is detected.
- Emits feature macros such as `STP_BULKMODE`, `STP_TIMING`, `STP_STDOUT_NOT_ATTY`, `STP_NEED_UNWIND_DATA`, `STP_NEED_LINE_DATA`, and `STP_PROBE_COUNT`.
- Selects DWARF unwinder support for listed architectures when unwind data is needed.
- Emits regexp sizing macros from `s.dfa_maxmap` and `s.dfa_maxtag`.

**Dependencies visible in this chunk:**
- ELF/DWARF module walking via `Dwfl`, `dwfl_getmodules`, `dwfl_end`, `setup_dwfl_kernel`, and `setup_dwfl_user`.
- Filesystem traversal via `ftw` for VDSO discovery.
- Translation infrastructure: `translator_output`, `c_unparser`, `systemtap_session`, `semantic_error`.
- AST entities: `functiondecl`, `functioncall`, `derived_probe`, `embeddedcode`, `stapdfa`.
- Runtime headers/sources emitted into generated C: `runtime_defines.h`, `linux/perf_read.h`, `stap_common.h`, `runtime.h`, `stack.c`, `sym2.c`, `common_session_state.h`, `probe_lock.h`, `time.c`.

**Integration role:** This code bridges semantic analysis and final C/module generation. It consumes session state accumulated by earlier passes, emits common headers and runtime wiring, serializes probes/functions/globals into C, and generates auxiliary unwind/symbol sources consumed by the SystemTap runtime.

**Risks and edge cases:**
- `CALCIT` divides by `s.probes.size()`; this assumes at least one probe when emitting `struct stap_probe`.
- Compatibility parsing rejects invalid or out-of-range major/minor versions, but only logs ignored extra version parts when verbose.
- Missing unwind/symbol data is tolerated and converted to warnings unless warnings are suppressed.
- `emit_symbol_data` tolerates missing user DWFL setup but still calls `dwfl_end(dwfl)`; correctness depends on `dwfl_end(NULL)` being safe or `setup_dwfl_user` never returning unsafe null semantics.
- Recursion analysis traverses function bodies from `s.functions`, assuming unreachable functions have already been elided.
- Generated C layout changes based on runtime mode, terminal state, timing/monitor flags, unwind needs, and embeds; embedded code emitted before common header can affect context layout.

**Study notes:**
- `translate_pass` is the central sequence to follow: create output, emit macros/includes, analyze functions, emit headers, embeds, globals, probes, functions, module lifecycle hooks, symbol data, suffix embeds, and module metadata.
- Symbol handling is split into preparation, DWFL dumping, fallback kallsyms dumping, then final `_stp_modules` array emission.
- Probe metadata is optimized by choosing fixed `char[]` fields versus `char *` fields based on string-size waste compared to relocation cost.
- Kernel-mode and user-mode generation diverge repeatedly; check `s.runtime_usermode_p()` before assuming emitted declarations or initialization behavior.
