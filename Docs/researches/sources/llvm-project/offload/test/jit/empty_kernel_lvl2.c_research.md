# Research: sources/llvm-project/offload/test/jit/empty_kernel_lvl2.c

## Purpose
Runs the empty-kernel JIT test body at another optimization/configuration level.

## Important APIs/Data Structures
- Included headers/inputs: `"empty_kernel.inc"`.

## Control Flow
lit compiles and/or runs the file using its `RUN:` directives, then FileCheck or exit status validates behavior.

## Dependencies
- Direct source dependencies are the included headers or input files listed above.
- Depends on lit substitutions from the offload test configuration.
- Feature requirements, exclusions, or expected failures in comments determine where it runs.

## Integration Points
- Part of JIT/offload image-loading coverage.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Feature requirements can skip coverage on systems without the advertised capability.

## Test/Build Signals
- // RUN: %libomptarget-compileopt-generic -fopenmp-target-jit \
- // RUN:     -DTGT1_DIRECTIVE="target"                          \
- // RUN:     -DLOOP_DIRECTIVE="for"
- // RUN: env LIBOMPTARGET_JIT_PRE_OPT_IR_MODULE=%t.pre.ll     \
- // RUN:     LIBOMPTARGET_JIT_SKIP_OPT=true                   \
- // RUN:     %libomptarget-run-generic
- // RUN: %fcheck-plain-generic --input-file %t.pre.ll %S/empty_kernel.inc --check-prefix=FIRST
- // RUN: %libomptarget-compileopt-generic -fopenmp-target-jit \
