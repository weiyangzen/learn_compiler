# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrInfo.cpp

Source group: `group-006550-862b98509a39`
Grouped report: `Docs/researches/groups/group-006550-862b98509a39_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrInfo.cpp`

Implements PowerPC `TargetInstrInfo` behavior for LLVM codegen: hazard recognizers, latency queries, machine-combiner rewrites, branch/select analysis and mutation, spill/load/store opcode selection, post-RA pseudo expansion, immediate folding, compare optimization, extension reasoning, loop pipeliner support, and memory-op clustering/disjointness. This is a central backend policy file tying PowerPC ISA quirks to generic LLVM `MachineInstr`/`MachineFunction` infrastructure.

Important symbols and configuration:
- CLI toggles gate major behaviors: `disable-ppc-ctrloop-analysis`, `disable-ppc-cmp-opt`, `crash-on-ppc-vsx-self-copy`, `ppc-old-latency-calc`, `ppc-fma-rp-factor`, `ppc-fma-rp-reduction`.
- Statistics track backend effects such as `CmpIselsConverted`, spill mode counts, and rotate-to-andi conversions.
- `FMAOpIdxInfo` plus `getFMAOpIdxInfo()` define opcode/operand mapping for FMA reassociation.
- `getFMAPatterns()`, `reassociateFMA()`, `finalizeInsInstrs()`, `shouldReduceRegisterPressure()` implement machine-combiner transforms for ILP and VSX register-pressure reduction, currently constrained to PPC64 + P9 vector + medium code model for const-pool reload synthesis.
- Branch/predicate core is split across `analyzeBranch()`, `insertBranch()`, `removeBranch()`, `reverseBranchCondition()`, `PredicateInstruction()`, `SubsumesPredicate()`, `ClobbersPredicate()`, and select helpers `canInsertSelect()` / `insertSelect()`.
- Immediate and compare optimization machinery is broad: `optimizeCompareInstr()`, `optimizeCmpPostRA()`, `foldImmediate()`, `convertToImmediateForm()`, `simplifyToLI()`, `transformToImmFormFedByAdd()/FedByLI()`, `combineRLWINM()`, `foldFrameOffset()`, and `instrHasImmForm()`.
- Spill/reload selection is target-tiered via `getSpillTarget()`, `getStoreOpcodesForSpillArray()`, `getLoadOpcodesForSpillArray()`, with many register-class-specific cases in `getSpillIndex()`.

Dependencies and integration role:
- Relies heavily on generated PPC tables and helpers from `PPCGenInstrInfo.inc`, `PPC.h`, `PPCInstrInfo.h`, `PPCInstrBuilder.h`, `PPCPredicates.h`, and subtarget/target-machine queries.
- Integrates with generic LLVM codegen components: `MachineInstr`, `MachineRegisterInfo`, `MachineMemOperand`, `RegisterClassInfo`, `RegPressureTracker`, `LiveIntervals`, `LiveVariables`, `ScheduleDAG`, `StackMaps`, `PatchPointOpers`, and pipeliner hooks.
- Post-RA lowering connects pseudo opcodes to concrete ISA forms: VSX memory pseudos, `LOAD_STACK_GUARD`, `PPCLdFixedAddr`, `SPILLTOVSR_*`, `CFENCE*`, MMA accumulator helpers, and AMO CSNE pseudos.
- ABI/subtarget rules are embedded in many places: SVR4 ABI sign/zext assumptions, Linux/glibc/tls stack guard handling, AIX exclusions, POWER generation hazard/noop choices, P8/P9/P10/P11 feature gating.

Risks and sharp edges visible here:
- Many transforms are correctness-sensitive and depend on kill flags, single-use assumptions, exact operand ordering, and same-block def-use locality; regressions here can silently miscompile.
- Several paths are deliberately partial or target-restricted: FMA register-pressure reduction supports only some opcodes/types/targets; some regclasses still `llvm_unreachable`; comments note missing POWER9 scheduling data and incomplete future opcode coverage.
- Post-RA transforms mutate opcodes/operands and sometimes recompute liveness opportunistically; any mismatch between implicit defs/uses and rewritten descriptors is dangerous.
- Immediate folding around `R0/X0` special semantics, VSX/Altivec spill-class swaps, and CR/CTR predicate handling are architecture-specific traps.
- Recursive extension reasoning/promotion (`isSignOrZeroExtended`, `promoteInstr32To64ForElimEXTSW`) is depth-limited and heuristic, so behavior can depend on local instruction shapes rather than whole-program facts.

Study notes:
- Read this as clusters of backend services rather than a single algorithm: scheduling, combiner, branching, RA spill logic, peepholes, pseudo expansion, and analysis hooks are interleaved.
- The FMA reassociation block is the densest optimization logic; follow `getFMAPatterns()` -> `genAlternativeCodeSequence()` -> `reassociateFMA()` -> `finalizeInsInstrs()`.
- For compare/immediate work, the main decision lattice runs through `analyzeCompare()`, `optimizeCompareInstr()`, `getForwardingDefMI()`, `instrHasImmForm()`, and the `transformTo*` helpers.
- For ABI/platform behavior, the most informative entry points are `expandPostRAPseudo()`, `copyPhysReg()`, `isSignOrZeroExtended()`, and spill opcode selection.
