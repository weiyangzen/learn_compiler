# Research: sources/llvm-project/polly/lib/External/isl/isl_stream_read_with_params_templ.c

## Purpose
This template implements the outer reader for isl objects that may start with an explicit parameter tuple. It handles parameter parsing, braces, and cleanup around a type-specific body reader.

## Important APIs and Data Structures
The generated function is `FN(isl_stream_read,TYPE_BASE)`, returning `TYPE` where `TYPE` is `isl_<TYPE_BASE>`. It uses `struct vars`, an `isl_set *dom` parameter domain, `vars_new/free`, `isl_set_universe`, `isl_space_params_alloc`, `next_is_tuple`, `read_map_tuple`, and `FN(isl_stream_read_with_params,TYPE_BASE)`.

## Control Flow
The reader creates a variable table and an empty parameter universe. If the stream begins with a tuple, it parses that tuple as parameters and requires an arrow token. It then requires `{`, delegates to the type-specific with-params reader, requires `}`, frees temporary parser state, and returns the object. On error it frees variables, the parameter domain, and any partially built object.

## Dependencies
It depends on macros `TYPE_BASE`, `FN`, and type-specific free/read functions supplied by the including file. It also depends on parser helpers for tuple detection and map tuple reading, stream token eating, set/space constructors, and variable tracking.

## Integration Points
This is a common parser wrapper for multiple isl textual object types. It standardizes syntax of optional parameter domains followed by braced object bodies.

## Risks
The template assumes the including context has compatible macro names and parser helper declarations. Ownership is take/give style: errors must free `dom`, `v`, and `obj` exactly once. If `next_is_tuple` misclassifies input, the reader may require an arrow unexpectedly.

## Test/Build Signals
Build success of all instantiated readers verifies macro compatibility. Parser tests should cover inputs with and without parameter tuples, missing arrows/braces, and type-specific body failures.
