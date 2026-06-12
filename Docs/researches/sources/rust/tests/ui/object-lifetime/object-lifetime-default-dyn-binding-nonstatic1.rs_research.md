# Research: sources/rust/tests/ui/object-lifetime/object-lifetime-default-dyn-binding-nonstatic1.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Test that `dyn Bar<Item = XX>` uses `'static` as the default object lifetime bound for the type `XX`. Here, we should default to `dyn Bar + 'static`, but the current
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `item`, `is_static`, `bar`, `main`.
- Traits: `Foo`, `Bar`.
- Type aliases: `Item`.
- Impl blocks under test: `impl Foo<'_> for T`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Standard/core library touchpoints include `Box`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR cannot deduce the lifetime bound for this trait object type`.
