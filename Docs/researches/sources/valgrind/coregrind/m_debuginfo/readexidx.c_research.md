# Research: sources/valgrind/coregrind/m_debuginfo/readexidx.c

## Purpose

`readexidx.c` translates ARM32 EHABI `.ARM.exidx` and `.ARM.extab` unwind data into Valgrind's normal CFI representation. It is compiled only for `VGA_arm`. The file exists because ARM EXIDX is not DWARF CFI, but Valgrind's stack unwinder consumes `DiCfSI_m` records; this module extracts EXIDX bytecode, decodes ARM unwind opcodes, summarises them into pseudo-CFI, and adds those records to `DebugInfo`.

## Important APIs and Data Structures

- `ML_(read_exidx)(DebugInfo*, exidx_img, exidx_size, extab_img, extab_size, text_last_svma, text_bias)` is the public entry point. It iterates EXIDX table entries and emits CFI rows via `ML_(addDiCfSI)`.
- `MemoryRange` records a start address and length for bounds checks. `MemoryRange__init` rejects wraparound; `MemoryRange__covers` validates every source and destination read/write.
- `ExidxEntry` models the ARM table pair `{ UInt addr; UInt data; }`.
- `Prel31ToAddr` interprets ARM PREL31 offsets by sign-extending bit 30 and adding the offset to the word's own address.
- `ExtabEntryExtract` turns one EXIDX table entry into a flat bytecode buffer, handling inline compact entries, referenced extab compact entries, `CANT_UNWIND`, personality numbers, extra data words, and synthetic `FINISH` termination.
- `ExtabCmd` and `ExtabData` are the intermediate decoded command representation used between opcode parsing and CFI summarisation.
- `ExtabEntryDecode` parses bytecode opcodes into `ExtabData` commands and immediately feeds them to `TranslateCmd`.
- `SummState` holds the `DiCfSI_m` under construction, the tracked virtual stack pointer offset, and the destination `DebugInfo`.

## Control Flow

`ML_(read_exidx)` starts by wrapping the incoming `.exidx` and `.extab` address ranges in `MemoryRange` guards. It then treats the `.exidx` bytes as an array of `ExidxEntry` pairs. For each entry, it computes the function start AVMA from `entry->addr` with PREL31 translation. The next entry gives the function end; for the final entry, the function end is approximated from `text_last_svma + text_bias`, but only if the resulting range is plausible and within one page.

For each function range, `ExtabEntryExtract` copies unwind instructions into a bounded local buffer. Compact inline entries are read directly from `entry->data`; referenced entries use PREL31 to reach `.extab`. Generic-model handlers are rejected because they imply arbitrary code execution that cannot be represented as static CFI. Valid compact personality forms are converted into byte sequences, and a missing `FINISH` opcode is appended.

`AddStackFrame` initialises a summariser with CFA as `SP`/`R13` relative and all tracked registers unknown. `ExtabEntryDecode` then scans the bytecode buffer. It recognises stack-pointer increments/decrements, register pops, register-to-SP assignments, VFP pops, Wireless MMX pops, reserved encodings, and explicit/refused finish opcodes. Each decoded command is passed to `TranslateCmd`.

`TranslateCmd` updates the summariser state. Stack adjustments modify `vsp_off`; register pops set tracked register rules to `CFIR_MEMCFAREL` at the current VSP offset and advance the VSP; `FINISH` copies LR/R14 into PC/return-address rules when needed. Some operations cannot be summarised in the available `DiCfSI_m` model, especially changing SP from another register after existing rules mention CFA or popping SP itself; those return an error and the table entry is skipped.

On success, `SubmitStackFrame` sets the final SP rule from CFA, fills callee-saved register defaults for several tracked registers, and calls `ML_(addDiCfSI)(di, avma, len, &state->cfi)`.

## Dependencies

The file depends on core Valgrind basics, libc helpers, assertions, options, and debug-info storage declarations. It uses `VG_(message)`, `VG_(printf)`, `VG_(memset)`, `VG_(bzero_inline)`, `VG_(newXA)`, and assertion macros. It integrates with `priv_storage.h` for `DebugInfo`, `DiCfSI_m`, `CfiExpr`, CFI rule constants, `ML_(CfiExpr_CfiReg)`, `ML_(addDiCfSI)`, and `ML_(ppDiCfSI)`.

The parser is tightly tied to ARM EHABI compact-model encodings and Valgrind's ARM register model (`Creg_ARM_R13`, `R12`, `R15`, `R14`, `R7`). It does not parse other architectures and is excluded unless `VGA_arm` is defined.

## Integration Points

`readelf.c` calls `ML_(read_exidx)` for ARM32 when `.ARM.exidx` is present, text bounds are known, and no CFI records have already been acquired from DWARF. The call passes live mapped addresses for `.exidx` and `.extab`, so this file consumes runtime memory rather than a `DiImage` file view.

The output is indistinguishable from normal CFI to later unwinding code because it is stored through `ML_(addDiCfSI)`. If tracing is enabled, the module prints decoded CFI with `ML_(ppDiCfSI)` and reports aggregate attempted/successful EXIDX entries at higher verbosity.

## Risks

The main safety risk is that the entry point receives raw memory pointers to mapped sections. The module performs its own range checks inside the supplied `.exidx` and `.extab` spans, but it assumes the spans themselves are readable and accurate. Comments in `readelf.c` note that address-space-manager readability checks are still a FIXME.

The summariser intentionally gives up on valid ARM unwind patterns that the `DiCfSI_m` representation cannot express. This means the parser may be safe but incomplete; stack traces can degrade for functions using complex SP reassignment or SP pops.

PREL31 decoding and final-entry range inference are sensitive. If table entries are malformed or `text_last_svma` is wrong, the code may create one-byte fallback ranges or emit warnings about implausible sizes, but bad ranges can still reduce unwind quality.

The extraction layer supports only ARM-defined compact models. Generic handlers, unsupported personalities, buffer overflow, malformed extra-word counts, and reserved/refused opcodes are rejected. This avoids unsafe interpretation but can silently leave functions without unwind metadata apart from verbosity-controlled warnings.

## Test and Build Signals

This file only builds for ARM32 (`VGA_arm`). Build coverage should include compiler configurations where the file is excluded, because public declarations are otherwise provided by headers and callers are gated.

Runtime signals include warnings from `complain`, CFI tracing under `di->trace_cfi`, and the final verbose count of attempted versus successful EXIDX entries. Tests should cover inline compact entries, referenced `.extab` entries, `CANT_UNWIND`, personality 0/1/2 encodings, missing `.extab` with safe rejection, reserved/refused opcodes, VFP pop stack adjustment, register-pop recovery of LR/PC, and the fallback behavior for the final EXIDX entry.

A strong integration test is an ARM executable with `.ARM.exidx` but no DWARF CFI: after `readelf.c` invokes this module, stack unwinding should work through functions whose EHABI opcodes fit the supported summariser model.
