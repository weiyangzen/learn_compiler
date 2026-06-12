# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/xtensa/libc-dl-tlsdesc.S

## Purpose

`libc-dl-tlsdesc.S` brings the Xtensa dynamic-loader TLS descriptor assembly implementation into the libc architecture object set.

## Important APIs/Data Structures

The only source-level API is the include of `<ldso/ldso/xtensa/dl-tlsdesc.S>`, which is expected to define resolver entry points such as the `_dl_tlsdesc_*` symbols declared in `dl-tls.h`.

## Control Flow

Assembly control flow is delegated entirely to the included loader file. This wrapper exists so the same Xtensa TLS descriptor code is compiled in the libc sysdeps context with the flags assigned by `Makefile.arch`.

## Dependencies

It depends on the ldso Xtensa TLS descriptor source and on the generated TLS descriptor constants prepared by the Xtensa architecture makefile.

## Integration Points

The file integrates ldso TLS descriptor logic into libc's architecture archive so libc can satisfy TLS descriptor references for Xtensa configurations.

## Risks

Because this file is a thin include wrapper, include-path or preprocessor flag mistakes surface as missing symbols or assembly built for the wrong component. Review must consider the included assembly even though this source is short.

## Test/Build Signals

Build signals are assembly success for `libc-dl-tlsdesc.S`, resolved `_dl_tlsdesc_*` symbols, and passing Xtensa TLS dynamic relocation tests.
