# Research: sources/newlib-cygwin/libgloss/bfin/include/sys/anomaly_macros_rtl.h

## Purpose

`sys/anomaly_macros_rtl.h` defines compile-time predicates used by Blackfin runtime libraries to enable silicon-anomaly workarounds only for affected processor families and revisions. It documents a subset of anomalies relevant to runtime, system services, drivers, and VDK-style code.

## Important APIs/Data Structures

- `__FORCE_LEGACY_WORKAROUNDS__` is defined when `__SILICON_REVISION__` is absent, preserving older library behavior for revision-neutral builds.
- `WA_05000245`, `WA_05000229`, `WA_05000283`, `WA_05000311`, `WA_05000312`, `WA_05000323`, `WA_05000365`, `WA_05000371`, `WA_05000412`, `WA_05000426`, `WA_05000428`, `WA_05000443`, and `WA_16000005` are preprocessor expressions, not simple feature flags.
- The predicates combine processor-family macros, exact chip macros, `__SILICON_REVISION__` comparisons, wildcard revision value `0xffff`, and in one case `__ADI_LIB_BUILD__`.

## Control Flow

The file runs at preprocessing time. It conditionally suppresses MISRA diagnostics, defines legacy behavior when no silicon revision is available, then emits a sequence of `WA_*` expressions with comments describing the anomaly, affected chips/revisions, and expected workaround pattern. There is no runtime branch or function body.

## Dependencies

The header depends on target macros such as `__ADSPLPBLACKFIN__`, `__ADSPBLACKFIN__`, `__ADSPBF533_FAMILY__`, `__ADSPBF537_FAMILY__`, `__ADSPBF538_FAMILY__`, `__ADSPBF548_FAMILY__`, `__ADSPBF527_FAMILY__`, `__ADSPBF561__`, `__ADSPBF60x__`, and `__SILICON_REVISION__`. `_MISRA_RULES` controls only diagnostics.

## Integration Points

Runtime-library assembly and C code can wrap workaround sequences in these predicates. The documented use cases include CRT register cleanup after SPI slave boot, MMR-write stall avoidance, GPIO sequence avoidance, synchronization/loop-register interrupt hazards, TESTSET alignment/synchronization, speculative-fetch false hardware-error avoidance, BF561 L2 core-B hazards, IFLUSH loop hazards, and BF6xx instruction-cache parity handling.

## Risks

The predicates are only as accurate as the target macros supplied by the build. Missing `__SILICON_REVISION__` intentionally changes behavior by enabling legacy workaround policy, which may be conservative but can also mask configuration mistakes. Some workarounds are broad family predicates; enabling them for the wrong chip may cost performance, while disabling them on affected silicon can cause rare hangs, corruption, false hardware errors, or unreliable cache behavior.

## Test/Build Signals

Good build signals are preprocessor tests for representative chip/revision combinations, including exact affected revisions, fixed revisions, and `0xffff` wildcard revision builds. Runtime validation is indirect: affected CRT, synchronization, TESTSET, branch-shadow, and cache paths should compile with the expected workaround code when the matching `WA_*` expression evaluates true.
