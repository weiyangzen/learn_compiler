# Research: sources/rust/src/etc/htmldocck.py

## Purpose

This script checks rustdoc-generated HTML against directives embedded in Rust test templates. It is the checker behind rustdoc UI-style assertions such as file existence, raw text matches, XPath matches, counts, directory contents, and HTML snapshots.

## Important APIs/Data Structures

- `DOC_RUST_LANG_ORG_CHANNEL` is read from the environment and substituted for `{{channel}}` in paths, patterns, and snapshots.
- `VOID_ELEMENTS` lists HTML tags that the custom parser should immediately close.
- `CustomHTMLParser` adapts Python's HTML parser into an `ElementTree` builder for rustdoc's regular HTML output.
- `Command` is a namedtuple containing `negated`, `cmd`, `args`, `lineno`, and `context`.
- `FailedCheck` and `InvalidCheck` distinguish assertion failures from malformed directives.
- `concat_multi_lines()` supports directive continuation with trailing backslashes.
- `get_commands()` parses `//@` directives and rejects deprecated `// @` syntax.
- `CachedFiles` resolves paths, supports `-` as the previous path, expands single-file globs, and caches raw file text and parsed HTML trees.
- `check_command()` implements supported commands: `has`, `hasraw`, `matches`, `matchesraw`, `files`, `count`, `snapshot`, and `has-dir`.
- `ERR_COUNT` accumulates reported errors and drives the final process exit status.

## Control Flow

The script is invoked as `htmldocck.py <doc dir> <template> [--bless]`. It records the template path, parses optional blessing mode, builds commands from the template, and checks them against the generated documentation directory.

Command parsing reads UTF-8 template lines, joins continued lines, extracts directives with a regular expression, and shell-splits directive arguments. Checking creates a `CachedFiles` rooted at the documentation output directory. Each command is then dispatched by `check_command`.

String commands either check raw file text, test file existence, or parse an HTML file and evaluate XPath-like selectors. Count commands check either element counts or text-match counts. Snapshot commands select exactly one subtree, serialize or flatten it, compare it to a sibling `.html` snapshot file, and optionally update the snapshot under `--bless`. Directory commands compare a folder's entries against an explicit list.

Errors are reported with source line number and directive context. Unknown directives are ignored because the same `//@` prefix may be used by compiletest, which has its own validation.

## Dependencies

- Python standard library modules for IO, regexes, shell-style splitting, paths, HTML parsing, XML trees, and entity decoding.
- Environment variable `DOC_RUST_LANG_ORG_CHANNEL`.
- Rustdoc test templates containing `//@` directives.
- Generated rustdoc HTML output under the supplied doc directory.
- Python 2 compatibility shims remain in place, though modern use is likely Python 3.

## Integration Points

- Integrated with rustdoc's test suite as a post-generation checker.
- Reads compiletest-style test source files and rustdoc output rather than invoking rustdoc itself.
- Snapshot files live next to the Rust template source and are named from the `.rs` path plus the snapshot name.
- Supports the `--bless` workflow for updating expected snapshot output.

## Risks

- The parser is intentionally simplified for regular rustdoc HTML; unusual HTML could fail to parse or be represented differently from a browser DOM.
- XPath support is constrained to absolute `//` or `.//` paths. Other XPath forms are rejected.
- Glob paths must resolve to exactly one file, which is useful for precision but can fail when output layout changes.
- `DOC_RUST_LANG_ORG_CHANNEL` is required at import time, so missing environment setup prevents even usage display.
- Snapshot comparison is exact apart from channel substitution and text normalization in text mode; benign rustdoc formatting changes can require blessing.
- Unknown directives are ignored here, relying on compiletest to catch invalid non-HTML-check directives.

## Test/Build Signals

- Direct smoke tests can run the script with a small generated HTML directory and a template containing `//@ has`, `//@ hasraw`, and `//@ count` directives.
- Rustdoc suite validation is the primary signal.
- Failure output includes directive line numbers, context, and either invalid-check messages or mismatch details.
- Successful run exits with status 0; any accumulated `ERR_COUNT` exits with status 1 after printing the number of errors.
