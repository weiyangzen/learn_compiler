# Research: sources/meson/mesonbuild/modules/codegen.py

## Purpose

`codegen.py` implements an unstable Meson module for lex/yacc style code generation. It finds supported lexer/parser generators and returns holdable generator objects with methods to report implementation/found status and create Meson `CustomTarget`s.

## Important APIs and Data Structures

- `_CodeGenerator` stores implementation name, `Program`, and fixed command arguments; `LexGenerator` and `YaccGenerator` specialize it.
- `LexHolder` and `YaccHolder` expose interpreter object methods: `implementation()`, `found()`, and `generate()`.
- `CodeGenModule` registers top-level `lex()` and `yacc()` methods.
- `is_subset_validator()` validates requested implementation lists.
- Keyword TypedDicts define version constraints, implementation preference, native machine selection, and output-generation options.

## Control Flow

`lex()` resolves the requested or default implementation order, preferring `win_flex` on Windows and otherwise `flex`, `reflex`, then `lex`. It filters out unsupported `reflex` programs by inspecting `--version` output, handles disabled or non-required cases with `NonExistingExternalProgram`, and sets common lex arguments including `--wincompat` and `-o @OUTPUT0@`.

`LexHolder.generate()` resolves the input, determines C versus C++ output from `.ll` or explicit output suffix, verifies `FlexLexer.h` for Flex C++ generation, builds output names, appends optional header/table arguments, creates a `CustomTarget`, and registers it.

`yacc()` resolves parser implementations, recognizes GNU Bison or byacc behind a generic `yacc` name, configures implementation-specific header-output arguments, and adds color for new enough Bison. `YaccHolder.generate()` resolves input, computes C/C++ source and header outputs, creates the parser `CustomTarget`, and registers it.

## Dependencies

The module depends on Meson build target classes, language suffix tables, interpreter holder infrastructure, feature/required/disabler decorators, `Program` lookup, external process probing, compiler header checks, and Meson exception/reporting helpers.

## Integration Points

Top-level module methods integrate with `ModuleState.find_program()` and `native` machine selection. Returned generator objects are registered in the interpreter holder map during `initialize()`. Generated `CustomTarget`s become normal Meson build targets and can be used as sources by later targets.

## Risks

Implementation detection is partly name- and output-based, especially for `reflex` and generic `yacc`. Generated-type inputs must have exactly one output, so multi-output upstream generators require explicit indexing. C++ Flex generation depends on a C++ compiler and `FlexLexer.h`. Target names include basename and machine only, so repeated inputs with the same basename in one subdir could collide. The module is marked unstable.

## Test and Build Signals

Signals include tests for required/disabled/not-found paths, implementation preference ordering, version constraints, Windows-specific win_flex/win_bison behavior, `.l` versus `.ll` and `.y` versus `.yy` output names, generated-list input validation, and actual build rules for Flex/Bison/byacc output. Holder-map tests should confirm `implementation()`, `found()`, and `generate()` are exposed.
