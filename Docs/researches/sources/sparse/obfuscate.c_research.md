# Research: sources/sparse/obfuscate.c

## Purpose
`obfuscate.c` is a minimal example sparse client that parses and linearizes input files. Its `emit_entrypoint()` hook is empty, making it a scaffold for clients that want to walk sparse symbols/IR.

## Important APIs/Data Structures
- `main()` calls `sparse_initialize()` and `sparse()` over the input file list.
- `emit_symbol_list()` expands each symbol and passes it to `emit_symbol()`.
- `emit_symbol()` calls `linearize_symbol()` and, when an entrypoint exists, calls `emit_entrypoint()`.
- Uses `struct symbol_list`, `struct symbol`, `struct entrypoint`, and file string lists.

## Control Flow
The client processes initial symbols returned by `sparse_initialize()`, then processes every parsed file. For each symbol it runs semantic expansion and linearization, but performs no output because `emit_entrypoint()` is empty.

## Dependencies
It depends on core sparse library headers, parser symbols/expressions, and `linearize.h`, plus standard C headers.

## Integration Points
This file demonstrates the same library entry pattern used by tools such as `graph.c`. It can be extended to emit transformed code, obfuscated output, or IR-based analyses.

## Risks
As shipped, it has no observable output, so accidental regressions may only appear as crashes or diagnostics. Any future emission code must account for functions with no entrypoint and for parse/linearization errors.

## Test/Build Signals
Build the client and run it on simple C inputs. Success signal is clean parsing/linearization without output or crashes. Future functionality should add golden-output tests around `emit_entrypoint()`.
