# Research: sources/llvm-project/polly/lib/External/isl/imath/examples/imcalc.c

## Purpose
`imcalc.c` is a simple reverse-Polish notation calculator that exercises many imath integer operations, stack manipulation, formatted output, and named memory slots.

## Important APIs/data structures
The main state is `cstate_t`, containing an operand stack, named memory arrays, input file pointer, and token buffer. `calcop_t` maps command names to required stack depth, handler functions, and descriptions. It uses many imath APIs for arithmetic, modular arithmetic, roots, comparisons, conversions, binary output, and allocation.

## Control flow
`main` parses output options, initializes calculator state, and runs each input file or stdin. `run_file` tokenizes input into numbers or symbols. Numbers are parsed with optional radix prefixes and pushed; symbols are resolved through `g_ops` or named-memory lookup, checked for stack depth, and dispatched to handlers. Handlers mutate the top stack values, push/pop as needed, store/recall variables, change output radix, print stack/memory, or show help. Cleanup frees stack values, memory slots, buffers, and files.

## Dependencies
It depends on standard C, POSIX `getopt`/`unistd`, case-insensitive string comparison, and imath integer/rational/prime headers.

## Integration points
This is built as an imath example and serves as broad manual coverage for the imath API surface embedded under Polly's external isl copy.

## Risks
The program is example-quality: command parsing is simple, file ownership is embedded in state cleanup, output is global, and some operations destructively modify operands before all error paths are known. Large inputs can grow memory usage substantially.

## Test/build signals
Useful tests feed scripts that cover arithmetic, modular exponentiation, gcd/xgcd, stack operations, variables, radix changes, binary output, invalid tokens, and insufficient operands. Successful example build exercises many imath symbols.
