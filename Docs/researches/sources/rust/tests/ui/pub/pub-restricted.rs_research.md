# Research: sources/rust/tests/ui/pub/pub-restricted.rs
## Purpose
This file is a visibility and public interface UI test for `pub restricted`. It records compiler behavior for this focused source fixture. The leading source comment notes: `test multichar names`.

## Important APIs/Data Structures
- declares `afn`
- declares `bfn`
- declares `cfn`
- declares `privfn`
- declares `foo`
- declares `bar`
- declares `qux`
- declares `Foo`
- declares `main`
- declares `xyz`

## Control Flow
- The file drives behavior through main function.
- Primary callable bodies include: `afn`, `bfn`, `cfn`, `privfn`, `foo`, `bar`, `qux`, `main`, `xyz`.

## Dependencies
- No external dependency is visible in the listed source beyond the Rust standard/prelude context and compiletest harness.

## Integration Points
- Integrated as a standalone Rust UI fixture with behavior inferred from code and inline annotations.

## Risks
- Visibility diagnostics depend on precise privacy reachability and path-resolution wording.

## Test/Build Signals
- Inline diagnostic expectation: `pub (a) fn afn() {} //~ ERROR incorrect visibility restriction`
- Inline diagnostic expectation: `pub (b) fn bfn() {} //~ ERROR incorrect visibility restriction`
- Inline diagnostic expectation: `pub (crate::a) fn cfn() {} //~ ERROR incorrect visibility restriction`
- Inline diagnostic expectation: `pub (a) invalid: usize, //~ ERROR incorrect visibility restriction`
- Inline diagnostic expectation: `pub (in crate::x) non_parent_invalid: usize, //~ ERROR visibilities can only be restricted`
- Inline diagnostic expectation: `pub (xyz) fn xyz() {} //~ ERROR incorrect visibility restriction`
- Source size: 31 lines; non-comment Rust tokens are present in this listed file only.
