# Research: sources/llvm-project/llvm/test/TableGen/aarch64-apple-tuning-features.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/aarch64-apple-tuning-features.td`
Integration test against real `AArch64.td` records via `-print-records`. It asserts the resolved `Implies` lists for Apple tuning features (`TuneAppleA7`..`TuneAppleM5`) after inheritance and add/remove deltas, using `sed` normalization and `FileCheck`. Study note: this is a high-value configuration lockfile for subtarget-tuning feature composition.
