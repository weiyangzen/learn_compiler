# Research: sources/newlib-cygwin/libgloss/microblaze/Makefile.inc

## Purpose
Build fragment for MicroBlaze libgloss startup, simulator, Linux syscall, and Xilinx helper objects.

## Important APIs/Data Structures
Defines CRT object groups, simulator variants, Linux support objects, Xilinx malloc/printf/sbrk objects, and install rules.

## Control Flow
Automake uses this fragment to compile assembly and C support files, archive or install the right object sets, and honor multilib layout.

## Dependencies
Depends on newlib/libgloss make variables, MicroBlaze compiler/assembler support, and selected target configuration.

## Integration Points
Connects MicroBlaze CRT variants (`crt0`-`crt4`, `crtinit`, profiling init files) with syscall and utility sources.

## Risks
Wrong CRT variant selection changes vector and exit behavior. Helper objects such as `xil_malloc` can conflict with standard malloc if linked unintentionally.

## Test/Build Signals
Target build should produce selected CRT objects and install them under the target lib path.
