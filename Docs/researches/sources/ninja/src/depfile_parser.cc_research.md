# Research: sources/ninja/src/depfile_parser.cc

## Purpose

`depfile_parser.cc` is the generated C++ implementation of Ninja's GCC/Clang make-style depfile parser. It extracts output targets and input dependencies while handling the escaping patterns emitted by compilers.

## Important APIs and Data Structures

- `DepfileParser::DepfileParser(DepfileParserOptions options)` stores parser options.
- `DepfileParser::Parse(std::string* content, std::string* err)` mutates the input buffer and fills `outs_` and `ins_` with `StringPiece` views into that buffer.
- State variables include `parsing_targets`, `have_target`, `poisoned_input`, `is_empty`, `have_newline`, and in-place pointers `in`, `end`, `out`, and `filename`.
- Generated scanner labels implement recognition of plain text, escaped spaces, escaped hashes, escaped colons, dollar escaping, line continuations, newlines, and NUL termination.

## Control Flow

`Parse()` loops over the input buffer, scanning one filename token at a time. The generated scanner copies or de-escapes bytes in place, then the outer logic decides whether the token belongs to outputs or inputs. A trailing colon switches from target parsing to dependency parsing and marks that at least one rule separator was found.

Inputs are deduplicated. Outputs are deduplicated separately unless a previously seen input later appears on the left side, which poisons the next input-bearing rule and rejects malformed `-MP`-like data with an error. Newlines reset target parsing for the next rule.

## Dependencies

The implementation includes `depfile_parser.h` and `util.h`, plus `<algorithm>`. It depends on `StringPiece` lifetime semantics and compiler-generated depfile syntax rather than a full GNU make parser.

## Integration Points

`Builder` uses this parser when processing depfiles after commands finish. Parsed dependencies can become graph/deps-log inputs and affect future rebuild decisions. `depfile_parser.in.cc` is the source template used to regenerate this file with re2c.

## Risks

The parser mutates `content`, so callers must keep the string alive while using `outs_` and `ins_`. It intentionally implements the compiler-produced subset of make escaping, not every makefile edge case. Because this file is generated, manual edits risk being overwritten or diverging from `depfile_parser.in.cc`.

## Test and Build Signals

`depfile_parser_test.cc` is the main correctness signal and covers continuations, CRLF, spaces, backslashes, escaped hashes/colons, multiple outputs, multiple rules, `-MP` tolerance, empty files, and malformed inputs. `depfile_parser_perftest.cc` provides timing coverage for real depfile inputs.
