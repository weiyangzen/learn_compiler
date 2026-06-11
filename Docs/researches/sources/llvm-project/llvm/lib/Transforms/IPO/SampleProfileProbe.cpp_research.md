# Research: sources/llvm-project/llvm/lib/Transforms/IPO/SampleProfileProbe.cpp

Source group: `group-006652-462656c85d19`
Grouped report: `Docs/researches/groups/group-006652-462656c85d19_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/SampleProfileProbe.cpp`
Purpose: inserts pseudo probes and related metadata used by probe-based sample profiling, plus verification and post-transform distribution-factor repair passes.

Important symbols/configuration:
- `SampleProfileProber` computes block/call probe IDs, CFG hash, and instruments one function.
- `PseudoProbeVerifier` is a pass-instrumentation callback helper that checks stability of probe distribution factors after passes.
- `PseudoProbeUpdatePass` recomputes distribution factors using `BlockFrequencyInfo`.
- Key flags: `verify-pseudo-probe`, `verify-pseudo-probe-funcs`, `update-pseudo-probe`.

Dependencies:
- Uses EH/block classification helpers (`computeEHOnlyBlocks`, unreachable detection), pseudo-probe intrinsics/metadata, CRC hashing (`JamCRC`), debug info, `BlockFrequencyInfo`, and `TargetMachine`.
- Encodes callsite probe identity into the DWARF discriminator via `PseudoProbeDwarfDiscriminator`.

Integration role:
- `SampleProfileProbePass::run` pre-creates module metadata `llvm.pseudo_probe_desc`, then instruments every defined function.
- Function hashes combine CFG successor structure and number of indirect callsites; probe descriptors are emitted as named metadata for later profile correlation.
- `PseudoProbeUpdatePass` adjusts duplicated/over-counted probes after transforms by normalizing per-probe execution sums.

Risks:
- Instrumentation deliberately ignores EH-only, unreachable, and invoke-normal-destination blocks to stabilize IDs/checksums; profile fidelity trades off against stability.
- Probe IDs are limited by the lower 16 discriminator bits; oversized functions trigger a warning and incomplete instrumentation.
- Artificial debug locations may be synthesized for probes/calls lacking `!dbg`; this preserves contextability but weakens source fidelity.
- Hash stability depends on `getOriginalTerminator` reconstructing pre-split CFG behavior correctly.

Study notes:
- `computeBlocksToIgnore`, `computeProbeId`, and `computeCFGHash` are the key pre-instrumentation stages.
- Block probes become explicit intrinsic calls; call probes are encoded into existing debug discriminators instead of new IR metadata.
- Verifier logic keys probe factors by `(ProbeId, inline-callstack-hash)` to distinguish duplicated/inlined contexts.
