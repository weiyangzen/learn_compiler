# Research: sources/llvm-project/openmp/tools/archer/ompt-tsan.cpp

## Purpose

implement Archer, an OMPT tool that maps OpenMP runtime events to ThreadSanitizer annotations.

## Important APIs and Data Structures

`ArcherFlags`, `TsanFlags`, data pools for dependency/parallel/taskgroup/task state, `TaskData`, `TaskDependency`, OMPT callback functions, weak TSan annotation symbols, `ompt_tsan_initialize()`, `ompt_tsan_finalize()`, and `ompt_start_tool()`. Declared functions/classes/tests include `ArcherFlags`, `TsanFlags`, `__attribute__`, `__attribute__`, `getRemote`, `getLocal`, `getTotal`, `getMissing`, `newDatas`, `returnOwnData`, `returnData`, `Delete`, `DependencyData`, `DependencyData`, `Reset`, `TaskDependency`.

## Control Flow

Initialization resolves TSan functions with `dlsym`, reads Archer/TSan options, registers OMPT callbacks, and returns tool metadata. During execution, callbacks create task/parallel/dependency state and issue TSan happens-before/after, mutex, ignore-write, and memory lifecycle annotations. Finalization unregisters/flushes state.

## Dependencies

Includes: `<algorithm>`, `<atomic>`, `<cassert>`, `<cstdlib>`, `<cstring>`, `<dlfcn.h>`, `<inttypes.h>`, `<iostream>`, `<list>`, `<mutex>`, `<sstream>`, `<string>`. Defines/macros: `__STDC_FORMAT_MACROS`, `KMP_FALLTHROUGH`, `KMP_FALLTHROUGH`, `KMP_FALLTHROUGH`, `KMP_FALLTHROUGH`, `KMP_FALLTHROUGH`, `DECLARE_TSAN_FUNCTION`, `TsanHappensBefore`, `TsanHappensAfter`, `TsanIgnoreWritesBegin`, `TsanIgnoreWritesEnd`, `TsanDeleteClock`.

## Integration Points

Built by `tools/archer/CMakeLists.txt`, loaded by the OpenMP runtime as an OMPT tool, and validated by the Archer lit tests in this group.

## Risks

The tool must match OMPT callback semantics and TSan annotation contracts exactly. Missing callbacks can cause false negatives; over-annotation can hide real races; lifetime mistakes in pooled task/dependency data can produce stale synchronization edges.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context.
