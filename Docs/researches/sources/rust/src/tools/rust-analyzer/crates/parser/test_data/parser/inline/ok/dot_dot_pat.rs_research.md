# Research: sources/rust/src/tools/rust-analyzer/crates/parser/test_data/parser/inline/ok/dot_dot_pat.rs

## Purpose
Parser inline generated fixture for accepted syntax around `dot dot pat`. It gives the grammar harness concrete Rust syntax to parse and snapshot.

## Important APIs/Data Structures
No exported API; the fixture is data consumed by `TopEntryPoint::SourceFile` through helpers in `tests.rs`. Paired artifacts: `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/parser/inline/ok/dot_dot_pat.rast` parser/lexer snapshot expectation.

## Control Flow
The shared parser harness reads the file, lexes it with `LexedStr`, converts to `Input`, parses via `TopEntryPoint::SourceFile`, reinserts trivia with `intersperse_trivia`, and compares the rendered tree/errors. Sample content:

```rust
fn main() {
    let .. = ();
    //
    // Tuples
    //
    let (a, ..) = ();
    let (a, ..,) = ();
    let Tuple(a, ..) = ();
    let Tuple(a, ..,) = ();
    let (.., ..) = ();
    let Tuple(.., ..) = ();
    let (.., a, ..) = ();
    let Tuple(.., a, ..) = ();
    //
    // Slices
    //
    let [..] = ();
    let [head, ..] = ();
    let [head, tail @ ..] = ();
    let [head, .., cons] = ();
    let [head, mid @ .., cons] = ();
    let [head, .., .., cons] = ();
    let [head, .., mid, tail...
```

## Dependencies
`tests.rs`, `test_data/generated/runner.rs` for inline fixtures, `LexedStr`, `Input`, `TopEntryPoint`, grammar modules, and adjacent `.rast` snapshots.

## Integration Points
Represents a focused regression case for parser grammar, recovery, trivia placement, and syntax-kind output. Inline fixtures are usually generated from `// test` comments in grammar modules.

## Risks
Grammar recovery changes can move error nodes or consume different trivia while still accepting the source. Fixture names describe intent, but the `.rast` snapshot is the precise oracle.

## Test/Build Signals
Run parser crate tests; this fixture should parse without parser errors and match the ok snapshot.
