# Research: sources/rust/compiler/rustc_codegen_ssa/src/traits/debuginfo.rs

## Purpose
This file defines backend hooks for function, variable, vtable, location, and finalization debug information.

## Important APIs/data structures
`DebugInfoCodegenMethods` creates vtable debug info, function debug contexts, function scopes, locations, file-extended scopes, debug variables, and finalizes debug info. `DebugInfoBuilderMethods` emits variable address/value records, sets/clears debug locations, inserts GDB script references, sets backend value names, and annotates copy/move operations. It uses `FunctionDebugContext`, `VariableKind`, `DIScope`, `DILocation`, `DIVariable`, `FnAbi`, `Span`, `SourceFile`, and byte `Size` ranges.

## Control flow
Function codegen asks the backend for a debug context and scopes, statement codegen sets locations and records local values, and finalization flushes backend debug metadata. Builder hooks distinguish address-based and value-based variable descriptions and support fragments plus indirect offsets.

## Dependencies
Dependencies include MIR bodies, type metadata, spans/source files, ABI signatures, trait object debug metadata, and local backend debug associated types.

## Integration points
`BuilderMethods` inherits `DebugInfoBuilderMethods`, while codegen contexts implement `DebugInfoCodegenMethods`. `statement.rs` and MIR debuginfo helpers rely on these hooks when introducing locals, poisoning optimized-out values, and tracking source locations.

## Risks
Fragment ranges and indirect offsets must match backend debug-info semantics. Inlined locations and file-extended scopes can be wrong if spans are mishandled. Debug hooks should not affect generated program semantics but can break debugger quality or object validity.

## Test/build signals
Signals include debuginfo compiletest suites, debugger integration tests, variable fragment tests, inlining/source-location tests, vtable debug tests, and object validation for emitted debug sections.
