# Research: sources/rust/tests/incremental/ich_method_call_trait_scope.rs

## Purpose
Check that the hash for a method call is sensitive to the traits in scope.

## Important APIs/Data Structures
- `fn test`
- `trait Trait1`
- `fn method`
- `trait Trait2`
- `fn bar`
- `fn baz`
- `fn main`
- `mod mod3`
- `impl Trait1 for ()`
- `impl Trait2 for ()`

## Control Flow
- `cfg` appears 4 times
- `rustc_clean` appears 2 times
- `for` appears 3 times
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use Trait1`
- `use Trait2`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: rpass1 rpass2`; `compile-flags: -Z query-dep-graph`; `ignore-backends: gcc`.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- Reuse assertions are coupled to rustc query or codegen partition names.

## Test/Build Signals
- directive `revisions: rpass1 rpass2`
- directive `compile-flags: -Z query-dep-graph`
- directive `ignore-backends: gcc`
- feature gates: `rustc_attrs`
- contains 2 `#[rustc_clean]` assertions

