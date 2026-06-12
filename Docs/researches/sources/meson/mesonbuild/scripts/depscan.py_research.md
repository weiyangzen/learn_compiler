# Research: sources/meson/mesonbuild/scripts/depscan.py

## Purpose
Scans C++ and Fortran sources for module imports/exports and emits dependency JSON compatible with P1689-style module dependency accumulation.

## Important APIs/Data Structures
`DependencyScanner` stores target scanner data loaded from pickle, including source/language pairs and source-to-object mappings. It tracks `provided_by`, `exports`, `imports`, and `sources_with_exports`. Type-only `Require`, `Provide`, `Rule`, and `Description` describe emitted JSON.

## Control Flow
`run()` takes an output JSON path and a pickle file. `scan()` scans every source, then builds one rule per source with primary output, module outputs, requires, and provides. Fortran scanning recognizes `module`, `submodule`, and `use`; C++ scanning recognizes simple `import` and `export module` lines.

## Dependencies
Uses standard `pickle`, `json`, regexes, and `pathlib`. The pickle payload is produced by the Ninja backend as `TargetDependencyScannerInfo`.

## Integration Points
Feeds `depaccumulate.py`, which turns this JSON into Ninja dyndep files. It integrates with Meson's C++ modules and Fortran module support in the Ninja backend.

## Risks
Regex scanning is intentionally lightweight and may miss complex syntax, comments, multi-line declarations, or C++ module names outside the simple identifier pattern. Duplicate providers raise hard errors. Encoding is read as UTF-8 with BOM support and ignored errors.

## Test/Build Signals
A passing module build should generate JSON with stable `rules`, then successful dyndep output. Tests should include Fortran submodules, self-uses, duplicate module definitions, compiler-provided modules, and C++ import/export combinations.
