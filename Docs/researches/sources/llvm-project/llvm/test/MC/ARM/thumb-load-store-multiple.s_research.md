# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-load-store-multiple.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-load-store-multiple.s`
Negative and profile-dependent positive test for Thumb load/store-multiple and push/pop register-list legality. It checks SP/PC/LR restrictions, IT-block placement rules for instructions touching `pc`, and a few valid `v7a` behaviors such as `pop {sp}` lowering to `ldr sp, [sp], #4`. Its role is enforcing architectural register-list semantics and instruction-placement rules.
