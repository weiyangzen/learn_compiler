# Research: sources/rust/tests/incremental/issue-96319-coinductive-cycle.rs

## Purpose
Incremental compiler regression fixture for `issue-96319-coinductive-cycle`.

## Important APIs/Data Structures
- `struct Stmt`
- `struct LintTag`
- `enum StmtKind`
- `struct If`
- `struct Return`
- `struct Function`
- `fn start_late_pass`
- `fn spawn`
- `fn main`

## Control Flow
- `cfg` appears 2 times
- `async` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- No external crate dependency is declared in this source file.
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `edition:2018`; `revisions: rpass1 rpass2`; `ignore-backends: gcc`.
- `main` is used as the driver that forces the relevant queries or runtime-shaped compilation path.

## Risks
- The fixture is compact, so simplifying names, cfgs, or type relationships can erase the original regression shape.

## Test/Build Signals
- directive `edition:2018`
- directive `revisions: rpass1 rpass2`
- directive `ignore-backends: gcc`

