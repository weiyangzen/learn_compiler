# Research: sources/rust/compiler/rustc_codegen_cranelift/src/pretty_clif.rs

## Purpose
This file writes Cranelift IR with rustc-aware comments for debugging and `--emit` output.

## Important APIs/Data Structures
`CommentWriter` stores enablement, global comments, entity comments, and post-instruction comments. It implements Cranelift's `FuncWriter`. Helper functions include `should_write_ir`, `write_ir_file`, and `write_clif_file`. `FunctionCx` gets convenience methods for adding comments.

## Control Flow
When CLIF output is enabled, `CommentWriter::new` records symbol, instance, and ABI comments. The writer decorates preambles, entity definitions, and instructions with comments. `write_clif_file` creates a `.clif` output directory, writes target flags, then writes decorated function IR.

## Dependencies
It depends on Cranelift writer APIs, rustc session output configuration, rustc type printing, and local `FunctionCx` state.

## Integration Points
Codegen modules attach comments while lowering MIR. Debug formatting for `FunctionCx` uses this writer to dump current CLIF on panic or diagnostics.

## Risks
Output file names still have a FIXME for length. Comment maps must only be mutated when enabled, enforced by debug assertions. File write errors only produce early warnings because no full session is available.

## Test/Build Signals
`--emit=llvm-ir`-style CLIF output should produce `.clif` files containing target settings and annotated functions. Debug tests can inspect comments for ABI, locals, and write operations.
