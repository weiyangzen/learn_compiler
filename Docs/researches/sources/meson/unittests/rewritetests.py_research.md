# Research: sources/meson/unittests/rewritetests.py

## Purpose
This file tests Meson's `rewrite` command and AST rewriting/introspection behavior. It validates target source listing, adding/removing sources and targets, subdirectory handling, keyword argument mutation, default option mutation, extra file handling, raw printer idempotence, dataflow DAG generation, and language-specific rewrite compatibility.

## Important APIs/Data Structures
- `RewriterTests(BasePlatformTests)` provides helper methods for preparing rewrite fixtures and invoking the rewrite command.
- `prime(dirname)` copies a rewrite fixture into the build directory, replacing any previous build directory.
- `rewrite_raw(directory, args)` runs `self.rewrite_command` with `--verbose`, `--skip`, and `--sourcedir`, parses JSON output, and converts Meson skip/failure output into unittest behavior.
- `rewrite(directory, args)` adds the `command` subcommand wrapper around rewrite requests.
- `assertEqualIgnoreOrder(a, b)` recursively sorts lists before comparing nested dictionaries where source order is not the relevant behavior.
- Meson AST APIs under test include `IntrospectionInterpreter`, `AstIDGenerator`, and `RawPrinter`.

## Control Flow
Most tests copy a fixture tree, run rewrite commands described either by JSON files in the fixture or inline JSON strings, then run an info query and compare the resulting JSON. Target tests cover source addition/removal, absolute source paths, target addition/removal, subdirectory target IDs, same-name target disambiguation, and source sorting. Keyword argument tests inspect, set, add, remove, regex-remove, and delete kwargs for project, target, and dependency calls. Default-option and extra-file tests follow the same mutate-then-info pattern.

The AST-specific tests bypass the command-line rewrite path. `test_raw_printer_is_idempotent()` parses a Meson file, prints it back with `RawPrinter`, and compares line by line. `test_dataflow_dag()` analyzes the rewrite fixture and compares the formatted dataflow graph against `expected_dag.txt`. `test_nasm()` checks rewrite introspection on a NASM-only fixture when NASM support is available.

## Dependencies
The file depends on `subprocess`, `json`, `os`, `pathlib`, `shutil`, `unittest`, `typing`, and `itertools.zip_longest`. It imports Meson AST/interpreter/printer classes, platform cleanup helpers, and the base test harness. Test fixtures under the rewrite test directory are central dependencies because expected JSON data maps directly to their Meson source layouts.

## Integration Points
This suite integrates the command-line rewriter with Meson's AST parser, introspection interpreter, dataflow analysis, and source-printer logic. It checks both user-visible rewrite results and internal AST preservation guarantees. Target and kwarg IDs such as `target#tgt1`, `project#/`, `dependency#dep1`, and hashed same-name target IDs demonstrate how rewrite operations connect JSON commands to Meson AST nodes.

## Risks
- The rewriter's source ordering is acknowledged as unstable, so many comparisons intentionally ignore order; tests that do require ordering are narrow and can be fragile.
- Expected JSON is tightly coupled to fixture structure and target ID generation, including hashed IDs for subdirectory targets.
- Raw printer idempotence can fail on formatting-preserving changes even if semantic behavior remains correct.
- Rewrite operations must handle ambiguous or unknown dataflow safely; the tricky dataflow fixture explicitly checks conservative `unknown` behavior.
- Command-line rewrite tests depend on subprocess behavior and timeout limits.

## Test/Build Signals
Passing tests signal that Meson's rewriter can inspect and modify targets, sources, kwargs, default options, and extra files while preserving valid Meson files. They also signal that AST raw printing remains stable and dataflow analysis produces expected dependency mappings. Failures usually point to AST parser/printer drift, rewrite command regressions, target identity changes, or dataflow analysis bugs.
