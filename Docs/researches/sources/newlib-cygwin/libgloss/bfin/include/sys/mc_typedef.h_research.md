# Research: sources/newlib-cygwin/libgloss/bfin/include/sys/mc_typedef.h

## Purpose

`sys/mc_typedef.h` defines `testset_t`, the volatile storage type used with Blackfin `TESTSET`-style synchronization operations. The selected width accounts for older cores, LP Blackfin cores, and workaround modes that require stricter alignment.

## Important APIs/Data Structures

- `testset_t` is the only exported type.
- On non-LP Blackfin (`!__ADSPLPBLACKFIN__`), `testset_t` is `volatile unsigned char`.
- On LP Blackfin with `__WORKAROUND_TESTSET_ALIGN` or `__WORKAROUND_05000412`, `testset_t` is `volatile unsigned int` to force 32-bit alignment/width.
- On other LP Blackfin builds, `testset_t` is `volatile unsigned short`.

## Control Flow

The header uses include guards and a short preprocessor cascade to choose the typedef. There is no runtime code.

## Dependencies

The selection depends on target/workaround macros: `__ADSPLPBLACKFIN__`, `__WORKAROUND_TESTSET_ALIGN`, and `__WORKAROUND_05000412`. It also uses system-header pragmas outside `__NO_BUILTIN`.

## Integration Points

Synchronization primitives, runtime libraries, and code using the Blackfin `TESTSET` instruction include this header so shared lock storage has the width and alignment expected by the target and anomaly workaround policy. The workaround macro names connect it to anomaly handling described in `anomaly_macros_rtl.h`.

## Risks

Changing the typedef changes ABI and memory layout for locks or synchronization objects. A build that omits the workaround macro on affected silicon may allocate too small or insufficiently aligned storage. A build that enables it unnecessarily may change structure size and binary compatibility.

## Test/Build Signals

Preprocessor/compile tests should verify `sizeof(testset_t)` for non-LP, LP, and LP-with-workaround configurations. Any structure or ABI using `testset_t` should be rebuilt consistently across all objects so lock layout does not differ between translation units.
