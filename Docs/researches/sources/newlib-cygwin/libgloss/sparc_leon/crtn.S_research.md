# Research: sources/newlib-cygwin/libgloss/sparc_leon/crtn.S

## Purpose
- Provides the epilogue fragments for ELF `.init` and `.fini` sections.

## Important APIs/Data Structures
- Completes the `_init` and `_fini` functions begun by `crti.S` with return/restore sequences.

## Control Flow
- When appended to the init/fini sections, control returns properly to the caller after constructors or destructors run.

## Dependencies
- Depends on `crti.S` having established the frame and on correct linker section ordering.

## Integration Points
- Forms the standard SPARC LEON constructor/destructor section wrapper with `crti.S`.

## Risks
- If ordered incorrectly, init/fini code can return with an invalid frame or fall through into unrelated section data.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
