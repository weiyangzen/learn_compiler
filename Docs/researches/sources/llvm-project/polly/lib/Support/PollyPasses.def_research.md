# Research: sources/llvm-project/polly/lib/Support/PollyPasses.def

## Purpose

`PollyPasses.def` is the New Pass Manager pass registry definition file for Polly's pipeline entry points. It is included by `RegisterPasses.cpp` under different macro definitions to map textual pipeline names to pass constructors and parameter parsers.

## Important APIs and Data Structures

- `MODULE_PASS(NAME, CREATE_PASS, PARSER)` registers module-level textual pipeline entries.
- `CGSCC_PASS(NAME, CREATE_PASS, PARSER)` registers call-graph SCC pipeline entries.
- `FUNCTION_PASS(NAME, CREATE_PASS, PARSER)` registers function-level textual pipeline entries.
- Registered names are `polly`, `polly-custom`, and `polly-inline`.
- Constructors reference `PollyFunctionPass(Opts)`, `createModuleToFunctionPassAdaptor(...)`, and `ScopInlinerPass(FS)`.

## Control Flow

The file defines fallback empty macros, emits the pass rows for one pass category, and undefines the macro before moving to the next category. When included from registration code, the active macro expands each row into class-name mapping, parser dispatch, or pass insertion logic.

## Dependencies

This file depends on the includer to provide `Opts`, `FS`, `parsePollyDefaultOptions`, `parsePollyCustomOptions`, and `parseNoOptions` in scope. It also assumes the relevant pass classes and adaptor helpers are already included by the translation unit that includes it.

## Integration Points

`RegisterPasses.cpp` includes this file several times to register pass instrumentation names and parse function, module, and CGSCC pipeline strings. The file is the single source of truth for the short pass names accepted by `PassBuilder` for these Polly entry points.

## Risks

Because it is a macro definition file, name lookup errors surface only in the including contexts. Adding a row requires making sure the constructor expression is valid for every place where its macro category is expanded. Parser signatures must match `PassBuilder::parsePassParameters`, and option variable names such as `Opts` are intentionally supplied by macro users.

## Test and Build Signals

Build coverage comes from compiling `RegisterPasses.cpp`. Behavioral signals include successful `opt` or plugin pipeline parsing for `polly`, `polly-custom`, and `polly-inline`, including parameterized forms accepted by the parser functions.
