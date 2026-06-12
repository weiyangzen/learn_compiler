# Research: sources/rust/tests/ui/const_prop/ice-type-mismatch-when-copying-112824.rs

## Purpose
This Rust UI test covers MIR constant propagation behavior for `ice type mismatch when copying 112824`. It is scoped to `sources/rust/tests/ui/const_prop` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `struct Opcode` is declared in `pub struct Opcode(pub u8);`.
- `struct Opcode2` is declared in `pub struct Opcode2(&'a S);`.
- `impl` block exercises trait/type behavior through `impl Opcode2 {`.
- `const OP2` is declared in `pub const OP2: Opcode2 = Opcode2(Opcode(0x1));`.
- `fn example2` is declared in `pub fn example2(msg_type: Opcode2) -> impl FnMut(&[u8]) {`.
- `fn main` is declared in `pub fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- match expressions test pattern, discriminant, or value selection behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `copying!`.
- uses macro invocation `unimplemented!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- MIR const-prop optimizations must not turn a regression test into an ICE or miscompile.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR use of undeclared lifetime name `'a``; `//~^^ ERROR cannot find type `S` in this scope`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
