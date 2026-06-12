# Research: sources/uclibc-ng/include/sys/reboot.h

## Purpose

`sources/uclibc-ng/include/sys/reboot.h` defines reboot command constants and declares `reboot`. In this subset it should be read as part of the reboot syscall API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_REBOOT_H 1`
- `#define RB_AUTOBOOT 0x01234567`
- `#define RB_HALT_SYSTEM 0xcdef0123`
- `#define RB_ENABLE_CAD 0x89abcdef`
- `#define RB_DISABLE_CAD 0`
- `#define RB_POWER_OFF 0x4321fedc`
- `#define RB_SW_SUSPEND 0xd000fce2`
- `#define RB_KEXEC 0x45584543`

Exported or inline callable declarations include:
- `extern int reboot (int __howto) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_REBOOT_H`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`.

## Integration Points

Shutdown tools include it to invoke kernel reboot, halt, poweroff, or CAD controls.

## Risks

Constants are magic ABI values; misuse is destructive and usually privilege-gated.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/reboot.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; keep runtime tests isolated because behavior may be privileged or kernel-specific.
