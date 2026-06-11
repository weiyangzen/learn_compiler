# Research: sources/systemtap/bpf-translate.cxx

Source group: `group-007645-5248e495df79`
Grouped report: `Docs/researches/groups/group-007645-5248e495df79_research.md`

## `sources/systemtap/bpf-translate.cxx`
- Purpose: implements the SystemTap BPF translation pass. It lowers elaborated AST/probe bodies into an internal BPF IR (`program`, `block`, `insn`), then serializes that IR plus map metadata into a relocatable ELF eBPF object.
- Important symbols:
  - `side_effects_visitor`: classifies expressions with side effects; used to optimize ternary lowering.
  - `init_block`: synthesizes assignments for global `pe_long` initializers so BEGIN-style execution can initialize globals.
  - `bpf_unparser`: the core lowering visitor. It handles statements/expressions, stack/temp allocation, map accesses, string transport, helper calls, try/catch wiring, and embedded BPF assembly.
  - `translate_globals`: assigns SystemTap globals/arrays/stats to BPF map definitions and indexes.
  - `BPF_Output`, `BPF_Section`, `BPF_Symbol`: ELF writer layer over `libelf`, including map sections, relocation sections, symbols, version/license metadata, interned strings/aggregates, and foreach metadata.
  - `translate_bpf_pass`: top-level entry point; sorts probe groups, translates each probe program, emits ELF sections, and writes the final module file.
- Configuration and compatibility:
  - Uses `libdwelf` string-table APIs when elfutils >= 0.167, otherwise falls back to unsupported `libebl` APIs.
  - Defines `EM_BPF` and `R_BPF_MAP_FD` if missing from headers.
  - Reads resource constraints from `session->c_macros`; visible logic only uses `MAXERRORS`.
  - Distinguishes `target_kernel_bpf` vs `target_user_bpfinterp`; several features are userspace-only (`for`, `foreach`, `sprintf`, stat extraction, concatenation in kernel probes).
- Data/model conventions:
  - Scalars use array maps indexed by a synthetic integer slot; arrays use hash maps with stacked composite keys.
  - Stats aggregates are expanded into multiple per-field maps (`count`, `sum`, etc.), with helper sections `stapbpf_aggregates` and `stapbpf_foreach_loop_info` for runtime/userspace interpretation.
  - Strings are fixed-width `BPF_MAXSTRINGLEN` values; map keys are zero-padded explicitly.
  - Print/error transport is implemented with `perf_event_output` messages rather than direct printing.
- Embedded assembly subsystem:
  - `parse_asm_stmt` and `parse_asm_opcode` parse a permissive mini-assembler supporting labels, `alloc`, `call`, `jump_to_catch`, `register_error`, `terminate`, and raw opcodes.
  - `emit_asm_opcode` maps parsed statements to IR, with explicit register/immediate validation and jump target resolution.
  - Integration point is `visit_embeddedcode`, which first builds label/basic-block structure, then emits instructions.
- Dependencies and integration role:
  - Depends on SystemTap AST/semantic/session infrastructure (`parse.h`, `staptree.h`, `elaborate.h`, `session.h`, `tapsets.h`) and BPF internals (`bpf-internal.h`, `bpf-shared-globals.h`).
  - Emits files consumed by `stapbpf` runtime: maps, interned strings, aggregate metadata, transport sections, and probe code sections named like `stap_begin`, `stap_end`, or probe-specific section names.
- Risks and visible sharp edges:
  - Many code paths intentionally throw `SEMANTIC_ERROR` for unsupported features: histograms, many stat ops, recursion, some loops in kernel BPF, sorted stat foreach, raw stats printing, several expression kinds.
  - The embedded asm parser is intentionally “lenient”; whitespace/comment/string handling is permissive, which raises maintenance and diagnostics risk.
  - `parse_asm_opcode` has a suspicious `BPF_CALL_ARI2 && args.size() == 2` branch that reads `args[2]`; this looks like an out-of-bounds bug in the visible code.
  - `emit_asm_arg` creates synthetic `vardecl` objects for unknown `$name` temporaries and never frees them here.
  - `visit_next_statement` jumps to `exit_block` directly rather than `get_exit_block()`, so correctness depends on prior initialization of that member.
  - String-copy logic documents overlap as unsupported; stack/temp-space interactions around transport messages are also called out as a hack.
- Study notes:
  - Read this file as three layers: AST lowering (`bpf_unparser`), map/global layout (`translate_globals`), ELF emission (`output_*` + `BPF_Output`).
  - Control-flow lowering is block-based; `emit_cond`, `emit_jmp`, `get_ret0_block`, and `get_exit_block` are the key primitives.
  - For semantics of stats/foreach/transport, the section names and helper message enums are the ABI surface worth tracking.
