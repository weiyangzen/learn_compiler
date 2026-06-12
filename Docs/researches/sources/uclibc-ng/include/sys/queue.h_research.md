# Research: sources/uclibc-ng/include/sys/queue.h

## Purpose

`sources/uclibc-ng/include/sys/queue.h` provides macro-only implementations of singly-linked lists, simple queues, tail queues, lists, and circular queues for C code that embeds link fields inside user structures. In this subset it should be read as part of the BSD intrusive container macros surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_QUEUE_H_`
- `#define LIST_HEAD(name, type) \`
- `#define LIST_HEAD_INITIALIZER(head) \`
- `#define LIST_ENTRY(type) \`
- `#define LIST_INIT(head) do { \`
- `#define LIST_INSERT_AFTER(listelm, elm, field) do { \`
- `#define LIST_INSERT_BEFORE(listelm, elm, field) do { \`
- `#define LIST_INSERT_HEAD(head, elm, field) do { \`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_QUEUE_H_`, `_TAILQ_HEAD`, `_TAILQ_ENTRY`), preventing duplicate declarations in large include graphs. Most behavior is compile-time macro expansion, so caller code receives constants, type-generic dispatch, or pointer manipulation rather than callable functions.

## Dependencies

The header has no direct `#include` directives; it is macro/constant-only or relies on the including context for prerequisite names.

## Integration Points

Consumers include it directly when they need BSD queue primitives without a runtime library. The integration contract is purely macro expansion: callers provide element types, head declarations, entry fields, and mutation sites.

## Risks

The macros evaluate user expressions and manipulate embedded pointers directly, so misuse can corrupt caller-owned structures at compile time with little type checking. Portability risk comes from debug visibility and divergence from BSD queue semantics.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/queue.h>` under the target uClibc-ng configuration; use macro expansion tests because this header's behavior is primarily compile-time.
