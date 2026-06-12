# Research: sources/nasm/travis/test/xdefine.asm

## Purpose
This fixture tests `%xdefine`, `%idefine`, `%iassign`, token concatenation, and delayed versus immediate macro expansion.

## Important APIs/Data Structures
It defines case-insensitive `d`, digit helper macros `_1digits_nocheck` and `_1digits`, symbol `n`, immediate `%xdefine ctr n`, `MNSUFFIX`, `MNCURRENT`, `%xdefine var MNCURRENT`, `OWORD_size`, and `sizeof(_x_)`. The final instruction uses `movdqa [ptr], xmm1` where `ptr` expands through token concatenation and size macros.

## Control Flow
The file emits `_1digits(8)`, then checks that `ctr` preserves the earlier value of `n` after `n` is redefined. It then builds a size expression from `oword` and uses it in an address expression.

## Dependencies
It depends on NASM preprocessor expansion timing, case-insensitive definitions, `%xdefine` capture semantics, `%+` concatenation, `%iassign`, expression folding, and SSE instruction encoding.

## Integration Points
The paired JSON assembles it as an optimized flat binary targeting `xdefine.bin`.

## Risks
Changing when `%xdefine` expands can alter `ctr` from `0x21` to `0x22`. Token concatenation around `oword` and `_size` must preserve case-insensitive macro lookup.

## Test/Build Signals
The expected signal is stable `xdefine.bin`, particularly bytes for the macro-generated constants and `movdqa` memory address.
