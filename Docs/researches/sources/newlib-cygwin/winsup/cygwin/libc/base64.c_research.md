# Research: sources/newlib-cygwin/winsup/cygwin/libc/base64.c

## Purpose

`sources/newlib-cygwin/winsup/cygwin/libc/base64.c` implements ISC/FreeBSD base64 text encoding and decoding helpers used by resolver/network code.

## Important APIs/Data Structures

`b64_ntop`, `b64_pton`, static `Base64` alphabet, `Pad64`, and capacity/error handling that returns encoded/decoded lengths or `-1`.

## Control Flow

`b64_ntop` processes input in 3-byte quanta, maps 6-bit groups through the static alphabet, pads the final 1- or 2-byte tail, and NUL-terminates if capacity permits. `b64_pton` skips whitespace, decodes four-character groups through the alphabet, handles padding state carefully, and rejects malformed or overflowing input with `-1`.

## Dependencies

Direct include dependencies are `winsup.h`, `sys/cdefs.h`, `sys/types.h`, `sys/param.h`, `sys/socket.h`, `netinet/in.h`, `arpa/inet.h`, `arpa/nameser.h`, `ctype.h`, `resolv.h`, and 3 more. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

This file is linked into the Cygwin runtime/libc support layer and is reached by applications through the public function names it implements.

## Risks

The main risks are off-by-one capacity checks, accepting malformed padding, signed-character handling in `isspace`, and returning lengths that disagree with resolver callers. The code is security-adjacent because it parses external text encodings.

## Test/Build Signals

Build signals are successful libc compilation with resolver headers. Runtime signals include RFC4648/RFC1521 vectors, empty input, 1- and 2-byte tails, embedded whitespace in decode input, malformed padding rejection, null target sizing behavior, and destination overflow checks.
