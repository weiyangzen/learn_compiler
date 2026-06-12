# Research: sources/nasm/travis/test/avx.asm

## Purpose
This is a direct NASM AVX smoke fixture. Unlike the APX macro fixtures, it lists raw assembly instructions and relies on the test harness to compare optimized and unoptimized binary output for stable encodings.

## Important APIs/Data Structures
There are no local macros or data structures. The file begins with `bits 64` and then emits a sequence of AVX and related SSE extraction/conversion instructions: `blendvpd`, `vblendvpd`, `vcvtsi2sd`, `vpextrb`, `vpextrw`, `vpextrd`, `vpextrq`, legacy `pextrw`, `vcvtpd2ps`, `vcvtpd2dq`, and `vcvttpd2dq`. Commented-out lines document invalid or intentionally excluded ambiguous forms such as unsized memory operands for some conversions.

## Control Flow
Assembly is linear. The file exercises two-, three-, and four-operand AVX syntax, XMM/YMM width choices, register and memory destinations, immediate extraction indexes, and explicit memory-size keywords such as `oword` and `yword`.

## Dependencies
The fixture depends on NASM AVX parser and encoder support, 64-bit mode, VEX prefix generation, register width validation, and memory operand-size inference where the source is explicit. It has no includes.

## Integration Points
`avx.json` registers this source as the `avx` binary test. It provides a compact integration check for general AVX syntax and encoding behavior separate from the newer AVX-NE-CONVERT fixture.

## Risks
The risk is mostly around ambiguous operand forms and width validation. The commented lines show cases that should remain excluded unless NASM's rules change intentionally. `vpextrq eax,...` is commented because qword extraction to a 32-bit register is not a valid encoded form.

## Test/Build Signals
The descriptor assembles this source at `-Ox` and compares it with a `-O0` reference pass. Passing indicates stable AVX encoding across optimization levels. Failures point to AVX parser, operand validation, or optimization-sensitive encoding changes.
