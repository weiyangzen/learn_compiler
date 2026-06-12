# Research: sources/yasm/modules/arch/x86/gen_x86_insn.py

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8a1a0cff8dcc_0001: lines 1-7535
- chunk_eb8a96b21d9f_0002: lines 7536-8516

## Synthesized Findings

### chunk_8a1a0cff8dcc_0001 lines 1-7535

# Chunk Research: chunk_8a1a0cff8dcc_0001

Source path: `sources/yasm/modules/arch/x86/gen_x86_insn.py`  
Line range: 1-7535

## Purpose

This chunk is the front and main body of Yasm's x86 instruction-table generator. It defines the Python-side data model for operands, instruction forms, instruction keywords, prefixes, GAS/NASM keyword tables, and C/gperf output helpers, then populates most of the x86/x86-64 instruction database through `add_group()`, `add_insn()`, and `add_prefix()` calls. The line range ends in the middle of the AMD SSE4a instruction section, before the final AMD XOP/FMA4, XSAVE/MOVBE/BMI/SHA/ADX/TBM/3DNow/VIA/Cyrix/prefix/output tail.

## APIs And Data Model

- `lprint(s, f=stdout, e='\n')` is a tiny output helper used for generated files and warnings.
- `cpu_lcd(cpu1, cpu2)` computes the lowest common denominator CPU/feature set for generated instruction aliases. It relies on ordered CPU and feature lists plus unordered flags like `Priv`, `Prot`, `Undoc`, and `Obs`.
- `Operand` captures one operand descriptor: `type`, `size`, relaxation allowance, destination encoding role, type modifier, and optimization tag. `__str__()` serializes it into a C initializer using `OPT_*`, `OPS_*`, `OPTM_*`, `OPA_*`, and `OPAP_*` constants.
- `GroupForm` is the core instruction-form object. It folds parser filters, CPU requirements, flags, suffix handling, operation size, default 64-bit size, legacy prefixes, VEX/XOP prefix encodings, opcode bytes, spare ModRM fields, operands, and modifier lists into a generated `x86_insn_info` initializer.
- `Insn` represents a mnemonic entry pointing to a group. It can carry parser-specific visibility, fixed suffix, instruction-level modifiers, CPU overrides, misc flags, and AVX-only behavior. `auto_cpu()` and `auto_misc_flags()` infer common requirements from matching group forms.
- `Prefix` represents prefix pseudo-instructions for gperf keyword tables.
- Global registries are `groups`, `groupnames_ordered`, `insns`, `gas_insns`, and `nasm_insns`. The public construction API in this script is `add_group()`, `add_insn()`, and `add_prefix()`.
- Output helpers in this chunk are `finalize_insns()`, `output_insns()`, `output_gas_insns()`, `output_nasm_insns()`, and `output_groups()`. The actual calls that generate `x86insns.c`, `x86insn_gas.gperf`, and `x86insn_nasm.gperf` are outside this chunk at the end of the file.

## Control Flow

Execution is top-level and data-driven. Importing or running the script initializes constants, defines classes/functions, then executes thousands of table-construction calls in source order. `add_group()` appends `GroupForm` objects to a group and records the group name in insertion order. `add_insn()` appends `Insn` objects under a mnemonic. `add_prefix()` writes immediately to parser-specific prefix maps.

The later output phase depends on all top-level construction having completed. `finalize_insns()` walks `insns`, expands GAS suffix variants, detects duplicate parser keywords, auto-infers CPU/misc flags from matching group forms, and populates `gas_insns` and `nasm_insns`. `output_groups()` deduplicates operand-list suffixes into one shared `insn_operands[]` array, assigns `all_operands_index` on every `GroupForm`, then emits one `x86_insn_info` array per unique group name.

Instruction groups use modifiers such as `Op0Add`, `Op1Add`, `Op2Add`, `SpAdd`, `PreAdd`, `Imm8`, `SetVEX`, `OpSizeR`, `AdSizeR`, and `DOpS64R` as compact directives consumed by downstream x86 encoding code. Operand `dest` values such as `EA`, `EA64`, `Spare`, `SpareVEX`, `VEX`, `EAVEX`, `JmpRel`, `JmpFar`, `Imm`, `Op0Add`, `Op1Add`, and `VEXImmSrc` encode where parsed operands feed ModRM/opcode/VEX/immediate fields.

## Instruction Coverage In This Chunk

