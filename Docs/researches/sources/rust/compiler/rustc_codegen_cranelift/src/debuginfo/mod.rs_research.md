# Research: sources/rust/compiler/rustc_codegen_cranelift/src/debuginfo/mod.rs

## Purpose
This is the root debuginfo module. It constructs the DWARF compilation unit, manages namespaces and source files, defines function/static DIEs, owns global range lists, and re-exports debug relocation, type, and unwind helpers.

## Important APIs and Data Structures
- `producer` builds the compiler producer string including rustc and Cranelift versions.
- `DebugContext` owns DWARF unit state, endian/encoding, source-file cache, namespace map, array-size type, stack pointer register, and embed-source setting.
- `FunctionDebugContext` stores the function DIE ID, default function source location, and source-location set.
- `DebugContext::new` initializes the DWARF unit and returns `None` when debuginfo is disabled or unsupported.
- `item_namespace` creates nested `DW_TAG_namespace` DIEs.
- `define_function` creates function/subprogram DIEs.
- `define_static` creates static-variable DIEs.
- `FunctionDebugContext::finalize` attaches line info and function ranges.

## Control Flow
Initialization rejects no-debug, forced-disabled, and Windows-like targets. It chooses DWARF version, adjusts Darwin defaults, configures endian/address size, selects stack pointer register by architecture, creates a gimli `DwarfUnit`, fills root DIE attributes, configures the line program, and optionally creates an array size base type. Function definition resolves namespace, Rust item name/generic arguments, linkage name, declaration location, return type, and external flag, then returns a per-function context. Finalization creates line rows, appends the function range, and patches low/high PC attributes.

## Dependencies
The module depends on gimli writers, rustc session/debug options, source-map path remapping, rustc type names and def metadata, Cranelift target ISA data, and sibling modules `emit`, `line_info`, `types`, `object`, `gcc_except_table`, and `unwind`.

## Integration Points
`base.rs` creates a function debug context before MIR lowering and finalizes it after module compilation. Static codegen can call `define_static`. Final object emission uses `emit.rs`, while unwind emission uses `unwind.rs`. Type DIEs are produced through `types.rs`.

## Risks
The module currently disables debuginfo on Windows-like targets. Stack pointer register support is limited to AArch64, RISC-V64, and x86_64; other architectures get an invalid placeholder. Full type support is incomplete and delegated to placeholders. DWARF version choices, especially Darwin DWARF 4 behavior, affect debugger compatibility.

## Test/Build Signals
Run debuginfo tests for function names, linkage names, namespaces, static variables, line tables, stepping, and object emission on supported targets. Debugger failure to find functions/statics or malformed DWARF warnings are key signals.
