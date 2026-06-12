# Research: sources/llvm-project/mlir/unittests/Debug/ExecutionContextTest.cpp

## Purpose
This file tests MLIR tracing `ExecutionContext`, including action stack tracking, breakpoint matching, and debugger controls. It validates `Apply`, `Skip`, `Step`, `Next`, and `Finish` behavior across nested actions and breakpoint changes during callbacks.

## Important APIs/Data Structures
The tests define `DebuggerAction`, `OtherAction`, and `ThirdAction` as `ActionImpl` types with distinct tags. They use `ExecutionContext`, `ExecutionContext::Control`, `ActionActiveStack`, `TagBreakpointManager`, `Breakpoint`, and callback lambdas that inspect action tags, stack depth, and execution counters.

## Control Flow
Tests create an `ExecutionContext` with an `onBreakpoint` callback returning a scripted sequence of controls. They add tag breakpoints, execute nested lambdas through the context, and assert which callbacks run, which breakpoints trigger, and which stack frames are visible. The final test disables and adds breakpoints while an action is executing to verify dynamic breakpoint updates.

## Dependencies
The file depends on `mlir/Debug/ExecutionContext.h`, `mlir/Debug/BreakpointManagers/TagBreakpointManager.h`, LLVM `MapVector`, and gmock. It uses MLIR tracing action and breakpoint abstractions.

## Integration Points
`ExecutionContext` is the runtime coordinator for MLIR debug/tracing actions. These tests integrate action dispatch, active-stack introspection, tag-based breakpoint management, and debugger control decisions.

## Risks
The scripted control sequences are order-sensitive and can fail if stepping semantics change. Nested action behavior is subtle: `Step`, `Next`, and `Finish` differ by stack depth and callback return point. Dynamic breakpoint mutation during callbacks is another high-risk behavior covered by this file.

## Test/Build Signals
Passing `ExecutionContext.*` confirms debugger controls and action-stack bookkeeping remain correct. Important signals include `ActionActiveStackTest`, `DebuggerTest`, `SkipTest`, `StepApplyTest`, `NextTest`, `FinishTest`, `FinishBreakpointInNestedTest`, `FinishNothingBackTest`, and `EnableDisableBreakpointOnCallback`.
