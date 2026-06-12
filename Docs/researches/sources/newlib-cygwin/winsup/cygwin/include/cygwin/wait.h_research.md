# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/wait.h

## Purpose
Defines wait-status options and decoding macros used by process-waiting APIs.

## Important APIs/Data Structures
Important declarations include functions none declared; structs none declared; typedefs none declared; and macros/constants `WAIT_ANY`, `WAIT_MYPGRP`, `WNOHANG`, `WUNTRACED`, `WCONTINUED`, `__W_CONTINUED`, `__WCOREFLAG`, `WIFEXITED(_w)`, `WIFSIGNALED(_w)`, `WIFSTOPPED(_w)`, `WIFCONTINUED(_w)`, `WEXITSTATUS(_w)`, `WTERMSIG(_w)`, `WSTOPSIG`, `WCOREDUMP(_w)`. The header role is Cygwin-private public ABI include.

## Control Flow
At compile time, the include path enters through the `_CYGWIN_WAIT_H` guard; conditional blocks gate declarations on `_CYGWIN_WAIT_H`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
Cygwin runtime headers and Newlib type definitions.

## Integration Points
Integrates process, terminal, login-accounting, signal, debugger, and wait-status consumers with Cygwin's Unix-on-Windows ABI.

## Risks
macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; preprocessor tests should confirm important constants remain available with expected values.
