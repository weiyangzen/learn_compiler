# Research: sources/newlib-cygwin/libgloss/mips/boot/predef.h

## Purpose
Compile-time decision header for predefined MIPS boot initialization. It converts supplied CP0 Config register values into cache and TLB geometry macros used by predef reset/cache/TLB assembly.

## Important APIs/data structures
Defines cache line, set, associativity, and total-byte macros for I, D, S, and T caches. Defines TLB classification and geometry macros such as `TLB_STANDARD`, `TLB_DUAL`, `HAVE_TLB`, `FTLB_SETS`, `FTLB_SIZE`, `VTLB_SIZE`, `MMU_SIZE`, and invalidation mode flags.

## Control flow
The preprocessor requires `C0_CONFIG0_VALUE`, `C0_CONFIG1_VALUE`, `C0_CONFIG2_VALUE`, and `C0_CONFIG3_VALUE`; it conditionally requires Config4/5 when extension bits say they exist. ISA revision controls how MMU extension fields are interpreted.

## Dependencies
Depends on CP0 bit masks from the included MIPS CPU headers and on build system definitions for `ENABLE_XPA`, `ENABLE_LPA`, `HCI`, and Config values.

## Integration points
Included by `init_tlb_predef.S` and `reset_predef.S` to prune runtime discovery and select boot code blocks.

## Risks
There appears to be a suspicious test using `CFG4_M` against `C0_CONFIG3_VALUE`; if the mask does not match Config3's continuation bit, Config4/5 requirements may be wrong. All generated startup behavior depends on static values being accurate.

## Test/build signals
Preprocessor `#error` diagnostics are the first build signal. Additional confidence comes from comparing macro expansions with known Config register dumps for each supported target.