Lines 645-2247 define general integer groups and mnemonics: empty/not64 placeholders, simple one/two/three/four-byte opcode templates, `mov` and `movabs`, sign/zero-extension moves, stack operations, exchange, port I/O, `lea`, segment loads, flag operations, arithmetic, inc/dec, mul/div/test, AAD/AAM, conversion, `imul`, and shift/rotate families.

Lines 2248-3206 define control-flow, condition, string, bit, interrupt, and protection instructions: `call`, `jmp`, GAS far call/jump forms, returns, `enter`/`leave`, conditional jumps, loop/jcxz forms, `setcc`, string operations including special handling for `cmpsd` and `movsd`, bit tests/scans, `int`/`iret`/`hlt`/`nop`, and protected-mode register/table instructions.

Lines 3207-3817 define x87 and early CPU-extension coverage: x87 constants/control, load/store, compare, arithmetic, integer x87 operations, control-word/status operations, `bswap`, `xadd`, `cmpxchg`, cache/privileged operations, `cpuid`, MSR/TSC operations, `cmpxchg8b`, sysenter/sysexit, FXSAVE/FXRSTOR, `cmovcc`, `fcmovcc`, `fcomi`, `movnti`, `clflush`, fences, and `pause`.

Lines 3818-5594 define MMX, SSE, and SSE2-heavy groups: `movd`, `movq`, packed integer operations, packed shifts, SSE scalar/packed arithmetic, conversions, compares, moves, mask moves, MXCSR load/store, extraction/insertion, SSE2 packed double/scalar double variants, VMX/SMX entries, and AVX aliases layered onto shared groups where possible.

Lines 5595-6820 define SSE3, SSSE3, SSE4.1/SSE4.2, and most AVX table entries. This includes horizontal add/sub, duplicate-loads, monitor/mwait, `lddqu`, SSSE3 packed absolute/sign/align groups, SSE4 integer/min/max/blend/dot/round/string/CRC/extract/insert groups, AVX-specific two-operand exceptions, conversion shape variants, broadcasts, insert/extract 128-bit lanes, zeroing, mask moves, permutes, and VEX-specific forms.

Lines 6821-7130 define AVX2-specific groups visible in this chunk: variable and immediate permutes, `vperm2i128`, broadcast byte/word/dword/qword forms from register or memory, vector variable shifts, mask moves, `vpblendd`, and gather forms using `MemXMMIndex`/`MemYMMIndex`.

Lines 7131-7535 define TSX, Intel FMA, AES, PCLMULQDQ, RDRAND/RDSEED, FSGSBASE, F16C conversion, and the beginning of AMD SSE4a. TSX contributes `xacquire`/`xrelease` prefixes plus `xabort`, `xbegin`, `xend`, and `xtest`. FMA generates `vfmadd*`, `vfmsub*`, `vfnmadd*`, and `vfnmsub*` families from order/precision loops. AES and CLMUL provide SSE and AVX forms. The chunk ends after the start of the `movntsd` group, before its operand list closes.

## State And Dependencies

The generator state is entirely process-local Python global state. There is no persistent state until the final output calls in the file tail. Output correctness depends on this chunk's top-level side effects being complete before `finalize_insns()` and `output_groups()` are called.

This chunk depends on downstream C-side constants and encoder semantics not defined here: CPU flags (`CPU_*`), suffix flags (`SUF_*`), misc flags (`ONLY_64`, `NOT_64`, `ONLY_AVX`, `NOT_AVX`), operand type/size constants, operand destination constants, operand transform constants, and modifier constants. The tables assume those names are accepted by Yasm's x86 parser/encoder headers.

The chunk also depends heavily on the rest of this same source file. Groups declared here are referenced by later mnemonics, and later groups/mnemonics share global registries with this chunk. Prefix definitions and the final `output_*` calls are outside the requested range.

## Risks And Edge Cases

