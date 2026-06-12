# Research: sources/rust/src/tools/rust-analyzer/crates/parser/test_data/parser/ok/0020_type_param_bounds.rs

## Purpose
Parser top-level fixture for accepted syntax around `0020 type param bounds`. It gives the grammar harness concrete Rust syntax to parse and snapshot.

## Important APIs/Data Structures
No exported API; the fixture is data consumed by `TopEntryPoint::SourceFile` through helpers in `tests.rs`. Paired artifacts: `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/parser/ok/0020_type_param_bounds.rast` parser/lexer snapshot expectation.

## Control Flow
The shared parser harness reads the file, lexes it with `LexedStr`, converts to `Input`, parses via `TopEntryPoint::SourceFile`, reinserts trivia with `intersperse_trivia`, and compares the rendered tree/errors. Sample content:

```rust
struct A<T>;
struct B<T:>;
struct C<T: 'a>;
struct D<T: 'a + >;
struct E<T: 'a + 'd >;
struct F<T: 'a + 'd + Clone>;
struct G<T: Clone + Copy>;
struct H<T: ::Foo + self::Bar + 'a>;
struct I<T:, U:,>;
struct K<'a: 'd, 'd: 'a + 'b, T: 'a + 'd + Clone>;
```

## Dependencies
`tests.rs`, `test_data/generated/runner.rs` for inline fixtures, `LexedStr`, `Input`, `TopEntryPoint`, grammar modules, and adjacent `.rast` snapshots.

## Integration Points
Represents a focused regression case for parser grammar, recovery, trivia placement, and syntax-kind output. Inline fixtures are usually generated from `// test` comments in grammar modules.

## Risks
Grammar recovery changes can move error nodes or consume different trivia while still accepting the source. Fixture names describe intent, but the `.rast` snapshot is the precise oracle.

## Test/Build Signals
Run parser crate tests; this fixture should parse without parser errors and match the ok snapshot.
