# Research: sources/uclibc-ng/libpthread/nptl/pthread_attr_setstack.c

## Purpose
Sets both user stack base and size in pthread attributes.

## Important APIs/Data Structures
`__pthread_attr_setstack`; updates `stackaddr`, `stacksize`, and `ATTR_FLAG_STACKADDR`.

## Control Flow
Validates minimum stack size, stores the top address as `stackaddr + stacksize`, stores size, marks stack-address presence, and returns `EINVAL` for too-small stacks.

## Dependencies
Depends on `pthreadP.h`, internal `struct pthread_attr` layout, POSIX constants, and standard helpers such as `assert`, `errno`, `string`, or page-size APIs where used.

## Integration Points
Used by `pthread_create` and `pthread_getattr_np` to translate public `pthread_attr_t` state into thread descriptor setup and back again.

## Risks
The opaque public attr object is cast directly to the private layout, so size/layout compatibility is critical. Enum validation and stack-size/address conventions must match POSIX and the stack allocator.

## Test/Build Signals
Tests should initialize attributes, apply this getter/setter or destroy operation, verify round trips and expected errno values, and create threads using the resulting attributes where applicable.
