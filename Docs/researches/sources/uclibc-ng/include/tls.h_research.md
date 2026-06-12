# Research: sources/uclibc-ng/include/tls.h

## Purpose

`sources/uclibc-ng/include/tls.h` uses `include_next` to reach the next `tls.h` while protecting against recursive inclusion. In this subset it should be read as part of the thread-local storage wrapper surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _include_tls_h 1`

## Control Flow

The first control stage is the include guard or local guard macro (`_include_tls_h`), preventing duplicate declarations in large include graphs. `#include_next` makes header-search order part of the flow, forwarding to the next matching header after setting the local guard. There is no runtime control flow in this file; its effect is through preprocessing and type/name visibility.

## Dependencies

Direct dependencies are: `#include_next <tls.h>`.

## Integration Points

It participates in uClibc-ng's internal/header-search layering for TLS support.

## Risks

`include_next` is compiler-search-path sensitive; wrong include ordering can select the wrong TLS header.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<tls.h>` under the target uClibc-ng configuration.
