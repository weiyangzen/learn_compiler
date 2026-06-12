# Research: sources/rust/compiler/rustc_codegen_cranelift/src/debuginfo/object.rs

## Purpose
This module adapts cg_clif's debug-section and relocation abstraction to `cranelift_object::ObjectProduct`. It knows how to add DWARF/EH sections and convert collected `DebugReloc`s into object relocations.

## Important APIs and Data Structures
- `WriteDebugInfo` is a trait with `add_debug_section` and `add_debug_reloc`.
- The `ObjectProduct` implementation returns a pair of object section ID and section-symbol ID for each debug section.
- `add_debug_section` handles `.eh_frame`, Mach-O debug section naming, section kinds, and alignment.
- `add_debug_reloc` resolves section, function, and data relocation targets.

## Control Flow
Debug sections are inserted into standard EH-frame or debug segments. Mach-O section names replace `.` with `__`, and string sections get `DebugString` kind. Relocations resolve either a target debug section symbol or a function/data symbol encoded by `DebugRelocName::Symbol`. If requested, function/data symbols are converted to section symbols plus offsets. The object writer then receives a generic relocation with kind, encoding, size, and addend.

## Dependencies
The module depends on Cranelift module IDs, `ObjectProduct`, the `object` crate write APIs, and `DebugReloc`/`DebugRelocName` from `debuginfo::emit`.

## Integration Points
`emit.rs` and `unwind.rs` call this trait when writing debug sections and EH-frame relocations into final objects. It is the final bridge between gimli's symbolic relocation model and object-file relocation records.

## Risks
Object-format differences matter, especially Mach-O section naming and whether relocations should target section symbols. The high-bit distinction between function and data IDs must match `emit.rs`. Incorrect relocation sizes or addends can produce unusable DWARF or unwind data.

## Test/Build Signals
Validate produced ELF/Mach-O objects with debug sections, relocations against functions/data, and `.eh_frame`. Object-tool relocation dumps and debugger/unwinder behavior are useful signals.
