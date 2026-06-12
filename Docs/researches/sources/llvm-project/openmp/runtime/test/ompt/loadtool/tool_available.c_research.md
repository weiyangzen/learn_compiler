# Research: sources/llvm-project/openmp/runtime/test/ompt/loadtool/tool_available.c

## Purpose
This OMPT test checks OMPT tool discovery when a valid tool is linked, preloaded, or supplied in `OMP_TOOL_LIBRARIES`. The source comments also state: clang-format off The OpenMP standard defines 3 ways of providing ompt_start_tool: 1. "statically-linking the tool’s definition of ompt_start_tool into an OpenMP application"

## Important APIs/Data Structures
- Includes/declarations: `omp.h`, `stdio.h`, `omp-tools.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `ompt_start_tool`, `ompt_event_runtime_shutdown`, `ompt_initialize`, `ompt_function_lookup_t`, `ompt_data_t`, `ompt_finalize`, `ompt_start_tool_result_t`, `omp_version`, `ompt_start_tool_result`.
- OpenMP directives used: `#pragma omp parallel num_threads(2)`.
- Local helpers, macros, or test entry points: `main`, `ompt_initialize`, `ompt_finalize`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `main`, `ompt_initialize`, `ompt_finalize`. The OpenMP regions/directives that drive the behavior are `#pragma omp parallel num_threads(2)`. Observable behavior is also part of the control flow: printed trace lines are matched by FileCheck patterns embedded in the source comments. For OMPT cases, runtime startup calls `ompt_start_tool`/`ompt_initialize`, registers callbacks, then the OpenMP workload causes callback output before finalization.

## Dependencies
Header dependencies visible from the source are `omp.h`, `stdio.h`, `omp-tools.h`. Lit feature requirements: // REQUIRES: ompt. Important environment/configuration symbols referenced include `RUN`, `DCODE`, `DTOOL`, `OMP_TOOL_VERBOSE_INIT`, `CHECK`, `ADDRSPACE`, `AFTER`, `ICV`, `OMP_TOOL_LIBRARIES`, `DPARENTPATH`, `TOOLLIB`, `REQUIRES`, `OMPT`, `NOT`, `START`, `LOGGING`, `TOOL`, `REGISTRATION`, `NEXT`, `OMP`, `END`, `PARENTPATH`, `SAME`, `CODE`.

## Integration Points
The file integrates with LLVM lit through 29 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It participates in OMPT tool loading tests through tool-library environment variables and shared-object build steps.

## Risks
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.

## Test/Build Signals
- RUN: // RUN: mkdir -p %t.tool_dir; // RUN: %libomp-compile -DCODE -DTOOL && env OMP_TOOL_VERBOSE_INIT=stdout \; // RUN:    %libomp-run | FileCheck %s --check-prefixes CHECK,ADDRSPACE; // RUN: %clang %flags -DTOOL -shared -fPIC %s -o %t.tool_dir/tool.so; // RUN: %libomp-compile -DCODE %no-as-needed-flag %t.tool_dir/tool.so && \; // RUN:    env OMP_TOOL_VERBOSE_INIT=stdout %libomp-run | FileCheck %s \; // RUN:    --check-prefixes CHECK,ADDRSPACE; // RUN: %libomp-compile -DCODE -lomp %no-as-needed-flag %t.tool_dir/tool.so && \; ... plus 21 more
- REQUIRES: // REQUIRES: ompt
- FileCheck coverage: 5 check-related comment line(s), including `// CHECK-NOT: {{^}}0: Could not register callback`.
