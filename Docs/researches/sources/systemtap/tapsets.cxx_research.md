# Research: sources/systemtap/tapsets.cxx

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/systemtap/tapsets.cxx`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/systemtap/tapsets.cxx/chunk-898f4a63889a-00001-of-00002_research.md` |
| 2 | 262144-473777 | `Docs/researches/chunks/sources/systemtap/tapsets.cxx/chunk-898f4a63889a-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-898f4a63889a-00001-of-00002`

## `sources/systemtap/tapsets.cxx` Chunk 1/2

**Purpose:** Implements major parts of SystemTap tapset/probe resolution and code generation for DWARF-backed `kernel`, `module`, and `process` probes, plus kprobe/kretprobe emission, target-variable expansion, `@cast`/`@var` handling, PLT/library resolution, and early SDT uprobe argument parsing.

**Important symbols and flows:**
- `common_probe_entryfn_prologue()` / `common_probe_entryfn_epilogue()` generate C runtime wrapper code for probe handlers: session-state checks, IRQ handling, context allocation, timing, overload checks, error accounting, and cleanup.
- `generic_kprobe_derived_probe` is the shared base for kprobe/kretprobe-derived probes. It stores module/section/address relocation data, return-probe state, `maxactive`, symbol+offset fallback, and BPF argument formatting.
- `dwarf_derived_probe` and `uprobe_derived_probe` represent resolved DWARF kernel/module and userspace probes. Constructors perform relocation normalization, target-variable expansion, synthetic entry probe generation for `.return`, and reconstructed probe-point printing.
- `dwarf_builder`, `base_query`, and `dwarf_query` drive probe derivation from parsed probe-point parameters into resolved locations. They handle module/process/library lookup, DWARF vs symtab fallback, wildcard matching, CU/function/line scans, labels, callees, PLT, and absolute-address probing.
- `symbol_table` caches ELF symbols by name/address and supports fallback resolution when DWARF is absent or incomplete.
- `dwarf_var_expanding_visitor`, `dwarf_cast_expanding_visitor`, and `dwarf_atvar_expanding_visitor` rewrite target-context constructs like `$var`, `$$vars`, `@entry`, `@perf`, `@cast`, `@var`, enums, and pretty-print expressions into synthetic functions or runtime helper calls.
- `generic_kprobe_derived_probe_group` emits generated C declarations/init/refresh/exit logic around `linux/kprobes.c`, including arrays of `stap_kprobe_probe`, callback entry functions, kretprobe saved-value plumbing, and optional symbol+offset probing.
- `sdt_uprobe_var_expanding_visitor` begins parsing SDT userspace probe arguments, including architecture-specific register maps and assembler operand forms.

**Dependencies:**
- Heavy integration with SystemTap AST/session infrastructure: `staptree.h`, `elaborate.h`, `tapsets.h`, `translate.h`, `session.h`, `analysis.h`.
- DWARF/ELF/libdwfl APIs: `libdwfl`, `libdw`, `dwarf.h`, `elf.h`, `gelf.h`.
- Runtime/codegen dependencies include generated C helpers, `linux/kprobes.c`, `_stp_*` runtime functions, kprobe/kretprobe APIs, perf counter state, task-finder and uprobe capability checks.
- Uses architecture ABI constants and register mappings for x86, PPC, s390, ARM, AArch64, RISC-V, MIPS.

**Integration role:** This file is a central elaboration bridge between user-facing probe syntax and executable runtime instrumentation. It resolves high-level probe points into concrete addresses/symbols, rewrites source-level target-variable references into safe generated accessors, and emits runtime registration metadata for kernel probes. It also coordinates with session-wide caches, symbol resolution, warning/error reporting, unprivileged process-owner checks, BPF sorting, and listing/language-server metadata.

**Risks and sharp edges:**
- Address relocation is architecture- and object-type-sensitive; mistakes around `module_bias`, ET_EXEC/ET_DYN, `.absolute`, `.dynamic`, PPC64 local entry points, or `_stext` can place probes incorrectly.
- DWARF fallback behavior is complex: symtab fallback avoids missing asm/weak/minidebuginfo functions but can duplicate or under-resolve probes if alias filtering fails.
- Return probes with target variables synthesize sibling entry probes and saved state; ordering, nesting, and type inference are fragile.
- The visitor pipeline intentionally suppresses some DWARF errors by chaining them to unresolved nodes, relying on later optimization/type passes to discard unused expressions.
- Generated C code paths differ across kernel/runtime/user-mode/BPF cases, so small condition changes can affect safety checks, overload accounting, or context lifetime.
- SDT assembler operand parsing is regex-heavy and architecture-specific; malformed regex logic or register tables can silently force debuginfo fallback or misread arguments.

