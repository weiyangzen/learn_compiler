# Research: sources/rust/tests/ui/self/arbitrary-self-from-method-substs-ice.rs
## Purpose
This listed file exercises arbitrary self type receiver typing, method lookup, and diagnostics for `arbitrary-self-from-method-substs-ice`. In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `Foo`
- impl block
- const `FOO`
- const `BAR`
- fn `main`

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.

## Dependencies
- Imports: `std::ops::Deref`.

## Integration Points
- Integration is mainly through the UI test harness: rustc compiles the file and compares emitted diagnostics, output, or exit status with checked expectations.

## Risks
- Arbitrary-self-type tests are sensitive to receiver candidate ordering, deref search, and diagnostic wording.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `The same as the non-ICE test, but const eval will run typeck of`, ``get` before running wfcheck (as that may in itself trigger const`, `eval again, and thus cause bogus cycles). This used to ICE because`, `we asserted that an error had already been emitted.`.
- Inline diagnostic expectation markers: 3.
- Source size: 28 line(s), 741 byte(s), from the listed file only.
