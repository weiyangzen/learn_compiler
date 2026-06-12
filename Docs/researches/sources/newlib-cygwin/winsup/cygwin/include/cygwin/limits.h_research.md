# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/limits.h

## Purpose
Supplies Cygwin's internal POSIX limit constants, including process, path, mq, pthread, signal, timer, filesystem, and extended-attribute bounds.

## Important APIs/Data Structures
Important declarations include functions none declared; structs none declared; typedefs none declared; and macros/constants `__AIO_LISTIO_MAX`, `__AIO_MAX`, `__AIO_PRIO_DELTA_MAX`, `__ARG_MAX`, `__ATEXIT_MAX`, `__CHILD_MAX`, `__DELAYTIMER_MAX`, `__HOST_NAME_MAX`, `__IOV_MAX`, `__LOGIN_NAME_MAX`, `__MQ_OPEN_MAX`, `__MQ_PRIO_MAX`, `__OPEN_MAX`, `__PAGESIZE`, `__PTHREAD_DESTRUCTOR_ITERATIONS`, `__PTHREAD_KEYS_MAX`, `__PTHREAD_STACK_MIN`, `__RTSIG_MAX`, and 16 more. The header role is Cygwin-private public ABI include, large macro constant namespace.

## Control Flow
At compile time, the include path enters through the `_CYGWIN_LIMITS_H__` guard; conditional blocks gate declarations on `_CYGWIN_LIMITS_H__`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
Cygwin runtime headers and Newlib type definitions.

## Integration Points
Integrates at compile time by supplying constants, typedefs, and layout definitions consumed by adjacent public headers and application source.

## Risks
macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; preprocessor tests should confirm important constants remain available with expected values.
