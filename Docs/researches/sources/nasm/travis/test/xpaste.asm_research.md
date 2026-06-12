# Research: sources/nasm/travis/test/xpaste.asm

## Purpose
This fixture tests preprocessor expansion and token paste behavior around `%xdefine` in a compact instruction sequence.

## Important APIs/Data Structures
It uses `bits 64`, labels `foo` and `bar`, expression `bar-foo`, byte-register operation `add al,r10b`, and system-register-related instructions `lldt`, `ltr`, `sldt`, `str`, `verr`, and `verw` with legacy and R8 operands.

## Control Flow
The file starts by emitting a relative expression before `foo`, places an instruction between `foo` and `bar`, then emits descriptor-table validation instructions using 16-, 32-, and 64-bit register/memory operands.

## Dependencies
It depends on expression resolution across labels, REX encoding for `r10b` and R8 registers, system instruction operand tables, and the preprocessor behavior identified by the paired test description.

## Integration Points
The paired JSON invokes NASM with explicit `-f bin -Ox` and targets `xpaste.bin`.

## Risks
System instructions have unusual register-size constraints, and extended registers require correct REX handling. The initial `bar-foo` expression should remain stable if instruction length changes are intentional.

## Test/Build Signals
The expected signal is a stable `xpaste.bin`.
