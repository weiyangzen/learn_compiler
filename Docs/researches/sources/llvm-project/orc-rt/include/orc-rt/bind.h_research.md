# Research: sources/llvm-project/orc-rt/include/orc-rt/bind.h

## Purpose
Implements a tiny ORC-RT-local `bind_front` utility for partially applying leading arguments without depending on newer standard-library facilities.

## Important APIs and Data Structures
Key APIs are `detail::BoundFn<Fn, BoundArgTs...>` and `bind_front(Fn&&, BoundArgTs&&...)`. The bound callable stores a decayed function and a tuple of bound arguments.

## Control Flow
Construction captures the function and bound arguments. Invocation uses `std::apply` to call the stored function with bound arguments followed by newly supplied arguments, preserving forwarding for the call-time arguments.

## Dependencies
Depends only on `<tuple>` and `<type_traits>`. It is header-only and intentionally minimal.

## Integration Points
`WrapperFunction::handle` uses `bind_front` to attach a structured yield callback ahead of deserialized handler arguments. It is also directly unit-tested by ORC-RT bind tests outside this work item.

## Risks
Risks include subtle value-category behavior for stored bound arguments, inability to model every `std::bind_front` corner case, and compile errors for move-only or overloaded callables that do not match the simple implementation assumptions.

## Test and Build Signals
Build signals are successful compilation of wrapper-function templates and bind unit tests. Runtime signals are wrapper handlers receiving the yield callback and arguments in the expected order.
