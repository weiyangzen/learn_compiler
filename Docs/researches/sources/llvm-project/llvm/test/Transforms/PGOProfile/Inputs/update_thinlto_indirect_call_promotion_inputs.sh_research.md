# Research: sources/llvm-project/llvm/test/Transforms/PGOProfile/Inputs/update_thinlto_indirect_call_promotion_inputs.sh

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/PGOProfile/Inputs/update_thinlto_indirect_call_promotion_inputs.sh`
Purpose: regeneration script for ThinLTO indirect-call-promotion PGO inputs. Important steps/config: takes one `clang` path, creates `lib.h`, `lib.cc`, and `main.cc`, sets cleanup via `trap`, builds with `-fprofile-generate=. -O2 -fuse-ld=lld`, then runs `a.out` to produce `thinlto_indirect_call_promotion.profraw`. Dependencies/integration: depends on clang, lld, raw profile runtime, and current-directory management; generates a profile where `global_func` makes two indirect calls, one to an internal callee and one external. Risks/study notes: script is intentionally minimal but assumes working directory changes and cleanup succeed.
