# Research: sources/pkgconf/libpkgconf/bytecode.c

## Purpose
`bytecode.c` compiles and evaluates pkgconf variable expansion bytecode. It replaces textual `${var}` expansion with a compact instruction stream that can be evaluated with recursion checks, sysroot handling, and output limits.

## Important APIs and Data Structures
The module uses `pkgconf_bytecode_t`, `pkgconf_bytecode_op_t`, `pkgconf_bytecode_eval_ctx_t`, `pkgconf_variable_t`, and `pkgconf_buffer_t`. Public APIs include lookup and evaluation helpers, bytecode emitters, compilation from strings, string-to-buffer/string evaluation, variable-reference detection, and self-reference rewriting.

Limits are `PKGCONF_EVAL_MAX_OUTPUT` and `PKGCONF_EVAL_MAX_ITERATIONS`. Lookup order is global override variables, local variables, then non-override globals.

## Control Flow
`pkgconf_bytecode_compile()` scans an input string, emits text ops, treats `$$` as a literal dollar, emits variable ops for valid `${name}` patterns, and special-cases `${pc_sysrootdir}` as a sysroot op. Evaluation initializes a context with normalized sysroot, walks each op, appends text, recursively evaluates variables while marking `v->expanding`, appends sysroot text, and stops on malformed bytecode, recursion, iteration-limit, or output-limit failures.

Self-reference rewriting scans an RHS bytecode stream and substitutes matching variable ops with a previous bytecode stream. Reference detection scans bytecode for a variable op matching the requested key.

## Dependencies
The file depends on libpkgconf buffers, variables, tuple/global variable lists, warning/error pathways, string helpers, and client sysroot accessors.

## Integration Points
Variable evaluation in CLI `--variable`, SPDX tuple lookup, package parsing, and tuple expansion depends on this module. Sysroot-aware behavior feeds path relocation and variable output semantics.

## Risks
Evaluation truncates very long output and returns false, but `pkgconf_bytecode_eval_str()` may still return partial output if the buffer has data. The expansion counter is shared in the context and limits total nested operations to 512. Malformed bytecode returns false without detailed diagnostics. Emit functions do not report allocation failures from buffer appends.

## Test and Build Signals
Tests should cover literal text, `${var}`, unknown variables, `$$`, unterminated variables, invalid/empty variable names, nested variables, recursive variables, sysroot insertion and normalization, output truncation, self-reference rewriting, and global override precedence.
