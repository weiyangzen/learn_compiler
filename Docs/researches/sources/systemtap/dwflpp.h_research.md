# Research: sources/systemtap/dwflpp.h

Source group: `group-007648-abeaa8885c1d`
Grouped report: `Docs/researches/groups/group-007648-abeaa8885c1d_research.md`

## `sources/systemtap/dwflpp.h`

- Purpose: declares the `dwflpp` interface, its cache/container types, and related metadata structs used to query DWARF/ELF information for SystemTap probe translation.
- Important symbols:
  - Core structs: `module_info`, `module_cache`, `base_func_info`, `func_info`, and `inline_instance_info`.
  - Main class: `dwflpp`, which exposes module/CU/function focus management, iteration APIs, type/location resolution, line matching, blocklist checks, relocation, and compiler/debug-info heuristics.
  - Public enums: `lineno_t` controls source-line matching mode (`ABSOLUTE`, `RELATIVE`, `WILDCARD`, `ENUMERATED`); `info_status` tracks DWARF/symtab availability.
  - Internal cache typedefs model the repository’s main lookup strategy: CU lists per `Dwarf*`, functions per CU/module, inline/call-site indexes, DIE-parent maps, source-file line caches, and entry-PC sets.
- Dependencies/configuration:
  - Includes project headers for config, DWARF wrappers, elaboration/session state, setupdwfl, and string interning.
  - Depends on elfutils C APIs and POSIX regex types.
  - Defines compatibility constants for `EM_AARCH64` and `EM_RISCV`, plus a `write_uleb128` macro for ABI-style encoding.
- Integration role: this header is the contract between DWARF lookup code and the rest of SystemTap. The templated `iterate_over_*` wrappers provide type-safe callback adaptation on top of `void*`-style elfutils callback conventions, making `dwflpp` the reusable façade other translator components call into.
- Risks:
  - The class exposes mutable “current focus” state (`module`, `cu`, `function`, `module_name`, `function_name`), so callers must obey sequencing assumptions not enforced by the type system.
  - Ownership is non-obvious: many caches store raw pointers and `module_info*`, implying destructor discipline matters.
  - Several private helpers are large semantic building blocks (`translate_*`, `find_variable_and_frame_base`, `get_cfa_ops`) but are only constrained by conventions, not narrower interfaces.
- Study notes:
  - Start with the public API groups: setup/focus, iteration, source-line resolution, local/return/pointer resolution, and blocklisting.
  - Then map the private members to those APIs: each cache typedef corresponds to a specific expensive DWARF traversal optimized in the implementation.
  - The header makes clear that `dwflpp` is not just a reader; it also prepares translated `location` programs for later code generation/execution.
