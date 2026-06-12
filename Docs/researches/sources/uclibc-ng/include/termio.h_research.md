# Research: sources/uclibc-ng/include/termio.h

## Purpose

`sources/uclibc-ng/include/termio.h` includes modern termios plus ioctl definitions for old termio users. In this subset it should be read as part of the legacy termio wrapper surface, not as an implementation file.

## Important APIs and Data Structures

This file is a forwarding or compatibility header with no local API beyond the included header it selects.

## Control Flow

The control flow is intentionally shallow: inclusion immediately delegates to another header or exposes constants without local branching. There is no runtime control flow in this file; its effect is through preprocessing and type/name visibility.

## Dependencies

Direct dependencies are: `#include <termios.h>`, `#include <sys/ioctl.h>`.

## Integration Points

It supports legacy terminal-control source while routing definitions through termios and ioctl headers.

## Risks

Termio/termios differences can matter for old code expecting exact `struct termio` definitions from bits headers.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<termio.h>` under the target uClibc-ng configuration.
