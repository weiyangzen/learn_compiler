# Research: sources/uclibc-ng/libm/powerpc/e500/README.txt

## Purpose
This note documents the `PowerPC e500 SPE` libm/e500 layout and explains how the e500-specific math support is organized. It is a source-adjacent design note rather than compiled code.

## Important APIs/Data Structures
There are no C exports in this text file. The important concepts are the e500 libm variant, the FPU/SPE distinction, and how the build should route math sources for that target.

## Control Flow
No runtime control flow exists. The document guides build-time selection and developer understanding; Makefile fragments in the same tree implement the actual flow.

## Dependencies
The note depends conceptually on the neighboring `Makefile.arch` files and e500 source files. It does not include headers or define macros itself.

## Integration Points
It integrates with maintainers and build configuration by clarifying why e500 has a specialized subtree. The key nearby integration points are `powerpc/e500/Makefile.arch`, `powerpc/e500/fpu/Makefile.arch`, `and powerpc/e500/spe-raise.c`.

## Risks
Documentation can become stale if the e500 build split changes. The visible text begins: "The routines this math library have been derived from the e500 math library in eglibc. The original e500 port to glibc was done by Aldy Hernandez, <aldyh@redhat.com>, and the port to eglibc was done by Joseph S. Myers, <joseph@codesourcery.com> It has been ported to uClibc by Steve Papacharalambous <stevep@freescale.com> 19 December, 2006".

## Test/Build Signals
There is no direct test for this file. Its accuracy is indirectly validated when e500 and e500/fpu builds choose the expected source files and the architecture-specific fenv tests pass.
