# Research: sources/llvm-project/openmp/runtime/test/ompt/loadtool/tool_available_search.c

## Purpose
This OMPT test checks OMPT library search order and fallback from missing or invalid tools to a valid tool. The source comments also state: clang-format off clang-format on clang-format off

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `omp.h`, `omp-tools.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `ompt_start_tool`, `ompt_event_thread_begin`, `omp_control_tool`, `omp_control_tool_start`, `ompt_start_tool_result_t`, `omp_version`, `ompt_thread_t`, `ompt_data_t`, `ompt_initialize`, `ompt_function_lookup_t`, `ompt_set_callback_t`, `ompt_set_callback`, `ompt_callback_thread_begin`, `ompt_callback_t`, `ompt_finalize`, `ompt_start_tool_result`.
- OpenMP directives used: `#pragma omp parallel num_threads(2)`, `#pragma omp master`.
- Local helpers, macros, or test entry points: `main`, `on_ompt_callback_thread_begin`, `ompt_initialize`, `ompt_finalize`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `main`, `on_ompt_callback_thread_begin`, `ompt_initialize`, `ompt_finalize`. The OpenMP regions/directives that drive the behavior are `#pragma omp parallel num_threads(2)`, `#pragma omp master`. Observable behavior is also part of the control flow: printed trace lines are matched by FileCheck patterns embedded in the source comments. For OMPT cases, runtime startup calls `ompt_start_tool`/`ompt_initialize`, registers callbacks, then the OpenMP workload causes callback output before finalization.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `omp.h`, `omp-tools.h`. Lit feature requirements: // REQUIRES: ompt. Expected-failure markings are declared in-source: // XFAIL: darwin. Important environment/configuration symbols referenced include `RUN`, `DTOOL`, `DSECOND_TOOL`, `DTHIRD_TOOL`, `DCODE`, `OMP_TOOL_LIBRARIES`, `OMP_TOOL_VERBOSE_INIT`, `DPARENTPATH`, `REQUIRES`, `XFAIL`, `OMPT`, `CHECK`, `START`, `LOGGING`, `TOOL`, `REGISTRATION`, `NEXT`, `OMP`, `PARENTPATH`, `SAME`, `END`, `NOT`, `DAG`, `CODE`.

## Integration Points
The file integrates with LLVM lit through 7 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It participates in OMPT tool loading tests through tool-library environment variables and shared-object build steps.

## Risks
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.

## Test/Build Signals
- RUN: // RUN: mkdir -p %t.tool_dir; // RUN: %clang %flags -shared -fPIC %s -o %t.tool_dir/first_tool.so; // RUN: %clang %flags -DTOOL -DSECOND_TOOL -shared -fPIC %s -o %t.tool_dir/second_tool.so; // RUN: %clang %flags -DTOOL -DTHIRD_TOOL -shared -fPIC %s -o %t.tool_dir/third_tool.so; // RUN: %libomp-compile -DCODE; // RUN: env OMP_TOOL_LIBRARIES=%t.tool_dir/non_existing_file.so:%t.tool_dir/first_tool.so:%t.tool_dir/second_tool.so:%t.tool_dir/third_tool.so \; // RUN: OMP_TOOL_VERBOSE_INIT=stdout %libomp-run | FileCheck %s -DPARENTPATH=%t.tool_dir
- REQUIRES: // REQUIRES: ompt
- XFAIL: // XFAIL: darwin
- FileCheck coverage: 31 check-related comment line(s), including `// CHECK: ----- START LOGGING OF TOOL REGISTRATION -----`.