**Study notes:**
- Start with `dwarf_derived_probe::register_patterns()` to understand which probe syntaxes route here.
- Then follow `dwarf_builder::build()` in the continuation or nearby source, because this chunk defines most helper machinery but not the main build body.
- For probe resolution, trace `query_module()` → `dwarf_query::handle_query_module()` → `query_module_dwarf()` / `query_module_symtab()` → `query_cu()` / `query_addr()` → `add_probe_point()`.
- For `$var` and `@entry` behavior, focus on `dwarf_var_expanding_visitor::visit_target_symbol()` and `visit_entry_op()`.
- For emitted runtime behavior, compare `common_probe_entryfn_*()` with `generic_kprobe_derived_probe_group::emit_module_decls()`.

### Chunk 2: `chunk-898f4a63889a-00002-of-00002`

## `sources/systemtap/tapsets.cxx`

This chunk implements major SystemTap tapset derivation paths for SDT/user probes, DWARF-backed probe lookup, symbol-table support, user-space uprobes, dwarfless kprobes, hardware breakpoints, kernel tracepoints, and final tapset registration.

**Purpose and Integration Role**

The code is part of probe resolution and code generation. It translates high-level probe points such as `process(...).mark(...)`, `process(...).statement(...).absolute`, `kprobe.function(...)`, `kernel.trace(...)`, and `kernel.data(...)` into `derived_probe` instances and generated C/runtime declarations. It also registers these probe patterns in `register_standard_tapsets()` and orders active probe groups in `all_session_groups()`.

**Important Symbols and Behavior**

- `sdt_query`: scans `.note.stapsdt` and legacy `.probes` ELF sections for statically defined tracing probes.
  - Handles probe versions `uprobe1_type`, `uprobe2_type`, `uprobe3_type`.
  - Matches marker/provider names against `TOK_MARK` and optional `TOK_PROVIDER`.
  - Converts matches into statement-based probe locations via `convert_location()`.
  - Chooses DWARF-backed or debuginfoless uprobes depending on argument use and SDT version.
  - Tracks SDT semaphore addresses with `record_semaphore()`.

- `sdt_uprobe_var_expanding_visitor`: expands SDT variables.
  - Supports context variables such as `$$name`, `$$provider`, `$$parms`, `$$vars`.
  - Parses SDT asm operands when possible.
  - Falls back to DWARF and marks `need_debug_info` when asm operands cannot be resolved.

- Suggestion helpers:
  - `suggest_marks()`
  - `suggest_plt_functions()`
  - `suggest_dwarf_functions()`
  - `suggest_kernel_functions()`
  These use cached module metadata and Levenshtein matching to improve “no match” diagnostics.

- `dwarf_builder::build()`: central resolver for kernel, module, process, library, mark, function, PLT, and absolute statement probes.
  - Handles process path expansion, glob expansion, script interpreter expansion from `#!`, library fallback lookup, target PID probes, and kernel/user DWFL object selection.
  - Special-cases `kernel.statement(NUM).absolute` to avoid DWARF lookup.
  - Instantiates `sdt_query` for mark probes and `dwarf_query` for normal DWARF probes.

- `symbol_table` and `module_info`:
  - Build ELF symbol tables from `dwfl_module_getsym_info()` or older `dwfl_module_getsym()`.
  - Track functions by name/address plus globals and locals.
  - Handles PPC64 ELFv1 `.opd` function descriptor rejection.
  - `purge_syscall_stubs()` removes weak syscall aliases mapped to `sys_ni_syscall`.
  - `module_info::update_symtab()` reconciles DWARF function DIEs with ELF symbols and aliases.

- `uprobe_derived_probe_group`:
  - Emits runtime code for user probes through three backends:
    - utrace-based uprobes
    - inode-based uprobes
    - dyninst/stapdyn user-mode probes
  - Handles perf counter reads, SDT semaphores, task-finder integration, return probes, and BPF sorting metadata.

- `kprobe_derived_probe` / `kprobe_builder`:
  - Implements dwarfless `kprobe.*` support.
  - Supports function, module:function, call, return, maxactive, and absolute statement forms.
  - Uses `sess.kernel_functions` for direct or wildcard function matching.
  - Expands `@entry(...)` for return probes through `kprobe_var_expanding_visitor`.

