# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-bookII.s

Source group: `group-006930-ac68abf75f6d`
Grouped report: `Docs/researches/groups/group-006930-ac68abf75f6d_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-bookII.s`
- Purpose: encoding test for Book II cache-management, synchronization, reservation/atomic, time-base, and related extended mnemonic instructions.
- Important symbols/configuration: covers cache ops (`icbi`, `icbt`, `dcbt*`, `dcbtst*`, `dcbz`, `dcbst`, `dcbf/dcbfl/dcbflp`), sync/barrier ops (`isync`, `sync`, `eieio`, `mbar`, `wait*`), reservation instructions (`lbarx/lharx/lwarx/ldarx/lqarx`, `stwcx./stdcx./stqcx.`), atomic-table forms (`lwat/ldat/stwat/stdat`), and time-base accessors (`mftb`, `mftbl`, `mftbu`, `mttbl`, `mttbu`).
- Dependencies: depends on `llvm-mc` encoding support for both canonical mnemonics and aliases, plus FileCheck verification of endian-swapped byte order.
- Integration role: validates low-level synchronization/cache-control instructions that kernels, runtimes, and atomics implementations rely on, especially alias normalization and operand defaults.
- Risks: some operations are marked `FIXME` and therefore untested (`stbcx.`, `sthcx.`); the file also relies on defaulted operands like omitted third/fourth args, so parser behavior changes could affect many checks.
- Study notes: a recurring pattern is alias equivalence, e.g. `dcbtct` and `dcbtds` collapsing to `dcbt`, `msync/hwsync/lwsync/ptesync` collapsing to specific `sync` encodings, and omitted reservation hints defaulting to zero.
