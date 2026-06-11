# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/lsl-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lsl-diagnostics.s`
Purpose: exhaustive diagnostics for `lsl` immediate, predicated-immediate, predicated-register, and unpredicated wide-register forms. Important rules: immediate ranges depend on element width, destructive forms require source/destination tying, element widths must match, predicates are restricted to `p0..p7`, and certain follow-on uses after `movprfx` are rejected as unpredictable. Risk: broad diagnostic surface means parser, matcher, alias, and movprfx-state changes can regress here.
