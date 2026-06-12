# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/stat.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/stat.h` defines stat/stat64 layout, file-type bits, and timestamp member mapping for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Defines macros/constants such as `_STAT_VER_KERNEL`, `_STAT_VER_GLIBC2`, `_STAT_VER_GLIBC2_1`, `_STAT_VER_KERNEL64`, `_STAT_VER_GLIBC2_3_4`, `_STAT_VER`, `_MKNOD_VER_LINUX`, `__ST_TIME`, `st_atime`, `st_mtime`, `st_ctime`, `_STATBUF_ST_BLKSIZE`, `_STATBUF_ST_RDEV`, `_STATBUF_ST_NSEC`, `__S_IFMT`, `__S_IFDIR`.
- Declares data records including `timespec`, `stat`, `stat64`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _SYS_STAT_H`, `#if defined(__USE_MISC) || defined(__USE_XOPEN2K8)`, `# if __GNUC_PREREQ(3,3)`, `#ifdef __USE_FILE_OFFSET64`, `#ifdef __USE_FILE_OFFSET64`, `#ifdef __USE_LARGEFILE64`, `#ifdef __USE_ATFILE`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.
- `stat`/`stat64` layouts are especially sensitive to large-file, timestamp, and padding choices.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
- ABI checks should compare structure sizes, alignments, field offsets, and constant values against kernel headers or known target baselines.
