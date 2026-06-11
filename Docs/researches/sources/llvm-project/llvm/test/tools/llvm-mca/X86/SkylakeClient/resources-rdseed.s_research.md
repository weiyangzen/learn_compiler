# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-rdseed.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-rdseed.s`
Same structure as `resources-rdrand.s`, but for `rdseed`. It asserts the same 1-uOp, 100-cycle, side-effecting low-throughput model across operand sizes. Integration role is parallel coverage for the seed-generation instruction family. Study note: because the expected profile matches `rdrand`, differences between the two are not encoded here; this is deliberate but limits diagnostic granularity.
