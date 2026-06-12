# Research: sources/valgrind/exp-bbv/bbv_main.c

## Purpose
This file implements the experimental BBV Valgrind tool, which generates SimPoint-style basic block vectors. It instruments client instructions, counts per-basic-block dynamic instruction executions by interval and thread, optionally writes a PC mapping file, and reports total instruction, `rep`, and `fldcw` counts.

## Important APIs/data structures
Global options include `--interval-size`, `--bb-out-file`, `--pc-out-file`, and `--instr-count-only`. `struct thread_info` stores per-thread dynamic interval count, total count, `rep` tracking, `fldcw` count, and the output file handle. `struct BB_info` stores the basic-block address key, instruction count, unique block number, per-thread counters, entry-point flag, and function name. `instr_info_table` is a Valgrind `OSet` keyed by basic-block address.

Core routines include `bbv_instrument()`, `per_instruction_BBV()`, `per_instruction_BBV_rep()`, `per_instruction_BBV_fldcw()`, `handle_overflow()`, `dumpPcFile()`, `allocate_new_thread()`, `bbv_thread_called()`, `bbv_process_cmd_line_option()`, and `bbv_fini()`.

## Control flow
`bbv_pre_clo_init()` registers tool metadata, basic tool callbacks, command-line option handling, and a start-client-code tracker. `bbv_post_clo_init()` expands the BB output filename and disables VEX guest chasing for closer basic-block behavior.

For each translated superblock, `bbv_instrument()` copies the IR preamble, finds or creates a `BB_info` for the first `IMark`, and inserts a dirty helper call before each original instruction mark. `get_inst_type()` classifies x86/amd64 `rep` string instructions and `fldcw` opcodes for special counting. Normal helpers increment a block's per-thread counter and instruction totals; `rep` helpers coalesce repeated string-instruction executions; `fldcw` helpers increment an additional hardware-validation counter. `handle_overflow()` emits a `T:<block>:<count>` interval vector and resets nonzero counters when the current thread exceeds the interval size. `bbv_fini()` optionally dumps the PC file and writes summary blocks to each thread's trace file.

## Dependencies
The implementation depends on Valgrind public tool headers for basics, tool interface callbacks, options, VKI constants, libc wrappers, assertions, allocation, machine function-entry conversion, debug info, and ordered sets. It also depends on VEX IR types and statement constructors available through Valgrind's tool build environment.

## Integration points
The file is built as the `exp-bbv` tool through `exp-bbv/Makefile.am`. It plugs into Valgrind through `VG_(basic_tool_funcs)`, `VG_(needs_command_line_options)`, `VG_(track_start_client_code)`, and `VG_DETERMINE_INTERFACE_VERSION`. Test assembly files under `exp-bbv/tests` validate interval counting, thread splitting, `rep` handling, `fldcw` detection, and filtered stderr summaries.

## Risks
`current_thread` is global and updated through the start-client-code tracker, so correctness depends on Valgrind invoking instrumentation helpers with the expected thread context. `get_inst_type()` manually decodes only a small x86/amd64 subset and can miss or misclassify prefix combinations. `BB_info` is keyed only by the first instruction address of a superblock while helper calls are inserted for each `IMark`, so translated-block structure and code unloading can affect mapping behavior. Counter arrays are reallocated for every known basic block when a higher thread id appears, which can be expensive in highly threaded clients.

## Test/build signals
Useful signals include generated `bb.out.%p` interval vectors, optional `pc.out.%p` mappings, and stderr summaries with total intervals, total instructions, total reps, unique reps, and total `fldcw` instructions. The dedicated exp-bbv tests compare these filtered summaries and postprocessed output against expected files.
