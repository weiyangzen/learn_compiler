# Research: sources/valgrind/auxprogs/gen-mdg

## Purpose
`gen-mdg` is a Perl utility that emits a GraphViz `dot` module dependency graph for a Valgrind source subtree. It is intended to be run from the repository root for a full graph, or from `coregrind/` for the core-only graph.

## Important APIs/Data Structures
- `$deps` is a nested hash mapping source module names to destination node names and optional display labels.
- `%dirs_to_skip` defaults to skipping `auxprogs`, `hp2ps`, and `tests`; tool directories can also be skipped if tool display is disabled.
- `%hide` stores modules hidden by `--hide=a,b,...`.
- `clean_nodename()` turns include names into `dot`-safe node identifiers; `clean_nodelabel()` escapes labels.
- `scan_C_or_asm_file()` extracts `#include` dependencies from `.c` and `.S` files.

## Control Flow
The script parses `--headers=yes|no` and `--hide=...`, determines the starting module from `basename pwd`, recursively scans non-skipped directories, and records dependencies for each C or assembly source. `pub_core_*.h` and `pub_tool_*.h` includes are converted to `m_*` module nodes; other includes become header nodes when header output is enabled. Finally `print_graph()` writes `digraph G` with node labels for header-like nodes and one edge per dependency.

## Dependencies
It depends only on Perl core facilities, filesystem traversal via globbing, readable Valgrind source files, and GraphViz-compatible output consumers. It is intentionally not a C parser.

## Integration Points
The output is consumed outside the build by `dot` or similar visualization tools. Its naming convention depends on Valgrind module layout, especially `coregrind/m_*.c`, `coregrind/m_*/`, and `pub_core_` / `pub_tool_` public headers.

## Risks
- It treats commented-out `#include` lines as real dependencies.
- It scans C and assembly source files but not headers, so header-only dependencies are omitted.
- Module-name inference assumes some include names do not contain extra underscores.
- Directory traversal changes the process cwd, so failures can leave diagnostics relative to a nested directory.

## Test/Build Signals
A practical smoke test is running `auxprogs/gen-mdg --headers=no` from the Valgrind root and verifying valid `dot` syntax. Useful comparison signals are stable edge counts before and after module-layout changes and successful rendering with `dot -Tps`.
