# Research: sources/valgrind/coregrind/m_libgcc_sup.c

## Purpose

`m_libgcc_sup.c` supplies tiny compatibility symbols normally provided by glibc or the platform C runtime, so Valgrind core can link in environments where those symbols are otherwise unavailable or unsuitable.

## Important APIs and Data Structures

- On arm64 Linux, `__getauxval(unsigned long int type)` scans Valgrind's saved client auxiliary vector and returns the matching auxiliary value or zero.
- Local `struct auxv` mirrors the simple auxiliary vector pair of `a_type` and value/pointer union.
- On Solaris, `some_symbol_to_keep_ar_happy` prevents empty archive problems with older `ar` behavior.

## Control Flow

`__getauxval` iterates from `VG_(client_auxv)` until `AT_NULL`, compares `a_type`, and returns `u.a_val` for the first match. It returns zero for missing keys, matching the minimal behavior needed by libgcc's arm64 LSE atomics initialization.

## Dependencies

The file includes `config.h`, core basics, and client state for `VG_(client_auxv)`. Its build is controlled entirely by platform conditionals.

## Integration Points

The arm64 Linux symbol is consumed indirectly by libgcc code linked into Valgrind, especially atomics feature detection. It allows core code to satisfy libgcc without linking to glibc's implementation.

## Risks

The implementation does not expose libc's full errno behavior for `getauxval`; it is intentionally minimal. It assumes `VG_(client_auxv)` has already been captured and uses an auxiliary vector layout compatible with the local `struct auxv`.

## Test and Build Signals

Build success on arm64 Linux with libgcc atomics support is the main signal. Runtime confirmation would be successful startup on systems where libgcc queries hardware capabilities through `__getauxval`.