- `hwbkpt_derived_probe` / `hwbkpt_builder`:
  - Implements hardware breakpoint probes via `kernel.data(...)` and `process.data(...)`.
  - Requires `CONFIG_PERF_EVENTS` and `CONFIG_HAVE_HW_BREAKPOINT`.
  - Explicitly rejects arm64 kernels.
  - Emits `perf_event` / `hw_breakpoint` based runtime declarations and init/exit calls.

- `tracepoint_derived_probe`, `tracepoint_query`, `tracepoint_builder`:
  - Discovers kernel tracepoints by compiling/querying synthetic tracequery modules from kernel trace headers.
  - Supports subsystem-qualified tracepoint syntax like `sched:sched_switch` when compatible mode allows it.
  - Builds arguments from DWARF function parameters or BPF tracepoint structs.
  - Emits per-header auxiliary C files to avoid trace header conflicts.
  - Registers/unregisters tracepoint callbacks with rollback on partial init failure.

- `tracepoint_extra_decls()`:
  - Large compatibility shim for kernel trace headers with missing forward declarations, include path quirks, and subsystem-specific build fixes.

- `register_standard_tapsets()`:
  - Registers built-in tapsets and probe patterns for process absolute uprobes, tracepoints, kprobes, hardware breakpoints, perf, Java, and Python.

- `all_session_groups()`:
  - Defines probe group emission/init/shutdown ordering. Comments note ordering requirements for begin/end probes, Python/procfs interaction, and task-finder users.

**Dependencies**

This code depends heavily on:

- elfutils/libdw/libdwfl APIs: `Dwfl_Module`, `Dwarf_Die`, `dwfl_module_getelf`, `dwfl_module_getsymtab`, `dwarf_child`, `dwarf_attr_die`, `gelf_getehdr`, ELF sections/data translation.
- SystemTap session infrastructure: `systemtap_session`, `probe`, `probe_point`, `derived_probe`, `derived_probe_group`, `dwflpp`, `dwarf_query`, `base_query`.
- Runtime code generation helpers: `translator_output`, `common_probe_entryfn_prologue`, `common_probe_entryfn_epilogue`, `common_probe_init`.
- Kernel/runtime support headers emitted into generated C: uprobes, inode uprobes, dyninst uprobes, perf events, hardware breakpoints, tracepoints.
- Filesystem/process helpers: `glob`, `stat`, `access`, `/proc/PID/exe`, `find_executable`, `resolve_path`, sysroot path helpers.

**Risks and Fragile Areas**

- ELF/SDT parsing is layout-sensitive. `.note.stapsdt` and `.probes` parsing uses raw offsets, class-specific address arrays, manual NUL checks, and section address arithmetic.
- SDT argument handling can silently shift from asm parsing to DWARF requirements; missing debuginfo changes probe derivation behavior.
- Path/glob expansion recursively calls `derive_probes()`, so correctness depends on escaping/unescaping glob characters and preserving optional-probe semantics.
- Tracepoint support has many kernel-version and header-layout compatibility hacks. `tracepoint_extra_decls()` is intentionally brittle and may need ongoing updates for new kernel headers.
- Generated C code paths differ significantly among utrace, inode uprobes, dyninst, BPF, and tracepoint modes, increasing backend divergence risk.
- Hardware breakpoint support has architecture/config constraints and currently rejects arm64.
- `symbol_table::get_first_func()` assumes `map_by_addr` is non-empty.
- Several comments mark unresolved issues: relocation basis, multiple semaphore addresses, race conditions during semaphore decrement, shared-library build-id handling, and BPF raw tracepoint argument limits.

**Study Notes**

Start by following the lifecycle:

1. `register_standard_tapsets()` binds user syntax to builders.
2. A builder such as `dwarf_builder`, `kprobe_builder`, `hwbkpt_builder`, or `tracepoint_builder` resolves a probe point into `derived_probe` objects.
3. Each derived probe joins a group through `join_group()`.
4. The group emits generated runtime C through `emit_module_decls/init/refresh/exit`.
5. `all_session_groups()` controls group ordering.

For this chunk, the densest integration points are `dwarf_builder::build()` for general DWARF/user probe resolution, `sdt_query` for SDT mark conversion, `uprobe_derived_probe_group` for backend-specific user-probe emission, and `tracepoint_builder` for synthetic tracequery module generation.
