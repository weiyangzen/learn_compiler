# Research: sources/rust/tests/ui/extern/foreign-fn-pattern-error-10877.rs

## Purpose
This report covers only the listed source file. The file checks that patterns are rejected in foreign function parameter declarations.

## Important APIs/Data Structures
Key source-level items detected:
- `struct Foo {`
- `fn foo(1: ());`
- `fn bar((): isize);`
- `fn baz(Foo { x }: isize);`
- `fn qux((x, y): ());`
- `fn this_is_actually_ok(a: usize);`
- `fn and_so_is_this(_: usize);`
- `fn main() {}`
Expected diagnostic markers include:
- `//~^ ERROR: patterns aren't allowed in foreign function declarations`
- `//~^ ERROR: patterns aren't allowed in foreign function declarations`
- `//~^ ERROR: patterns aren't allowed in foreign function declarations`
- `//~^ ERROR: patterns aren't allowed in foreign function declarations`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (4 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- No explicit compiletest header directive; result is inferred from embedded error annotations or default UI behavior.
- Diagnostic markers counted in source: errors/explicit error text=4, warnings=0, notes/help=0.
