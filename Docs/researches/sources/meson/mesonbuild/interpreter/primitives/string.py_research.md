# Research: sources/meson/mesonbuild/interpreter/primitives/string.py

## Purpose
`string.py` implements Meson DSL string behavior and specialized string subclasses. It provides string methods, comparison and path-join operators, indexing, membership, version comparison, and preservation of metadata for Meson version strings, dependency variable strings, and option strings.

## Important APIs/Data Structures
- `StringHolder(ObjectHolder[str])` wraps ordinary strings.
- `TRIVIAL_OPERATORS` implements string concatenation and lexicographic comparisons.
- Public methods include `contains`, `startswith`, `endswith`, `format`, `splitlines`, `join`, `replace`, `split`, `strip`, `substring`, `to_int`, `to_lower`, `to_upper`, `underscorify`, and `version_compare`.
- `/` joins path fragments using `os.path.join()` and normalizes separators to `/`.
- `MesonVersionStringHolder` customizes `version_compare()` to record temporary Meson version constraints.
- `DependencyVariableStringHolder` and `OptionStringHolder` preserve special string identity across path joins.

## Control Flow
String AST nodes are holderified by `InterpreterBase`. Methods are validated with decorators and return raw values for holderification by the caller. `format()` converts arguments through `stringifyUserArguments()`, replaces `@0@` style placeholders, and warns on broken stringification compatibility paths.

`MesonVersionStringHolder.version_compare()` records an upper-bound single constraint in `interpreter.tmp_meson_version`; `InterpreterBase.evaluate_if()` can temporarily apply that minimum-version context while evaluating the true branch.

## Dependencies
- `re` and `os` for placeholder replacement and path joining.
- Meson helpers `version_compare_many`, `underscorify`, `mlog`, and `stringifyUserArguments`.
- `interpreterbase` decorators, operators, feature gates, and exceptions.

## Integration Points
- `meson.version()` returns `MesonVersionString` from `mesonmain.py`.
- Dependency variable and option string classes preserve semantics for dependency variable paths and option names.
- String operations are central to build file parsing, path construction, version checks, and command argument formatting.

## Risks
- `format()` only recognizes numeric placeholders and raises if an index is out of range.
- `split('')` is rejected explicitly.
- Path join through `/` can preserve special subclasses unless `..` appears for dependency variable strings.
- `meson.version().version_compare()` only supports temporary version override for a narrow set of constraints.
- String indexing errors must be surfaced as Meson `InvalidArguments`.

## Test/Build Signals
- DSL tests should cover all string methods, path joining, indexing, membership, version comparisons, special string path joins, format placeholder errors, and feature-version warnings.
