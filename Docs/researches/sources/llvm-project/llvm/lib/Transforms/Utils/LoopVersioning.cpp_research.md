# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LoopVersioning.cpp

Source group: `group-006693-d69862c51cf6`
Grouped report: `Docs/researches/groups/group-006693-d69862c51cf6_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LoopVersioning.cpp`
Purpose: implements loop versioning around runtime alias/SCEV predicates, creating checked and unchecked loop clones and optionally annotating the optimized clone with no-alias metadata.

Important symbols/configuration:
- `LoopVersioning::versionLoop` emits mem/SCEV runtime checks in the preheader, splits the preheader, clones the loop with preheader, and branches between original and cloned variants.
- `addPHINodes` repairs uses of loop-defined values outside the loop by creating/augmenting exit phis spanning both versions.
- `prepareNoAliasMetadata`, `annotateLoopWithNoAlias`, `getNoAliasMetadataFor`, `annotateInstWithNoAlias` convert runtime pointer checking groups into alias scopes/noalias metadata.
- Hidden flag `loop-version-annotate-no-alias` controls metadata attachment.
- `runImpl` only versions innermost loops that are simplify+rotated and have runtime pointer or SCEV predicates, excluding convergent-op loops.

Dependencies:
- Depends on `LoopAccessInfo`/`RuntimePointerChecking`, `ScalarEvolution`, `LoopInfo`, `DominatorTree`, cloning utilities, and loop helpers from `LoopUtils.cpp`.

Integration role:
- Serves as the transformation layer between loop-access analysis results and concrete CFG duplication, giving later passes a speculative no-alias path.

Risks:
- Comment notes cloned form does not fully preserve `LoopSimplify` because both versions join at one exit; code repairs dedicated exits afterward but shape sensitivity remains.
- After versioning it clears `LAIs`, signaling analysis invalidation across the function.
- No-alias metadata is only as precise as pointer-group mapping; missed or mismapped pointers reduce benefit or risk unsound assumptions if upstream analysis is wrong.

Study notes:
- The central sequence is: build check -> split preheader -> clone -> conditional branch -> repair exit phis -> re-form dedicated exits.
- The metadata preparation logic is compact and shows how alias scopes are synthesized from runtime disambiguation groups.
