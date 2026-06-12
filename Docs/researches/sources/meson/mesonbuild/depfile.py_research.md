# Research: sources/meson/mesonbuild/depfile.py

## Purpose

`depfile.py` parses Make-style dependency files and provides transitive dependency lookup for generated targets. It is a compact utility used to understand target-to-dependency relationships emitted by compilers or custom tools.

## Important APIs/Data Structures

- `parse(lines)` returns a list of `(targets, deps)` tuples from depfile text.
- `Target` is a `NamedTuple` containing a set of dependency paths.
- `DepFile` builds a dictionary from target names to `Target` records.
- `DepFile.get_all_dependencies(name, visited=None)` returns sorted transitive dependencies for a target.

## Control Flow

`parse()` reads each input line, ensures newline termination, and walks characters manually. It tracks escaped characters for backslash and dollar handling, splits tokens on spaces and newlines, switches from target parsing to dependency parsing on `:`, and emits one rule per physical/logical newline. A backslash before newline continues the current rule, while `$$` preserves a literal dollar and `$x` preserves both dollar and following character behavior.

`DepFile.__init__()` parses all rules and merges dependencies for repeated targets into a set. `get_all_dependencies()` guards against cycles with `visited`, adds direct dependencies, recursively expands dependencies that are themselves targets in the depfile, and returns the sorted set.

## Dependencies

The module only depends on Python typing. It does not import Meson's broader build graph code, making it a standalone parser/helper.

## Integration Points

Meson code that needs to consume compiler depfiles can instantiate `DepFile` and ask for all dependencies of a target. The parser output shape allows repeated targets and multiple targets per rule, matching common Make depfile behavior.

## Risks

The parser is intentionally small and only supports the escaping rules implemented here. Colon characters always switch to dependency mode, so unusual paths containing unescaped colons may be problematic. Empty rules can be appended on blank lines. Recursive lookup treats dependency names that also appear as targets as graph edges, so path normalization outside this module affects correctness.

## Test/Build Signals

Tests should cover multiple targets, repeated targets, escaped spaces, escaped newlines, dollar escaping, blank lines, dependencies that are also targets, cycles, and deterministic sorted transitive output. Build signals are regenerated targets correctly rebuilding when nested depfile dependencies change.