- `cpu_lcd()` appears to compute `cpu2mincpu` from `cpu1cpus` instead of `cpu2cpus`. That can understate or overstate the inferred CPU baseline for generated aliases when group forms differ by CPU generation.
- `GroupForm.__str__()` and `Insn.__str__()` enforce compact generated struct limits: at most four modifiers and at most three CPU flags. Several comments mention groups being split because modifier capacity is exhausted; future additions can fail at generation time if they exceed those caps.
- VEX and XOP prefix construction rejects unsupported W/L values and rejects conflicting legacy prefixes. Table entries that combine `prefix`, `vex`, `xop`, and explicit `VEXL*`/`XOP*` modifiers must stay consistent with this encoding contract.
- GAS suffix expansion is subtle. `gen_suffix`, `suffixes`, `suffix`, and `req_suffix` interact with `finalize_insns()` to generate multiple keyword spellings. Parser-specific aliases such as GAS `movabs`, `loopw/l/q`, string instruction aliases, and far call/jump forms are easy to regress.
- Many forms intentionally use `relaxed=True` to permit ambiguous memory sizes or optimized encodings. Comments call out places where relaxation is disabled in 64-bit mode to avoid ambiguity.
- Operand-list deduplication in `output_groups()` relies on `Operand.__eq__()` and contiguous-list matching. Any new operand field must update equality and string serialization together or operand sharing can become incorrect.
- The chunk mixes Python 2 compatibility (`version_info`, `itervalues`) with Python 3 execution. The code mostly handles both, but generated ordering depends on sorted keys and insertion-order side arrays rather than dict ordering.
- The chunk ends mid-expression at `movntsd`; this report cannot validate that group's closing operands or subsequent `add_insn()` calls from the requested line range alone.

## Unresolved Cross-Chunk References

- The `movntsd` group started at line 7531 is incomplete in this chunk. Its remaining operand, closing call, `add_insn("movntsd", ...)`, and neighboring `movntss` definition appear immediately after the boundary.
- AMD XOP and FMA4 groups, XSAVE/XSAVEOPT, MOVBE, BMI/LZCNT, INVPCID, SHA, SMAP, ADX, TBM, 3DNow, AMD extensions, VIA PadLock, Cyrix, obsolete/undocumented instructions, and all final explicit prefixes are outside this chunk.
- `add_prefix()` entries for TSX are visible here, but the general prefix table section and REX/prefix pseudo-instructions are outside the range.
- The final output-generation calls are outside this chunk, so this chunk defines output APIs but does not itself show the script's terminal generation sequence.
- Several mnemonics in this chunk reference groups declared earlier in the same chunk but also rely on later forms or aliases outside the range for full parser behavior, especially where one group is shared by SSE/AVX/AVX2 families.


### chunk_eb8a96b21d9f_0002 lines 7536-8516

# Chunk Research: chunk_eb8a96b21d9f_0002

Source path: `sources/yasm/modules/arch/x86/gen_x86_insn.py`
Line range: 7536-8516

## Scope

This chunk is the final data-registration slice of Yasm's x86 instruction generator. It finishes the AMD SSE4a `movntsd`/`movntss` area, defines AMD XOP and FMA4 groups, adds later Intel extension instructions, AMD/VIA/Cyrix/obsolete instruction groups, then calls `finalize_insns()`. After finalization it registers parser prefixes and emits the three generated outputs: `x86insns.c`, `x86insn_gas.gperf`, and `x86insn_nasm.gperf`.

The range is executable Python at module top level. Its main API effect is not to expose functions, but to mutate the generator's global instruction and prefix registries through `add_group()`, `add_insn()`, `add_prefix()`, and `finalize_insns()`.

## APIs And Data Defined

