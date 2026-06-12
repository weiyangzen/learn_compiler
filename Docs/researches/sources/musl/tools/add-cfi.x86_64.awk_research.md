# Research: sources/musl/tools/add-cfi.x86_64.awk

## Purpose
This file post-processes assembly to add or share call-frame-information directives used by musl builds.

## Important APIs/data structures
AWK/sed patterns or blocks: `BEGIN`, `^\.(section|data|text)`, `^\.type [a-zA-Z0-9_]+,@function`, `^\.`, `^[a-zA-Z0-9_]+:`, `^$`, `pushl?`, `popl?`, `addl? \$-?(0x[0-9a-fA-F]+|[0-9]+),%rsp`, `subl? \$-?(0x[0-9a-fA-F]+|[0-9]+),%rsp`, `call`, `pushl? %r(ax|bx|cx|dx|si|di|bp|8|9|10|11|12|13|14|15)`, `movl? %r(ax|bx|cx|dx|si|di|bp|8|9|10|11|12|13|14|15),-?(0x[0-9a-fA-F]+|[0-9]+)?\(%rsp\)`, `mov.*,%[er]?([abcd][xlh]|si|di|bp|8|9|10|11|12|13|14|15)$`; external commands referenced: `printf`.

## Control flow
input assembly is scanned record by record, matched patterns update CFI state, and transformed assembly lines are printed with architecture-specific annotations.

## Dependencies
tools/commands: `printf`; text stream format expected by musl build scripts.

## Integration points
invoked from musl configure/build/install flows rather than libc runtime.

## Risks
small text-processing changes can silently affect many generated build artifacts.

## Test/build signals
build signal: the owning musl or NASM build should complete the step that consumes this file; script signal: representative input streams or install destinations produce expected output without shell/awk/sed errors.
