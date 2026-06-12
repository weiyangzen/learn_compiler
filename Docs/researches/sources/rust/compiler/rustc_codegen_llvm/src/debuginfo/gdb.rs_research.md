# Research: sources/rust/compiler/rustc_codegen_llvm/src/debuginfo/gdb.rs

## Purpose

This file emits and preserves the `.debug_gdb_scripts` section that tells GDB how to load Rust pretty printers and crate-provided GDB debugger visualizers.

## Important APIs/Data Structures

`needs_gdb_debug_scripts_section` decides whether the section should be emitted. `get_or_insert_gdb_debug_scripts_section_global` creates the section global or returns the existing one. `insert_reference_to_gdb_debug_scripts_section_global` inserts a volatile load so the linker keeps the global alive.

The section global is named `__rustc_debug_gdb_scripts_section__` and contains a byte protocol understood by GDB: a standard pretty-printer file entry plus inline visualizer entries from `#[debugger_visualizer]`.

## Control Flow

When insertion is requested, the module first checks whether GDB scripts are needed. If so, it obtains the section global and emits a volatile one-byte load with byte alignment to force a reference.

Global creation starts by checking whether the named global already exists. On first creation, it builds section contents with the standard Rust pretty-printer loader, then appends transitive GDB visualizers collected from the crate graph. The global is defined as a constant byte array in `.debug_gdb_scripts`, given `LinkOnceODR` linkage, global unnamed address, and alignment 1.

Emission is enabled only when debuginfo is not `None`, the target opts into GDB script emission, and the crate type is a leaf output such as executable, dylib, cdylib, staticlib, or sdylib.

## Dependencies

The module depends on debugger visualizer collection from `rustc_codegen_ssa`, HIR debugger visualizer attributes, crate type/session configuration, LLVM global APIs, and local `Builder`/`CodegenCx` helpers.

## Integration Points

`debuginfo::finalize` inserts the section during debug finalization. `Builder` also exposes `insert_reference_to_gdb_debug_scripts_section_global` through the debug builder trait.

## Risks

Emitting this section for rlibs could create ODR violations because different rlibs may contain different inline visualizers. Missing the volatile reference can allow linker garbage collection. Incorrect byte formatting can make GDB reject or ignore visualizers.

## Test/Build Signals

Leaf crate builds with debuginfo should contain `.debug_gdb_scripts`. Rlibs and proc macros should not. GDB should load Rust pretty printers and crate-specific inline visualizers without section-size warnings.
