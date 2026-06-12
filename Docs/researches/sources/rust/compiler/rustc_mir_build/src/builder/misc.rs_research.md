# Research: sources/rust/compiler/rustc_mir_build/src/builder/misc.rs

## Purpose
`builder/misc.rs` provides small shared MIR-builder helpers for creating temporaries, constants, `usize` values, and copy-or-move operands. These routines are intentionally generic and are used by many lowering paths rather than a specific expression or pattern form.

## Important APIs/Data Structures
- `Builder::temp()` appends a `LocalDecl` for a temporary of a given type and span, returning it as a `Place`.
- `Builder::literal_operand()` wraps a `Const` in a `ConstOperand` without user type annotation.
- `Builder::zero_literal()` creates a zero constant operand for bool, char, or integer-like types.
- `Builder::push_usize()` creates a `usize` temporary, assigns a constant `usize` value into it in the current block, and returns the place.
- `Builder::consume_by_copy_or_move()` decides whether a place should be consumed as `Operand::Copy` or `Operand::Move` based on whether its type is `Copy` modulo regions.

## Control Flow
`temp()` is the primitive helper: it pushes a new local declaration and returns `Place::from(local)`. It does not schedule cleanup, so callers must schedule drops after initialization when required. `literal_operand()` and `zero_literal()` are constant construction conveniences. `push_usize()` combines `temp()` with `cfg.push_assign_constant()` to materialize a `usize` value in MIR. `consume_by_copy_or_move()` queries trait selection through the inference context and returns the appropriate operand form for the place type.

## Dependencies
- MIR structures from `rustc_middle::mir`, including `LocalDecl`, `Place`, `Operand`, `Const`, `ConstOperand`, and `SourceInfo`.
- Type data from `rustc_middle::ty`, including `Ty`, `TypingEnv::fully_monomorphized()`, and target `usize`.
- `rustc_trait_selection::infer::InferCtxtExt` for `type_is_copy_modulo_regions`.
- The shared `Builder` fields `local_decls`, `cfg`, `tcx`, `infcx`, and `param_env`.

## Integration Points
- Match lowering uses `temp()` for discriminants, comparison results, deref receiver references, fake values, and scalar transmutation temporaries.
- Slice-length tests use `push_usize()` to materialize expected lengths.
- Pattern binding uses `consume_by_copy_or_move()` when by-value bindings are initialized from matched places.
- Expression lowering and constant lowering can reuse `literal_operand()` and `zero_literal()` for MIR operands without user type annotations.

## Risks
- `temp()` explicitly does not schedule cleanup; callers that create initialized drop-requiring temporaries must schedule appropriate drops elsewhere.
- `zero_literal()` assumes zero is a valid literal for the requested bool, char, or integer-like type.
- `consume_by_copy_or_move()` depends on the builder's inference context and parameter environment; wrong `Copy` classification would change move semantics.
- `push_usize()` assigns into a temporary immediately, so the returned place is initialized only if the insertion block remains reachable and well-terminated.

## Test/Build Signals
- Build signals include type errors in constructed constants, invalid local declarations, or MIR validation errors around uninitialized temporaries.
- Pattern and expression tests that distinguish copy from move semantics exercise `consume_by_copy_or_move()`.
- Slice-pattern tests exercise `push_usize()`.
- MIR dumps can show whether temporaries are created with expected types and spans.
