# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ16.td

Source group: `group-006596-5b66bd2c4b9b`
Grouped report: `Docs/researches/groups/group-006596-5b66bd2c4b9b_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ16.td`

Purpose: z16 scheduling model, again using the same TableGen framework but extending instruction coverage further and introducing a second floating-point divide/sqrt resource timing class for faster short-format operations.

Important symbols/configuration:
- `Z16Model` changes only the feature gate to `UnsupportedFeatures = Arch14UnsupportedFeatures.List`; issue width, queue size, load latency, post-RA scheduling, and branch mispredict penalty remain the same.
- Structural helpers remain, but z16 adds `VecFPd20` on `Z16_VecFPdUnit` with `ReleaseAtCycles = [20]` beside the existing 30-cycle `VecFPd`.
- Some branch modeling changes: `B(R)?X(H|L).*` uses `[FXa2, FXb, GroupAlone]` rather than the z14/z15 two-`FXb` form.
- New visible coverage includes `NNPA`, NNP assist vector ops `VCFN`, `VCLFNL/H`, `VCRNF`, extra packed-decimal vector ops (`VSCH*P`, `VSCSHP`, `VCSPH`, `VCLZDP`, `VSRPR`, `VPKZR`, `VUPKZH`, `VUPKZL`), system ops `LBEAR`, `STBEAR`, `RDP`, `QPACI`, and broader `LPSW(E)?(Y)?`.
- Floating-point tuning uses the new 20-cycle class for selected scalar/vector/hfp single-precision divide and sqrt paths: e.g. `SQEBR`, `DEB`, `DEBR`, `SQER`, `DE`, `DER`, `WFDSB`, `WFSQSB`.

Dependencies:
- Same LLVM TableGen scheduling machinery and same external shared declarations as earlier files.
- Heavily depends on matching backend mnemonic spelling for new AI/NNP, packed-decimal, and system instructions.

Integration role:
- Arch14-era schedule specialization for SystemZ, especially important for newer AI/NNP and decimal/vector instructions and for distinguishing faster short FP divide/sqrt behavior from the generic 30-cycle path.
- Continues to be the instruction-family-to-resource bridge used by schedulers and cost heuristics.

Risks:
- `VecFPd20` introduces a second timing class on the same blocking unit; misclassification of instructions between `VecFPd` and `VecFPd20` would skew performance modeling noticeably.
- New system/assist instructions are still often modeled coarsely with `MCD`, which limits fidelity.
- Large regex surface keeps maintenance risk high; z16-specific additions are easy to miss when new mnemonics are added elsewhere.

Study notes:
- The defining z16 delta is not resource topology except for `VecFPd20`; it is targeted latency refinement plus new instruction-family coverage.
- Useful diff checkpoints versus z15: `VecFPd20`, `NNPA`, NNP vector ops, extra vector packed-decimal ops, `LBEAR`/`STBEAR`, `RDP`, `QPACI`, and shorter divide/sqrt schedules for selected FP/HFP/vector paths.
- When studying performance intent, focus on which ops still use `VecFPd` 30-cycle blocking versus the new 20-cycle class.
