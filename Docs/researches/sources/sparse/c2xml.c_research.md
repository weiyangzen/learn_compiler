# Research: sources/sparse/c2xml.c

## Purpose
This optional tool parses C input with sparse and emits an XML representation of symbols, namespaces, macros, type relationships, layout, and source positions.

## Important APIs/data structures
Global XML state includes `doc`, `root_node`, and `idcount`. Helpers include `newProp`, `newNumProp`, `newIdProp`, `new_sym_node`, `examine_modifiers`, `examine_layout`, `examine_symbol`, `examine_macro`, `examine_namespace`, and `examine_symbol_list`.

## Control flow
`main` creates an XML document, calls `sparse_initialize`, iterates input files, examines the initial symbol list, keeps tokens for macro inspection, examines file and global scopes, then writes formatted UTF-8 XML to stdout.

## Dependencies
It depends on libxml2, sparse parser/scope/symbol/expression APIs, token streams, and Makefile feature detection for `HAVE_LIBXML`.

## Integration points
The Makefile adds `c2xml` to programs only when libxml2 is available. The tool consumes sparse's parsed symbol tables and exposes them to external XML consumers.

## Risks
Visited state is stored in `sym->aux`, which couples XML generation to mutable symbol objects. It skips reserved identifiers and only emits symbols for matching stream IDs. Array-size extraction assumes evaluable expressions.

## Test/build signals
Presence of libxml2 enables build. Running `c2xml` on validation inputs and checking well-formed XML provides runtime confidence.
