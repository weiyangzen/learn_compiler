# Research: sources/sparse/options.h

## Purpose
`options.h` declares the global option state and parser entry points used throughout Sparse.

## Important APIs/Data Structures
- Defines code-model constants (`CMODEL_*`) and C dialect constants (`STANDARD_*`) with GNU dialects represented by OR-ing `STANDARD_GNU`.
- Declares globals for diagnostics, preprocessing, target ABI, debug flags, macro dumping, dissection, optimization passes, PIC/PIE, character signedness, and warning controls.
- Public functions: `handle_switch()` and `handle_switch_finalize()`.

## Control Flow
The header contains no runtime control flow. Its enum values are used by command-line parsing, predefined macro emission, and parser warning decisions.

## Dependencies
No includes are required. Consumers must include this header when they need option globals or switch handling.

## Integration Points
- Parser code reads warning and standard globals such as `Wimplicit_int`, `Wstrict_prototypes`, and `standard`.
- Preprocessor code reads `preprocessing`, `dump_macro_defs`, and dialect-related values indirectly through predefined setup.
- Optimizer code reads pass/debug globals such as `fpasses`, `fdump_ir`, and `dbg_dead`.
- Target/predefine code reads architecture and ABI globals.

## Risks
- The large set of exported mutable globals couples many subsystems tightly.
- Enum bit encodings for `STANDARD_GNU*` are relied on by bit tests such as `standard & STANDARD_GNU`.
- Adding a warning global requires declarations here, definitions in `options.c`, and table wiring in the option parser.

## Test/Build Signals
- Missing definitions for declared globals show up as link failures.
- Option-related behavior should be tested through the command-line parser rather than direct mutation where possible.