- `add_group()` calls append `GroupForm` instances into global `groups` and `groupnames_ordered`. This chunk defines reusable encoding groups such as `vfrc_pdps`, `vpcmov`, `vpcom`, `vphaddsub`, `vpma`, `vpperm`, `vprot`, `amd_vpshift`, `fma_128_256`, `fma_128_m32`, `fma_128_m64`, `xsaveopt64`, `movbe`, several BMI/ADX VEX GPR helper groups, `bextr`, `invpcid`, `intel_SHA*`, `xop_gpr_reg_rm_09`, `now3d`, `cmpxchg16b`, `invlpga`, `skinit`, `svm_rax`, `padlock`, `cyrixmmx`, `pmachriw`, `rdwrshr`, `rsdc`, `cyrixsmm`, `svdc`, `ibts`, `umov`, and `xbts`.
- `add_insn()` calls append `Insn` objects into global `insns`. Visible instruction families include AMD SSE4a non-temporal scalar stores, AMD XOP vector instructions, AMD FMA4, Intel XSAVE/XSAVEOPT, MOVBE, BMI1/BMI2, INVPCID, SHA, SMAP, ADX, AMD TBM, 3DNow!, AMD syscall/SVM/Zen-era additions, VIA PadLock, Cyrix MMX/SMM, and obsolete or undocumented opcodes.
- `Operand(...)` entries describe each group form's parser-visible operand contract and encoder placement, using types such as `SIMDReg`, `SIMDRM`, `Mem`, `RM`, `Reg`, `Imm`, `MemrAX`, `MemEAX`, `Creg`, and `SegReg`, with destinations like `Spare`, `EA`, `VEX`, `VEXImmSrc`, `Imm`, and `AdSizeEA`.
- Encoding metadata uses `cpu`, `suffix`, `opersize`, `def_opersize_64`, `prefix`, `opcode`, `spare`, `vex`, `vexw`, `xop`, `xopw`, `only64`, `not64`, `onlyavx`, and modifier names such as `Op1Add`, `Op2Add`, `SpAdd`, `PreAdd`, and `Imm8`.
- `finalize_insns()` is invoked at line 8470. It consumes all instruction/group registrations accumulated across the whole file, resolves GAS/NASM parser keyword entries, expands GAS suffix forms, detects duplicate parser keywords, computes automatic CPU and misc flags, and fills global `gas_insns` and `nasm_insns`.
- Prefix registration after finalization adds operand-size prefixes (`o16/o32/o64` for NASM, `data16/data32/data64`, `word/dword/qword` for GAS), address-size prefixes (`a16/a32/a64`, `addr16/addr32/addr64`, `aword/adword/aqword`), lock/rep variants, GAS branch-hint segment prefixes (`ht`, `hnt`), and explicit GAS REX/REX64 prefixes.
- Output generation writes generator products in the current working directory: `output_groups(open("x86insns.c", "wt"))`, `output_gas_insns(open("x86insn_gas.gperf", "wt"))`, and `output_nasm_insns(open("x86insn_nasm.gperf", "wt"))`.

## Control Flow

Control flow is mostly linear module import/execution: declarations are executed immediately and mutate global registries. Several loops compact large instruction matrices:

- The `vpcom` loop maps element suffixes (`b`, `d`, `w`, `q`, unsigned variants) to opcode modifiers, then creates immediate-condition forms plus named condition forms (`lt`, `le`, `gt`, `ge`, `eq`, `neq`, `false`, `true`) and `ne` aliases.
- The `vprot` and `amd_vpshift` loops enumerate byte/word/dword/qword suffixes and derive modifier opcodes arithmetically.
- The FMA4 scalar loop creates `fma_128_m32` and `fma_128_m64` group forms for register and memory variants, including an alternate operand ordering when `vexw=1`.
- The MOVBE loop creates `w/l/q` load and store forms with matching operand sizes and opcodes `0F 38 F0` and `0F 38 F1`.
- BMI/ADX/TBM helper loops create 32-bit `l` and 64-bit `q` suffixed group forms, generally excluding 16-bit forms.
- The `sysret` loop creates unsuffixed, `l`, and `q` spellings with the same opcode and privileged AMD CPU flags.
- The prefix loops generate paired NASM/GAS operand-size and address-size prefixes, and generate 16 GAS explicit REX names from REX bit suffix combinations.

After all instruction groups are registered, `finalize_insns()` is a major control-flow boundary: instruction registration is closed, parser maps are built, and prefix registration happens afterward by directly adding `Prefix` objects into `gas_insns` and/or `nasm_insns`. The final three output calls serialize the completed group table and parser keyword maps.

## State And Data Effects

- The chunk mutates `groups`, `groupnames_ordered`, and `insns` until line 8468, then mutates `gas_insns` and `nasm_insns` through `finalize_insns()` at line 8470.
- Prefix registration after finalization mutates `gas_insns` and `nasm_insns` again, this time inserting `Prefix` entries instead of `Insn` entries. Prefix names may share the same generated gperf namespace as instructions, so name collisions are a real global-state concern.
- `GroupForm` construction normalizes some metadata before output. For example, VEX forms add `ONLY_AVX` and convert `prefix` into VEX pp bits; XOP forms encode XOP W/L bits into `special_prefix`; 32-bit `Reg`/`RM`/`Imm` operands can add `CPU_386`; 64-bit operands or `opersize=64` add `ONLY_64`.
- Many instructions in this chunk rely on automatic CPU inference from their groups by leaving `cpu` unset on `add_insn()`. Others override CPU at the instruction level, such as `xgetbv`, `xsetbv`, `tzcnt`, BMI/ADX mnemonics, SHA mnemonics, and some 3DNow!/Athlon forms.
- Final output writes files as side effects in the process working directory, not relative to the script path. Running this script from a different directory changes where the generated files appear.

