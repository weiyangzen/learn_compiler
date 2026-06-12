# Research: sources/llvm-project/polly/test/ScopInfo/phi_not_grouped_at_top.ll
## Purpose
Checks robustness on IR where phi nodes are not arranged in the usual grouped-at-block-top pattern around exception-related labels.

## Important APIs/Data Structures
- Defined IR function(s): `@funb()`.
- Declared callable dependency/dependencies: `@funa`, `@generic_personality_v0`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `bb117`, `bb121`.
- Instruction mix relevant to ScopInfo: 2 phi, 0 getelementptr, 0 load, 0 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- External declarations/intrinsics: `@funa`, `@generic_personality_v0`.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@funb`.

## Risks
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<prepare>' -disable-output < %s`.
- No `CHECK:` directives are present; successful parsing/building of the test IR is the observable signal if this file is run by lit.
