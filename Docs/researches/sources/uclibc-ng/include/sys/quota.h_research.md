# Research: sources/uclibc-ng/include/sys/quota.h

## Purpose

`sources/uclibc-ng/include/sys/quota.h` declares legacy disk quota block conversions, quota structures, command encodings, and quota format constants. In this subset it should be read as part of the filesystem quota ioctl ABI surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_QUOTA_H 1`
- `#define dbtob(num) ((num) << 10)`
- `#define btodb(num) ((num) >> 10)`
- `#define fs_to_dq_blocks(num, blksize) (((num) * (blksize)) / BLOCK_SIZE)`
- `#define MAX_IQ_TIME 604800 /* (7*24*60*60) 1 week */`
- `#define MAX_DQ_TIME 604800 /* (7*24*60*60) 1 week */`
- `#define MAXQUOTAS 2`
- `#define USRQUOTA 0 /* element used for user quotas */`

Important type declarations include:
- `struct dqblk`
- `struct dqblk`
- `struct dqstats`
- `struct dqinfo`

Exported or inline callable declarations include:
- `extern int quotactl (int __cmd, const char *__special, int __id, caddr_t __addr) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_QUOTA_H`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <sys/types.h>`.

## Integration Points

Quota management tools use it to construct `quotactl command values and interpret quota records. It sits between user code`, `sys/types.h`, and Linux quota syscalls/ioctls.

## Risks

Quota formats have legacy variants, so structure layout and macro command composition are brittle. 32-bit block counters, time limits, and kernel-version drift are the main hazards.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/quota.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
