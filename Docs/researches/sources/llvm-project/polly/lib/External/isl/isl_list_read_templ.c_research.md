# Research: sources/llvm-project/polly/lib/External/isl/isl_list_read_templ.c

## Purpose
`isl_list_read_templ.c` is a generic reader for parenthesized comma-separated isl lists. It instantiates `isl_stream_read_<element>_list` and string-reader wrappers for each element type.

## Important APIs/Data Structures
- Generated function: `FN(isl_stream_read,LIST(EL_BASE))(isl_stream *s)`.
- Uses generated list APIs `LIST(EL)_alloc`, `LIST(EL)_add`, and `LIST(EL)_free`.
- Calls the element reader `FN(isl_stream_read,EL_BASE)(s)`.

## Control Flow
- Allocate an empty list from the stream context.
- Require an opening `(`.
- Return the empty list immediately if a closing `)` follows.
- Otherwise read elements, append each to the list, and continue while commas are present.
- Require the final `)` and free the list on parse errors.
- Includes `isl_read_from_str_templ.c` with `TYPE_BASE` set to the generated list type.

## Dependencies
- Requires `<isl/stream.h>` and `isl_list_macro.h`.
- Depends on an element stream reader and generated list ownership functions supplied by other template instantiations.

## Integration Points
- Complements `isl_printer_print_<element>_list`, whose output format it explicitly mirrors.
- Provides string-read entry points for list types through the included read-from-string template.

## Risks
- Ownership of partially read elements transfers to `LIST(EL)_add`; if add fails, it must free the element and list.
- The grammar is strict: parentheses are required even for empty lists.
- Element readers can consume arbitrary nested syntax, so delimiter handling depends on correct stream pushback by those readers.

## Test/Build Signals
- Build must instantiate this template only for elements that have stream readers.
- Tests should cover empty lists, one-element lists, multiple elements, trailing/missing delimiters, and element parse failures.
