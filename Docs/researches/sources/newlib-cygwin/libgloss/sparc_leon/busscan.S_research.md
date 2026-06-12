# Research: sources/newlib-cygwin/libgloss/sparc_leon/busscan.S

## Purpose
- Implements compact AMBA bus scan helpers used during early LEON3 device discovery.

## Important APIs/Data Structures
- Exports `ahbslv_scan`, `apbslv_scan`, and `iobar_getbase`.

## Control Flow
- `ahbslv_scan` scans AHB slave config entries by vendor/device, `apbslv_scan` scans APB entries under a base, and `iobar_getbase` decodes an APB I/O bar against the APB base.

## Dependencies
- Depends on LEON3 AMBA config-space layout and vendor/device bit positions.

## Integration Points
- Called by `lcpuinit.S` to locate APB bridge, UART, GPTIMER, and IRQMP before C initialization.

## Risks
- The code uses hard-coded iteration bounds and address constants; incompatible SoC layouts will not be discovered.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
