# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/apple_names_verify_num_atoms.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/apple_names_verify_num_atoms.s`
Negative verifier case for `.apple_names` with zero atoms in the header. The expected error is `No atoms: failed to read HashData.`, validating that the verifier rejects structurally incomplete accelerator tables even if bucket/hash arrays are present. Integration is again with `-verify` only. Study note: this is a header-sanity test, not a DIE-resolution test.
