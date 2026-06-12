# Research: sources/newlib-cygwin/include/aout/stab_gnu.h

## Purpose
This header turns the STABS definition table into GNU-visible debug symbol constants and defines selected Solaris2 STABS descriptor values. It is the concrete public wrapper around `aout/stab.def`.

## Important APIs/Data Structures
The include guard macro is `__GNU_STAB__`. The header temporarily defines `__define_stab` and `__define_stab_duplicate` so each entry in `aout/stab.def` becomes an enumerator in `enum __stab_debug_code`, followed by `LAST_UNUSED_STAB_CODE`. It also defines `N_SO_*` source-language descriptor constants and `NF_*` floating-point type constants.

## Control Flow
The preprocessor checks `__GNU_STAB__`, defines macro expanders, includes `aout/stab.def`, then undefines `__define_stab`. The duplicate macro remains defined in the inspected file, which consumers should account for if they include further macro-definition fragments.

## Dependencies
It depends on the relative include path `aout/stab.def`. It has no type dependencies outside the C enum facility.

## Integration Points
Debuggers, object-file readers, assemblers, and diagnostic tools include this header to name STABS `n_type` values and interpret `N_SO` language descriptors or Solaris2 floating-point descriptors.

## Risks
The guard closing comment names `__GNU_STAB_`, while the actual guard is `__GNU_STAB__`; the code itself is still guarded correctly. The enum includes duplicate numeric values, so switch statements and reverse maps must handle aliases carefully.

## Test/Build Signals
Compilation of a small translation unit including this header should produce enum constants such as `N_FUN`, `N_SO`, and `N_LBRAC`. Additional tests can assert known numeric values and confirm `N_SO_C`, `N_SO_ANSI_C`, and `NF_DOUBLE` constants are available.
