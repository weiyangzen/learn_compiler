# Research: sources/ninja/src/parser.cc

## Purpose
Implements shared parser file-loading and token-expectation helpers used by concrete Ninja parsers.

## Important APIs/Data Structures
- `Parser::Load` reads a file and delegates to virtual `Parse`.
- `Parser::ExpectToken` verifies the next lexer token and formats contextual errors.
- `METRIC_RECORD_IF` records top-level parse time.

## Control Flow
`Load` avoids double-counting nested includes by recording metrics only when no parent lexer is supplied. It reads file contents through `FileReader`; on failure it prefixes `"loading '<file>':"` and, for includes, asks the parent lexer to attach location context. `ExpectToken` reads one token and either succeeds or reports expected/got text plus token-specific hints.

## Dependencies
Depends on `parser.h`, `disk_interface.h` for `FileReader`, and `metrics.h`.

## Integration Points
`ManifestParser` inherits this base. Include/subninja errors flow through `Load` and parent lexer context.

## Risks
The base assumes file contents are suitable for lexer scanning. Parent-error wrapping changes diagnostics and must remain stable for tests.

## Test/Build Signals
`manifest_parser_test.cc` missing-input and broken-include cases exercise this layer.
