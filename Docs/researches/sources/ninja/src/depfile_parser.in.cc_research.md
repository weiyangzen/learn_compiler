# Research: sources/ninja/src/depfile_parser.in.cc

## Purpose

`depfile_parser.in.cc` is the re2c source template for the generated `depfile_parser.cc`. It defines the scanner rules for Ninja's compiler depfile parser in a maintainable form.

## Important APIs and Data Structures

- It implements the same public `DepfileParser` constructor and `Parse()` method as the generated file.
- The re2c block defines tokens for NUL, newline, escaped spaces, escaped hashes, escaped colons, doubled dollars, line continuations, plain filename spans, and fallback characters.
- The outer parser state tracks target-vs-input parsing, malformed input poisoning, and in-place output pointers.

## Control Flow

The hand-written outer loop establishes buffer pointers and per-token state, then delegates token recognition to the re2c scanner block. Scanner actions either copy spans, de-escape characters into the output pointer, break on token boundaries, or mark rule-ending newlines. After each token, the outer logic strips a target colon, records an output or input, deduplicates repeated entries, and validates suspicious `-MP` patterns.

## Dependencies

The template includes `depfile_parser.h`, `util.h`, and `<algorithm>`. Regeneration requires re2c using the directives embedded in the scanner block.

## Integration Points

This file is the authoritative source for parser behavior; `depfile_parser.cc` should be regenerated from it. Functional tests target the generated parser but should be updated with any semantic changes made here.

## Risks

Changing scanner regexes can subtly affect escaping, CRLF handling, Windows drive paths, and `-MP` compatibility. Because the parser writes into the input buffer, scanner actions must keep `in`, `out`, and `filename` pointer invariants correct. Divergence between this file and generated `depfile_parser.cc` is a maintenance risk.

## Test and Build Signals

After editing this file, regenerate `depfile_parser.cc`, build the unit tests, and run `depfile_parser_test.cc` coverage. Performance-sensitive scanner changes should also be checked with `depfile_parser_perftest.cc`.
