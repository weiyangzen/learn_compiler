# Research: sources/rust/compiler/rustc_const_eval/src/interpret/mod.rs

## Purpose

`mod.rs` is the public facade for the `rustc_const_eval::interpret` module. It declares the interpreter submodules and centralizes re-exports so downstream CTFE, const-prop, and Miri-facing code can import interpreter concepts from one namespace.

The file contains almost no runtime logic; its main role is API shaping. It chooses which implementation modules are private, which internals are visible only within the module, and which interpreter types become the supported surface for other compiler components.

## Important APIs/Data Structures

- Declared submodules include `call`, `cast`, `discriminant`, `eval_context`, `intern`, `intrinsics`, `machine`, `memory`, `operand`, `operator`, `place`, `projection`, `stack`, `step`, `traits`, `util`, `validity`, and `visitor`.
- `pub use rustc_middle::mir::interpret::*` brings core MIR interpretation primitives, such as allocation and scalar/pointer types, into this namespace.
- Public interpreter exports include `InterpCx`, `format_interp_error`, `Machine`, `MayLeak`, `RetagMode`, `ReturnAction`, `Memory`, `MemoryKind`, `AllocInfo`, `AllocKind`, `AllocRef`, `AllocRefMut`, `FnVal`, `Immediate`, `ImmTy`, `OpTy`, `MPlaceTy`, `MemPlaceMeta`, `PlaceTy`, `Writeable`, `OffsetMode`, `Projectable`, `Frame`, `FrameInfo`, `LocalState`, `ReturnContinuation`, `EnteredTraceSpan`, `CtfeValidationMode`, `RangeSet`, `RefTracking`, and `ValueVisitor`.
- Private or crate-visible imports include `Operand`, `MemPlace`, `Place`, `from_known_layout`, `mir_assign_valid_types`, and utility functions such as `create_static_alloc`.

## Control Flow

There is no execution control flow in this file. The compiler loads this module, registers child modules, and resolves names through the exported facade.

The effective flow is architectural: runtime methods are implemented as inherent `InterpCx` impls across submodules, while `mod.rs` collects the important types so those impl blocks can refer to each other through `super::{...}` and external users can import the curated API.

## Dependencies

- Depends on `rustc_middle::mir::interpret::*` as the foundational allocation, scalar, pointer, error, and provenance vocabulary.
- Depends on each declared sibling module compiling successfully.
- Establishes dependency direction for the listed source files: `memory.rs`, `operand.rs`, `place.rs`, `projection.rs`, `stack.rs`, `operator.rs`, and `step.rs` all rely on names re-exported or privately imported here.

## Integration Points

- External interpreter users import most public types through `rustc_const_eval::interpret`.
- Internal submodules use `super::{...}` names backed by this facade, which reduces long cross-module paths and keeps shared interpreter concepts centralized.
- `pub(crate)` utility exports connect interpretation code with other parts of `rustc_const_eval` without fully public exposure.
- Private `use` entries for `Operand`, `MemPlace`, and `Place` keep representation details available to sibling modules while preventing broader API leakage.

## Risks

- Adding a `pub use` here expands the interpreter API surface and can make representation details harder to change.
- Removing or privatizing a re-export can break downstream users that depend on the facade, including Miri-adjacent tooling noted in comments elsewhere.
- The broad `rustc_middle::mir::interpret::*` re-export may hide where low-level primitives actually originate.
- Because many sibling modules define `InterpCx` inherent methods, module declaration order and visibility choices affect name resolution even though this file has no direct logic.

## Test/Build Signals

- The primary signal is a successful compiler build: unresolved imports, visibility mistakes, or cyclic module assumptions fail quickly.
- API compatibility is exercised by any crate or rustc component importing interpreter types from this module.
- Since there is no runtime behavior here, behavioral regressions are usually detected in tests for the implementation modules whose types are exported here.
