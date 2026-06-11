# Research: sources/llvm-project/llvm/lib/Transforms/IPO/ForceFunctionAttrs.cpp

Source group: `group-006645-7805dfa68b0a`
Grouped report: `Docs/researches/groups/group-006645-7805dfa68b0a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/ForceFunctionAttrs.cpp`
- Purpose: debugging/override pass that forcibly adds or removes function attributes from command-line lists or a CSV file.
- Important symbols/configuration: hidden options `-force-attribute`, `-force-remove-attribute`, `-forceattrs-csv-path`; helpers `hasConflictingFnAttr`, `addRequiredFnAttrs`, `wouldRemoveRequiredFnAttr`, and `forceAttributes`.
- Dependencies/integration: mutates `Function` attributes directly; CSV parsing uses `MemoryBuffer` and `line_iterator`; supports enum attrs and key/value string attrs from CSV.
- Risks/study notes: command-line add/remove lists are broad and final `Changed = true` is set whenever such lists are present, even if no per-function mutation occurred. Conflict logic is limited to a few known function-attribute combinations, so this is intentionally a blunt override tool rather than a verifier-driven system.
