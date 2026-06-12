# Research: sources/meson/mesonbuild/interpreterbase/interpreterbase.py

## Purpose
`interpreterbase.py` is the core evaluator for Meson DSL ASTs. It loads and parses build files, enforces the root `project()` rule, evaluates statements and expressions, manages variables and holder maps, executes function and method calls, handles loops and conditionals, processes option files, and evaluates subdirectories.

## Important APIs/Data Structures
- `InterpreterBase` stores function tables, builtins, holder maps, build definition files, processed files, subproject state, variables, current node, and temporary Meson version context.
- `InvalidCodeOnVoid` specializes invalid-code errors for operations on void statements.
- `load_root_meson_file()`, `parse_project()`, `sanity_check_ast()`, and `run()` drive top-level setup and evaluation.
- `evaluate_statement()` dispatches every AST node kind.
- Expression helpers evaluate arrays, dictionaries, conditionals, comparisons, logical operations, arithmetic, ternaries, f-strings, `foreach`, `+=`, indexing, function calls, and method calls.
- `_holderify()` and `_unholder_args()` bridge raw values and interpreter objects.
- Variable, option-file, and subdir helpers manage interpreter state across files.

## Control Flow
Root evaluation reads `meson.build`, parses it to an AST, validates that `project()` is first, evaluates `project()`, then runs the remaining code block. `evaluate_codeblock()` walks statements sequentially, updates location metadata on errors, and respects `SubdirDoneRequest`.

Expression evaluation recursively evaluates child nodes, propagates `Disabler`, rejects void values where illegal, invokes object operators, and holderifies returned raw values. Function and method calls reduce AST arguments, expand `kwargs`, unholder values, short-circuit on disablers, apply default flattening/second-level resolution, then dispatch into registered functions or object methods.

Subdirectory evaluation temporarily changes `self.subdir`, parses the nested `meson.build`, optionally visits the AST, evaluates it, and restores the prior directory.

## Dependencies
- Parser and environment modules: `mparser`, `environment`, and build filename constants.
- Object model, decorators, disabler, helpers, operators, and unholder utilities from `interpreterbase`.
- `mesonlib`, `mlog`, option interpreter, AST visitors, and Python file/path/hash helpers.

## Integration Points
- Concrete `Interpreter` subclasses register real functions, builtins, and holder mappings on this base.
- Primitive holders are instantiated through `holder_map` and `bound_holder_map`.
- Option files update `coredata.optstore` before project/subproject evaluation proceeds.
- Feature checks use `tmp_meson_version` during `if meson.version().version_compare(...)` branches.
- Backends consume `build_def_files` and processed build files for regeneration decisions.

## Risks
- Holder-map omissions produce internal bugs when raw values are returned.
- Default argument flattening can change function behavior unless implementations opt out.
- Disabler short-circuiting skips function side effects by design; exempt functions must be curated.
- Error location relies on `current_node`, which changes during nested evaluation.
- Subdir cycle prevention uses realpath build-file tracking and must handle symlinks carefully.
- Option file precedence between `meson.options` and `meson_options.txt` is compatibility-sensitive.

## Test/Build Signals
- Parser/interpreter integration tests should cover all AST node types, void errors, function/method dispatch, variable assignment, `kwargs` expansion, f-strings, loops, break/continue, subdir handling, option files, disablers, and feature-version branch behavior.
- Build regeneration tests should observe `build_def_files` and option-file hashes.
