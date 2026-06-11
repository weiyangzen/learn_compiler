# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ15.td

Source group: `group-006596-5b66bd2c4b9b`
Grouped report: `Docs/researches/groups/group-006596-5b66bd2c4b9b_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ15.td`

Purpose: z15-specific successor of the z14 schedule model, preserving the same structure while updating coverage and many latencies for newer instructions and faster FP/vector behavior.

Important symbols/configuration:
- `Z15Model` keeps the same core machine parameters as z14 but switches to `UnsupportedFeatures = Arch13UnsupportedFeatures.List`.
- Core helper/resource definitions are structurally identical to z14: same issue width, queue size, grouping writes, `RegReadAdv`, `LSULatency`, `WLat1..30`, and unit families.
- New visible instruction coverage includes `MVCRL`, `SELR*`, combined logical integer ops like `NCGRK`/`OCGRK`/`NNGRK`/`NOGRK`/`NOTGR`/`NXGRK`, extra message-security `KDSA`, more system-complex ops like `SORTL` and `DFLTCC`, vector byte-swap/load-store families (`VLBR*`, `VLEBR*`, `VSTBR*`, `VSTER*`), extra vector shifts (`VSLD`, `VSRD`), and vector string ops `VSTRS*`.
- Several FP/HFP/vector FP latencies are visibly reduced versus z14, especially many `VecBF`-backed conversions/arithmetic moving from 7/8-cycle style costs to 6/7-cycle style costs.

Dependencies:
- Same LLVM TableGen infrastructure and same reliance on external shared `SchedWrite`/feature declarations.
- Still regex-driven over instruction names, so it depends on SystemZ mnemonic naming stability.

Integration role:
- Per-subtarget schedule override for z15; enables the same backend machinery as z14 but with refined costs and expanded opcode-family support for Arch13-era instructions.
- Important for cost-sensitive optimization passes because it distinguishes newly introduced instructions instead of inheriting z14 defaults.

Risks:
- The file is largely copy-forward from z14; drift bugs are possible when updating only some latency families or adding only some mnemonic variants.
- Coarse `WLat30`/`MCD` modeling remains common for complex/system/assist instructions, so backend heuristics may not distinguish them well.
- New regexes for combined logical ops and vector byte-swap families increase the chance of coverage gaps if naming differs from expected suffixes like `Opt`, `Asm.*`, or width letters.

Study notes:
- Best diff anchors versus z14: `Arch13UnsupportedFeatures`, `MVCRL`, `SELR*`, combined logical ops, `KDSA`, `SORTL`, `DFLTCC`, new vector byte-swap/load-store rules, and lower FP/vector latencies.
- `POPCNT(Opt)?` broadens coverage compared with z14’s plain `POPCNT`.
- Resource topology is unchanged; the main evolution is instruction-set coverage plus retuned latency assignments.
