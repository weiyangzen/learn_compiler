# Research: sources/yasm/modules/preprocs/yapp/Makefile.inc

## Purpose
Registers the YAPP preprocessor implementation, generated lexer source, module name, cleanup rules, and tests for make-based builds.

## Important APIs/Data Structures
Adds `yapp-preproc.c`, headers, and `yapp-token.l` to `libyasm_a_SOURCES`; appends `preproc_yapp` to `YASM_MODULES`; declares `yapp-token.c` as built and cleanable; includes YAPP tests.

## Control Flow
The parent makefile includes this fragment, generating `yapp-token.c`, compiling YAPP sources, and registering tests from the nested make fragment.

## Dependencies
Depends on the build's lexer generation rules for `yapp-token.l` and on parent make variables.

## Integration Points
Connects the YAPP module keyword `yapp` from `yapp-preproc.c` to the build and test suite.

## Risks
Generated source handling can fail if `BUILT_SOURCES` or `CLEANFILES` diverge from actual lexer outputs. YAPP appears incomplete, so keeping tests aligned with supported behavior is important.

## Test/Build Signals
Builds should produce `yapp-token.c`; `make check` should run `yapp_test.sh`.
