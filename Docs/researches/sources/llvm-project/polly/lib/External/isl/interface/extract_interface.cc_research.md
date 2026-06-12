# Research: sources/llvm-project/polly/lib/External/isl/interface/extract_interface.cc

## Purpose

`extract_interface.cc` is the command-line driver that runs Clang over an isl header, extracts exported/annotated types and functions, and dispatches to the selected binding generator (`plain_cpp`, `checked_cpp`, `cpp_conversion`, or `python`).

## Important APIs and Data Structures

- Command-line options include the input filename, repeated include paths, and required output language.
- `has_annotation`, `is_exported`, `MyASTConsumer`, and `Extractor` form the extraction pipeline.
- `MyASTConsumer` records exported `RecordDecl` types, exported `FunctionDecl`s, and all functions seen in the translation unit.
- `Extractor` derives from `isl::clang::Wrap` and customizes diagnostics, include paths, macros, error handling, and `handle()` execution.
- `generate()` selects `plain_cpp_generator`, checked `plain_cpp_generator`, `cpp_conversion_generator`, or `python_generator` based on the language option.

## Control Flow

`main()` parses LLVM command-line options and runs an `Extractor` on the input file. The Clang wrapper builds a compiler instance, parses the header, and invokes `MyASTConsumer::HandleTopLevelDecl` for declarations. The extractor then verifies no parse error occurred and calls `generate()`, passing the collected AST declarations and source manager into the requested generator.

## Dependencies

The file depends on LLVM command-line support, Clang AST/frontend APIs through `clang_wrap.h`, and local generator headers: `extract_interface.h`, `plain_cpp.h`, `cpp_conversion.h`, and `python.h`. It also includes `isl_config.h` for compatibility/configuration macros.

## Integration Points

This is the executable front end for isl binding generation. Build-system rules feed it annotated isl headers and select an output language. It relies on annotation macros such as `__isl_export`, `__isl_constructor`, `__isl_overload`, and `isl_subclass` surviving preprocessing in a form visible to Clang AST attributes.

## Risks

Clang API churn is a major risk and is mitigated mostly in `clang_wrap.h`. Suppressed diagnostics can hide non-fatal issues, while parse errors abort generation. Filtering by export annotations means missing annotations silently omit API from bindings. The output-language string is required and must match the hard-coded generator names.

## Test and Build Signals

Signals include the extractor binary building against the configured Clang, successful runs for each language option, generated output containing expected exported classes/functions, parse failures being reported clearly, and regression tests that ensure unexported declarations are excluded while annotated overloads and constructors are retained.
