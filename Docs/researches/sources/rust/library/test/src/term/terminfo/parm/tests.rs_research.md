# Research: sources/rust/library/test/src/term/terminfo/parm/tests.rs

## Purpose
Tests terminfo parameter expansion behavior.

## Important APIs/data structures
Uses `expand`, `Variables`, and numeric `Param` values from the parent module.

## Control flow
Tests call `expand` with capability byte strings and compare returned bytes or expected errors. Cases cover ANSI color snippets, integer constants, `%i`, stack failure conditions, bad parameters, comparisons, conditionals, and format patterns.

## Dependencies
Depends on the parent `parm.rs` module.

## Integration points
Protects the terminfo expansion used by colored terminal output in libtest formatters.

## Risks
The tests focus on numeric parameters because `Param` only has numbers. Additional terminfo features would need more coverage.

## Test/build signals
Passing these unit tests is the direct signal that `parm::expand` remains compatible with the supported terminfo subset.
