# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding.s

Source group: `group-006932-5ac362b61d6b`
Grouped report: `Docs/researches/groups/group-006932-5ac362b61d6b_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding.s`
- Purpose: main general-purpose PPC64 MC encoding regression, spanning branch, CR, syscall, fixed-point load/store, arithmetic, compare, trap, logical, rotate/shift, system-register, and assorted newer facilities.
- Important symbols/config: uses symbolic fixups in branch tests (`fixup_ppc_br24`, `fixup_ppc_brcond14`, absolute variants), tests alias spellings (`sub` via `subf`, `li`-style behavior elsewhere), and includes both classic and newer instructions such as `setb`, `darn`, `addpcis`, `copy`/`paste.`, `msgsync`, `slbieg`, `stop`.
- Dependencies/integration: this is the broadest assembler-front-end regression here; it exercises fixup generation, instruction aliases, operand validation via accepted encodings, endian emission, and many opcode tables across ISA generations.
- Integration role: acts as the baseline safety net for the PowerPC backend’s normal integer/control instruction surface, complementing the more specialized FP/VMX/SPE files.
- Risks: coverage breadth comes with maintenance cost. There are explicit `FIXME` gaps for move-assist and parity instructions; some alias expectations are subtle and can break if printer or parser canonicalization changes. The file is also long enough that local regressions may be buried.
- Study notes: useful patterns include branch relocation kinds, DS-form low-bit constraints on some 64-bit memory ops, Rc/overflow suffix effects (`.` / `o`), and alias normalization such as `subf` checked as printed `sub`.
