# Research: sources/llvm-project/polly/lib/External/isl/imath/tools/mkdoc.py

## Purpose
`mkdoc.py` generates Markdown documentation from C header comments and a template. It finds documented declarations, renders them with source links, and substitutes them into template insertion points.

## Important APIs/Data Structures
Regular expressions define the parser: `doc` matches `/** ... */` comments followed by declarations, `spc` strips indentation, `ins` matches `{{insert "header" names...}}`, and `nid` splits identifiers. `LIndex` maps character offsets to line numbers. `Decl` stores a declaration name, normalized declaration text, comment text, and line number. `CACHE` avoids reparsing headers.

## Control Flow
`main()` reads an input template and writes an output Markdown file with a generated-file banner. It scans insertion markers, loads declarations from the referenced header, optionally filters by requested names, renders each declaration through `Decl.markdown()`, and copies remaining template text.

## Dependencies
The script imports `collections`, `re`, and `sys`. It uses Python 2's `file()` builtin and universal-newline mode `rU`, so it is not directly Python 3 compatible without changes.

## Integration Points
The insertion syntax connects documentation templates to imath C headers. Generated links reference the original header path and declaration line number, which is useful for API documentation.

## Risks
The C parser is regex-based and intentionally narrow; complex declarations, macros, or C++ syntax can be missed or misparsed. Missing selected names raise key errors. Source links are only as stable as line numbers in parsed headers.

## Test/Build Signals
A successful run writes the output Markdown and includes the generated-file banner. Failures include usage errors, file read errors, parse omissions, or missing requested declaration names.
