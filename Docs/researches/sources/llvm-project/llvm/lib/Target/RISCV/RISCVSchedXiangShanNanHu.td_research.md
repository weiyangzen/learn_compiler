# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedXiangShanNanHu.td

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedXiangShanNanHu.td`
Purpose: concrete `SchedMachineModel` for the XiangShan NanHu core. It assigns pipeline widths, latencies, proc resources, and bypass behavior for scalar integer, memory, FP, and selected bitmanip instructions.

Important symbols/configuration: `XiangShanNanHuModel` sets `MicroOpBufferSize=256`, `LoopMicroOpBufferSize=48`, `IssueWidth=6`, `LoadLatency=4`, `MispredictPenalty=11`, `CompleteModel=0`, and explicitly marks several extensions unsupported (`Zcmt`, `Zkr`, vector). Proc resources are small distributed queues/resources (`XS2ALU`, `XS2MDU`, `XS2MISC`, `XS2FMAC`, `XS2FMISC`, `XS2LD`, `XS2ST`). `WriteRes` entries map generic schedule writes from shared RISC-V schedule defs onto those resources and latencies.

Dependencies: relies heavily on generic sched symbols from `RISCVSchedule.td` plus extension-specific symbols from included/shared schedule files (`WriteIALU`, `WriteFMA64`, `WriteCLZ`, `UnsupportedSchedV`, etc.). `InstRW<[WriteIALU], (instrs COPY)>` ties generic `COPY` to the integer ALU model.

Integration role: this is the CPU-specific layer that the machine scheduler and cost model consume after instruction classes have already been named by shared RISC-V schedule definitions. The `ReadAdvance` table is the key bridge for modeling bypasses, especially `XS2LoadToALUBypass` and cascade FMA addend timing.

Risks: `CompleteModel = 0` means this is intentionally incomplete; unsupported extensions are explicitly blanked, but unmodeled supported ops may silently fall back to generic behavior. Comments admit LSQ is ignored and some numbers are estimated, so throughput/latency-sensitive tuning may diverge from hardware. Vector support is marked unsupported even though the generic schedule system supports it.

Study notes: useful patterns are the split between shared symbolic writes/reads and per-core `WriteRes`, the `ReleaseAtCycles` usage for long div/rem occupancy, and the selective load-to-ALU bypass class reused across many scalar ops.
