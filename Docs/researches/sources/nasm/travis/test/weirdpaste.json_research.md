# Research: sources/nasm/travis/test/weirdpaste.json

## Purpose
This JSON declares compile-mode and preprocessor-mode tests for `weirdpaste.asm`.

## Important APIs/Data Structures
The first object assembles `weirdpaste.asm` as `bin` and targets `weirdpaste.bin`. The second object uses the same source with option `-E` and targets `weirdpaste.i`.

## Control Flow
The harness first checks final binary output, then checks preprocessor expansion output without assembling.

## Dependencies
It depends on NASM's normal assembler path, preprocessor-only mode, and the adjacent source.

## Integration Points
This dual-mode setup is important because token-paste regressions can appear before instruction encoding.

## Risks
If only the binary case runs, preprocessor text regressions may be hidden by equivalent final bytes. If only `-E` runs, expression conversion output is not validated.

## Test/Build Signals
Passing signals are stable `weirdpaste.bin` and `weirdpaste.i`.
