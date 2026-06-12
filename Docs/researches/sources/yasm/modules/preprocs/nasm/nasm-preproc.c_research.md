# Research: sources/yasm/modules/preprocs/nasm/nasm-preproc.c

## Purpose
Adapts the imported NASM preprocessor engine to Yasm's `yasm_preproc_module` interface and also registers the TASM-compatible preprocessor variant.

## Important APIs/Data Structures
`yasm_preproc_nasm` stores the base module pointer, input `FILE`, pending emitted line, current file name, prior line number, and line increment. `preproc_dep` is an `STAILQ` node used to collect include dependencies. Exported module tables are `yasm_nasm_LTX_preproc` and `yasm_tasm_LTX_preproc`.

## Control Flow
`nasm_preproc_create` opens input, initializes global NASM/Yasm bridge state, resets `nasmpp`, and adds version macros. `nasm_preproc_get_line` pulls from `nasmpp.getline`, inserts `%line` directives when `nasm_src_get` reports source movement, and cleans up at EOF. Dependency discovery drains queued include names or continues preprocessing until EOF. TASM creation sets `tasm_compatible_mode` before delegating to the NASM creator.

## Dependencies
The file depends on Yasm core APIs for allocation, errors, warnings, linemaps, and preprocessor modules; NASM bridge APIs from `nasm.h`, `nasmlib.h`, `nasm-pp.h`, and `nasm-eval.h`; and generated `nasm-version.c` macros.

## Integration Points
The Yasm driver invokes the registered module callbacks for `-p nasm` and `-p tasm`. Error propagation maps NASM severities to Yasm diagnostics and uses `nasm_src_get_fname`/`nasm_src_get_linnum` for accurate locations. Include dependency reporting is exposed through the module's `get_included_file` callback.

## Risks
Global bridge state (`cur_lm`, `cur_errwarns`, `nasm_symtab`, and TASM flags) limits reentrancy. `nasm_preproc_destroy` closes `stdin` if `in` is set, matching existing behavior but risky in embedded use. Line directive insertion relies on subtle `lineinc` and `prior_linnum` bookkeeping.

## Test/Build Signals
The NASM and TASM shell tests exercise module registration through `-p nasm`/default NASM and `-p tasm`. Include-error tests and dependency paths validate include handling, while diagnostics tests validate error propagation.
