# Research: sources/ninja/src/dyndep_parser.h

## Purpose

Declares `DyndepParser`, the parser responsible for converting dyndep file text into a `DyndepFile` map.

## Important APIs/Data Structures

The class derives from `Parser`, exposes the constructor and `ParseTest`, and keeps private helpers plus `DyndepFile* dyndep_file_` and local `BindingEnv env_`.

## Control Flow

Production loading goes through inherited file-loading behavior, while tests call `ParseTest` to parse in-memory strings through the same private `Parse` routine.

## Dependencies

Depends on `eval_env.h` and `parser.h`, with forward declarations for `DyndepFile` and `EvalString`.

## Integration Points

Sits between low-level lexer/parser infrastructure and dyndep graph mutation performed by `DyndepLoader`.

## Risks

The header exposes a narrow contract; changes to parse helpers affect implementation only, but constructor dependencies bind it to `State`, `FileReader`, and dyndep storage lifetime.

## Test/Build Signals

Validated by parser tests and by graph tests that load dyndep files through the full disk path.
