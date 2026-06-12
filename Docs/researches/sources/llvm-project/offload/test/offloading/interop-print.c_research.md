# Research: sources/llvm-project/offload/test/offloading/interop-print.c

## Purpose
This file is a lit regression test for platform-specific printing of OpenMP interop object properties for AMDGPU and CUDA plugins.

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`
- OpenMP/OMPT runtime symbols: `omp_get_interop_int`, `omp_get_interop_str`, `omp_get_num_devices`, `omp_interop_none`, `omp_interop_t`, `omp_ipr_fr_id`, `omp_ipr_fr_name`, `omp_ipr_vendor_name`
- Key directives: `interop init(target : iobj) device(id)`; `interop destroy(iobj)`
- Local functions: `int main(int argc, char **argv) {`

## Control Flow
The program obtains a target device, initializes an OpenMP interop object, exercises use and destroy operations with dependency clauses where present, then checks either printed backend properties or successful completion.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-and-run-amdgcn-amd-amdhsa`, `%fcheck-amdgcn-amd-amdhsa`, `%libomptarget-compile-and-run-nvptx64-nvidia-cuda`, `%fcheck-nvptx64-nvidia-cuda`, `%libomptarget-compile-and-run-spirv64-intel`, `%fcheck-spirv64-intel`.
- Header dependencies come from `#include <omp.h>`, `#include <stdio.h>`.
- The test is gated to GPU-capable configurations.

## Integration Points
Integrates OpenMP interop directives with backend plugin handles and task dependency management.

## Risks
- The main risk is a regression in lowering, mapping, or runtime synchronization that still compiles but changes the expected FileCheck output or final scalar values.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-and-run-amdgcn-amd-amdhsa 2>&1 | \` | `%fcheck-amdgcn-amd-amdhsa -check-prefixes=AMD` | `%libomptarget-compile-and-run-nvptx64-nvidia-cuda 2>&1 | \` | `%fcheck-nvptx64-nvidia-cuda -check-prefixes=NVIDIA` | `%libomptarget-compile-and-run-spirv64-intel 2>&1 | \` | `%fcheck-spirv64-intel -check-prefixes=INTEL`.
- Required features: `gpu`.
- Pass/fail is primarily the process exit status and any lit-level command failure.
