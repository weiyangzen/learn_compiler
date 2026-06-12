# Research: sources/yasm/modules/preprocs/yapp/tests/pdefine.asm

## Purpose
Tests YAPP overloaded parameterized defines by argument count.

## Important APIs/Data Structures
Defines `foo(bar)` and `foo(bar, baz)`, then invokes `foo`, `foo(5)`, `foo(5, 3)`, and `foo(5, 6, 7)`.

## Control Flow
The preprocessor should leave nonmatching invocations intact or resolve matching arities using the munged `name(argc)` entries in the macro table.

## Dependencies
Depends on placeholder insertion for parameterized defines, argument counting, and replaying saved tokens when no matching arity exists.

## Integration Points
Run by `yapp_test.sh` and compared with `pdefine.pre`.

## Risks
Arity mismatch handling is easy to break because the preprocessor buffers tokens speculatively and may need to replay them exactly.

## Test/Build Signals
Expected `.pre` output validates arity dispatch and replay behavior.
