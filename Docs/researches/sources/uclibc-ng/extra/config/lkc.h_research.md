# Research: sources/uclibc-ng/extra/config/lkc.h

## Purpose
`lkc.h` is the central private header for the uClibc Kconfig implementation. It gathers parser, configuration, menu, symbol, utility, and string-builder declarations and exposes small inline helpers used by all front ends.

## Important APIs/Data Structures
It includes `expr.h`, `imports prototypes through lkc_proto.h`, `defines translation helpers _ and N_`, `and defines the dynamic CONFIG_ prefix through CONFIG_prefix(). It declares enum conf_def_mode`, `struct kconf_id`, `struct conf_printer`, `and struct gstr`. It also declares functions for config I/O, menu construction/finalization, symbol operations, file lookup, dependency writing, allocation wrappers, and dynamic string assembly.

## Control Flow
The header does not implement application flow, but it sets up compile-time linkage. `P(name,type,arg)` expands declarations from `lkc_proto.h`; inline symbol helpers read or mutate fields such as current tristate value, choice value, and symbol flags.

## Dependencies
It depends on `expr.h for symbols`, `expressions`, `menus`, `properties`, `and tristate types. It uses libc facilities including getenv`, `FILE`, `size_t`, `assert`, `fwrite`, `and fprintf`, expected from the including translation units.

## Integration Points
Every listed Kconfig UI source includes or indirectly relies on this file. `mconf.c`, `nconf.c`, `and qconf.cc call configuration readers`, `symbol setters`, `menu helpers`, `and gstr` functions declared here.

## Risks
The `CONFIG_` macro is redefined to call `getenv("CONFIG_")`, so code expecting a constant string must tolerate runtime lookup. `xfwrite` only logs write failures instead of aborting. Inline flag predicates depend on symbol flag consistency maintained elsewhere.

## Test/Build Signals
Build success across C and C++ front ends is important because the header uses `extern "C"` guards. Runtime signals include correct parsing, loading, saving, symbol toggling, and help/search text generation.
