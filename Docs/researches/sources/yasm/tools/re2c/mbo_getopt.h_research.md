# Research: sources/yasm/tools/re2c/mbo_getopt.h

## Purpose
`mbo_getopt.h` declares the option descriptor and parser API used by the embedded re2c command-line front end.

## Important APIs/Data Structures
- `mbo_opt_struct` contains `opt_char`, `need_param`, and `opt_name`.
- `mbo_getopt()` returns the matched option character, `EOF`, or `'?'` for errors.
- A descriptor with `opt_char == '-'` is used as the sentinel.

## Control Flow
The header has no runtime control flow; callers provide a static option table and repeatedly call `mbo_getopt()` until it returns `EOF`.

## Dependencies
It depends only on C declarations. The implementation is in `mbo_getopt.c`.

## Integration Points
`main.c` defines its `OPTIONS` array with this structure and passes shared `optarg`/`optind` storage to `mbo_getopt()`.

## Risks
The sentinel convention is documented in comments but not enforced by the type system. `need_param` is an `int`, so callers must use consistent truthy values.

## Test/Build Signals
Compiling `main.c` and `mbo_getopt.c` together validates the signature. Parser behavior should be covered through command-line tests of the `re2c` executable.
