# Research: sources/llvm-project/polly/ci/polly-x86_64-linux-noassert.py

## Purpose
Defines a Linux x86_64 CI worker recipe for building Polly in Release mode with assertions disabled and Polly statically linked into LLVM tools.

## Important APIs/data structures
Uses `.ci/buildbot/worker.py` via `worker.run`, worker steps, `w.run_command`, `w.run_ninja`, `w.in_llvmsrc`, `w.jobs`, and `clobberpaths`.

## Control flow
The script computes `llvmsrcroot`, imports the shared worker helper, sets `llvmbuilddir`, then runs configure, build, and `check-polly` steps. Configure uses CMake/Ninja with ccache, X86 target, LLD, `LLVM_ENABLE_PROJECTS=polly`, `LLVM_ENABLE_ASSERTIONS=OFF`, static libraries, and `LLVM_POLLY_LINK_INTO_TOOLS=ON`.

## Dependencies
Depends on Python 3, CMake, Ninja, ccache, LLD, LLVM source layout, and the buildbot worker helper.

## Integration points
Part of Polly CI coverage matrix, specifically the no-assert static-link configuration.

## Risks
Assertions-off builds can hide debug-only checks. The script assumes the shared worker helper and source tree relative paths are available.

## Test/build signals
Primary signal is successful `configure-llvm`, `build-llvm`, and `ninja check-polly`.
