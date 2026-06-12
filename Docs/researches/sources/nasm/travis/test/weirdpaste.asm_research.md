# Research: sources/nasm/travis/test/weirdpaste.asm

## Purpose
This fixture stresses NASM preprocessor token pasting, especially around floating/exponent-like tokens and bug BR 3392696 involving `%line`.

## Important APIs/Data Structures
It defines `foo`, `bar`, and `xyzzy1e`, macro `dx` using `%assign xx %1%2`, macro `df` using `%assign xy __float32__(%1e+%2)`, and `%define N 1e%++%+ 5`. It ends with a `%line` directive and a simple `mov`.

## Control Flow
The file first pastes tokens through `dx` and emits the assigned value. Then `df` emits both a macro-computed float and the directly parsed float for several inputs. The `N` definition tests adjacent paste operators around `+`. The final `%line`-modified instruction is intentionally last to exercise a historical nil dereference.

## Dependencies
It depends on the NASM preprocessor, `%assign`, token paste operators `%+` and `%++`, floating conversion helper `__float32__`, `%line`, and expression emission via `dw`/`dd`.

## Integration Points
The paired JSON runs both compile mode and preprocessor-only `-E` mode, comparing `weirdpaste.bin` and `weirdpaste.i`.

## Risks
Token-paste behavior near exponent syntax is subtle: paste timing can change whether a token is a symbol, integer, or float. `%line` also changes diagnostic/source tracking and previously exposed a crash.

## Test/Build Signals
Expected signals are stable binary output in compile mode and stable preprocessed output in `-E` mode.