## Dependencies

- This chunk depends on earlier definitions of `Operand`, `GroupForm`, `Insn`, `Prefix`, `add_group`, `add_insn`, `add_prefix`, `finalize_insns`, `output_groups`, `output_gas_insns`, and `output_nasm_insns`.
- It depends on many reusable groups defined before this chunk, including `threebyte`, `twobyte`, `twobytemem`, `onebyte`, and `cnt`. For example `xgetbv`, `xsetbv`, `clac`, `stac`, `swapgs`, `rdtscp`, SVM single-opcode instructions, and `monitorx`/`mwaitx`/`clzero` reference `threebyte`; `xsave`, `xrstor`, `xsaveopt`, and `prefetch` use `twobytemem`; `tzcnt` and `lzcnt` use `cnt`.
- The beginning of this requested range is a continuation from the previous chunk: line 7536 is the tail of the `movntsd` group form that starts before line 7536. The `add_insn("movntsd", "movntsd")` call depends on that group being complete.
- Generated C output depends on downstream C enum and struct definitions for operand types, operand sizes, operand destinations, CPU flags, misc flags, GAS suffix flags, and modifier constants. This Python chunk emits symbolic names such as `OPT_SIMDReg`, `OPA_VEXImmSrc`, `MOD_Op1Add`, and `CPU_XOP`; those must exist in the Yasm x86 backend.
- The generated `.gperf` files depend on gperf-compatible formatting from `output_insns()` and on parser code expecting `insnprefix_gas_find` and `insnprefix_nasm_find` lookup functions.

## Risks And Invariants

- Instruction keyword uniqueness is global. `finalize_insns()` raises on duplicate GAS or NASM keywords; adding an instruction or prefix name in this chunk can collide with any earlier chunk.
- Group names are global and intentionally reused for multiple forms. A new `add_group()` with an existing name expands that group for every `add_insn()` referencing it, including references outside the local visual section.
- Modifier order is part of the encoding contract. For helper groups with `modifiers=["PreAdd", "Op1Add", "Op2Add"]` or similar, the numeric list passed to `add_insn()` must align exactly with those modifier slots.
- VEX/XOP operand destinations encode operand placement, not just documentation. Swapping `Spare`, `EA`, `VEX`, or `VEXImmSrc` changes ModRM/VEX/imm-source encoding.
- `GroupForm.__str__()` supports only up to four modifiers and three CPU entries. Several visible forms are near those limits, especially CPU lists with architectural generation plus feature/vendor/privilege flags.
- Suffix behavior is subtle. `suffix=sfx` on groups appends a `Z` suffix unless `req_suffix` is set, so GAS may accept both suffixed and unsuffixed forms for some groups. That behavior is inherited from `GroupForm`, not explicit in this chunk.
- The `bextr` group mixes BMI1 VEX and TBM XOP alternate forms under one mnemonic. CPU and misc flag inference therefore depends on the combined forms unless overridden, and a consumer must distinguish the register-third-operand form from the immediate-third-operand form.
- `finalize_insns()` occurs before prefix insertion. Prefix names are assigned straight into parser dictionaries by `add_prefix()` and do not go through the same duplicate checks as instruction keywords in `finalize_insns()`.
- The output calls open files without context managers. In normal script termination the files close, but exceptions during output could leave partially written generated artifacts.

## Unresolved Cross-Chunk References

- The full definition of the `movntsd` group starts before line 7536, so this chunk alone cannot verify its `cpu`, `prefix`, `opcode`, or first operand line.
- Earlier instruction groups referenced by this chunk (`threebyte`, `twobyte`, `twobytemem`, `onebyte`, `cnt`, and general infrastructure groups) are outside the requested range.
- The definitions of helper classes and finalization/output functions are outside the chunk; this report infers their effects from nearby inspected code rather than from definitions inside lines 7536-8516.
- CPU feature ordering and valid flag names are declared near the top of the file, outside this chunk. Correctness of flags such as `XOP`, `FMA4`, `XSAVEOPT`, `INVPCID`, `SHA`, `SMAP`, `ADX`, `TBM`, `SVM`, `PadLock`, `Cyrix`, `SMM`, `Obs`, and `Undoc` depends on those earlier tables and downstream C constants.
- The generated files are not shown here. Whether all emitted symbolic constants are accepted by the backend depends on C-side definitions and build integration outside this chunk.

