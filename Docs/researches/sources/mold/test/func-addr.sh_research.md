# Research: sources/mold/test/func-addr.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/func-addr.sh`
Purpose: checks function pointer equality for imported shared-library functions in a non-PIE executable. Important symbols/config: shared `fn`, executable stores `Func *const ptr = fn`, runtime prints `fn == ptr`. Dependencies/integration: guards PLT/function-address canonicalization. Risks/study notes: especially relevant on targets where call stubs and symbol addresses can diverge.
