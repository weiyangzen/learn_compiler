# Research: sources/rust/src/tools/rust-analyzer/crates/parser/test_data/parser/ok/0045_block_attrs.rs

## Purpose
Parser top-level fixture for accepted syntax around `0045 block attrs`. It gives the grammar harness concrete Rust syntax to parse and snapshot.

## Important APIs/Data Structures
No exported API; the fixture is data consumed by `TopEntryPoint::SourceFile` through helpers in `tests.rs`. Paired artifacts: `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/parser/ok/0045_block_attrs.rast` parser/lexer snapshot expectation.

## Control Flow
The shared parser harness reads the file, lexes it with `LexedStr`, converts to `Input`, parses via `TopEntryPoint::SourceFile`, reinserts trivia with `intersperse_trivia`, and compares the rendered tree/errors. Sample content:

```rust
fn inner() {
    #![doc("Inner attributes allowed here")]
    //! As are ModuleDoc style comments
    {
        #![doc("Inner attributes are allowed in blocks used as statements")]
        #![doc("Being validated is not affected by duplicates")]
        //! As are ModuleDoc style comments
    };
    {
        #![doc("Inner attributes are allowed in blocks when they are the last statement of another block")]
        //! As are ModuleDoc style comments
    }
}

fn outer() {
    let _ = #[doc("Oute...
```

## Dependencies
`tests.rs`, `test_data/generated/runner.rs` for inline fixtures, `LexedStr`, `Input`, `TopEntryPoint`, grammar modules, and adjacent `.rast` snapshots.

## Integration Points
Represents a focused regression case for parser grammar, recovery, trivia placement, and syntax-kind output. Inline fixtures are usually generated from `// test` comments in grammar modules.

## Risks
Grammar recovery changes can move error nodes or consume different trivia while still accepting the source. Fixture names describe intent, but the `.rast` snapshot is the precise oracle.

## Test/Build Signals
Run parser crate tests; this fixture should parse without parser errors and match the ok snapshot.
