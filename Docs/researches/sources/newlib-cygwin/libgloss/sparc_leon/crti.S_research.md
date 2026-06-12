# Research: sources/newlib-cygwin/libgloss/sparc_leon/crti.S

## Purpose
- Provides the prologue fragments for ELF `.init` and `.fini` sections.

## Important APIs/Data Structures
- Exports `_init` and `_fini` entry labels and creates stack frames for constructor/destructor section code.

## Control Flow
- Control enters `_init`/`_fini`, saves a frame, and later `crtn.S` supplies the matching return epilogue.

## Dependencies
- Depends on the ELF section concatenation model and SPARC ABI frame setup.

## Integration Points
- Linked with `crtn.S` and compiler-generated init/fini fragments to run constructors and destructors.

## Risks
- Section ordering is critical; linking without the matching `crtn.S` leaves unterminated prologues.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
