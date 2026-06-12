# Research: sources/rust/src/tools/rust-analyzer/crates/parser/test_data/parser/ok/0048_compound_assignment.rs

## Purpose
Parser top-level fixture for accepted syntax around `0048 compound assignment`. It gives the grammar harness concrete Rust syntax to parse and snapshot.

## Important APIs/Data Structures
No exported API; the fixture is data consumed by `TopEntryPoint::SourceFile` through helpers in `tests.rs`. Paired artifacts: `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/parser/ok/0048_compound_assignment.rast` parser/lexer snapshot expectation.

## Control Flow
The shared parser harness reads the file, lexes it with `LexedStr`, converts to `Input`, parses via `TopEntryPoint::SourceFile`, reinserts trivia with `intersperse_trivia`, and compares the rendered tree/errors. Sample content:

```rust
// https://github.com/rust-lang/rust-analyzer/pull/983

fn compound_assignment() {
    let mut a = 0;
    a += 1;
    a -= 2;
    a *= 3;
    a %= 4;
    a /= 5;
    a |= 6;
    a &= 7;
    a ^= 8;
    a <= 9;
    a >= 10;
    a >>= 11;
    a <<= 12;
}
```

## Dependencies
`tests.rs`, `test_data/generated/runner.rs` for inline fixtures, `LexedStr`, `Input`, `TopEntryPoint`, grammar modules, and adjacent `.rast` snapshots.

## Integration Points
Represents a focused regression case for parser grammar, recovery, trivia placement, and syntax-kind output. Inline fixtures are usually generated from `// test` comments in grammar modules.

## Risks
Grammar recovery changes can move error nodes or consume different trivia while still accepting the source. Fixture names describe intent, but the `.rast` snapshot is the precise oracle.

## Test/Build Signals
Run parser crate tests; this fixture should parse without parser errors and match the ok snapshot.
