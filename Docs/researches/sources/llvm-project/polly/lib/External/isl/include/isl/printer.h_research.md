# Research: sources/llvm-project/polly/lib/External/isl/include/isl/printer.h

## Purpose
`printer.h` declares the generic output builder used by isl objects. It can print to files or owned strings, configure formatting, write primitive values, manage YAML structure, and attach notes.

## Important APIs/Data Structures
The opaque `isl_printer` type is declared in `printer_type.h`. APIs include `isl_printer_to_file`, `isl_printer_to_str`, `free`, context/file/string access, indentation controls, output format selection (`ISL_FORMAT_ISL`, `POLYLIB`, `OMEGA`, `C`, `LATEX`, etc.), YAML style selection, prefix/suffix/indent-prefix configuration, integer width configuration, note management keyed by `isl_id`, primitive printing, YAML mapping/sequence controls, line controls, and flush.

## Control Flow
Callers construct a printer for a target, configure it, pass it through object-specific `isl_printer_print_*` functions, then flush or extract a string. Printer functions consume and return the printer to preserve isl's ownership style while allowing chained calls.

## Dependencies
It includes `stdio.h`, `ctx.h`, `printer_type.h`, and `id_type.h`. It depends on `isl_ctx`, `FILE`, `isl_id`, and isl status/boolean types.

## Integration Points
Nearly every object header declares an `isl_printer_print_*` function that consumes an `isl_printer`. `stream.h` is the parsing counterpart. The note API lets AST or schedule printing carry auxiliary metadata.

## Risks
Extracting strings from string printers transfers ownership to the caller. Format constants are integer values, so invalid formats must be guarded by implementation checks. Prefix/suffix/indent settings can affect nested object printers globally on the current printer.

## Test/Build Signals
Tests should print to strings and files, cover each format where supported, verify indentation and YAML style behavior, check note set/get/has, and ensure object-specific printer chains preserve ownership.
