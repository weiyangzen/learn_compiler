# Research: sources/newlib-cygwin/libgloss/sparc_leon/pnpinit_malloc.c

## Purpose
Scans the LEON AMBA Plug and Play tables to discover on-chip peripherals and expose APB/AHB device information. This file initializes runtime globals such as console, timer, and interrupt-controller base addresses from discovered GAISLER devices. This variant builds an allocated device tree and offers iteration, allocation ownership, and parent-search helpers.

## Important APIs/Data Structures
- Functions: `ambapp_alloc_dev_struct`, `ambapp_addr_from`, `ambapp_ahb_dev_init`, `ambapp_apb_dev_init`, `ambapp_add_scanned_bus`, `ambapp_has_been_scanned`, `ambapp_scan`, `ambapp_dev_match_options`, `ambapp_for_each_apb`, `ambapp_for_each`, `ambapp_alloc_dev`, `ambapp_free_dev`, `ambapp_dev_find_match`, `ambapp_find_apbslvs_next`, `ambapp_find_apbslv`, `ambapp_find_apbslv_next`, `ambapp_find_apbslvs`, `ambapp_find_ahbslvs_next`, `ambapp_find_ahbslv_next`, `ambapp_find_ahbslv`, plus 3 more.
- Macros/constants include `AMBA_CONF_AREA`, `AMBA_AHB_SLAVE_CONF_AREA`, `AMBA_APB_SLAVES`, `DPRINTF`, `MAX_NUM_BUSES`.
- Local/declared structs include `ambapp_dev_hdr`, `ambapp_dev_hdr`, `ambapp_mmap`, `ambapp_pnp_ahb`, `ambapp_ahb_info`, `ambapp_mmap`, `ambapp_pnp_apb`, `ambapp_apb_info`, `ambapp_dev_hdr`, `ambapp_mmap`, `ambapp_dev_hdr`, `ambapp_pnp_ahb`, plus 20 more.

## Control Flow
The scanner walks AHB master and slave PnP records, copies each hardware record before decoding it, initializes temporary or allocated device descriptors, recurses through AHB/AHB bridges while tracking already-scanned buses, and descends through APB bridge slave tables. Match callbacks copy requested device information or populate the persistent tree depending on the variant.

## Dependencies
- Includes: `asm-leon/amba.h`, `asm-leon/lambapp.h`, `string.h`.
- Depends on LEON/SPARC headers and hardware conventions such as AMBA PnP records, PSR/WIM registers, trap tables, or GPTIMER MMIO depending on the file.

## Integration Points
- Integrated into the SPARC LEON bare-metal libgloss runtime and trap table support; C code, startup code, or interrupt paths call these symbols directly.

## Risks
- Most behavior is hardware- and ABI-sensitive; incorrect constants, trap-table wiring, register-window state, or MMIO base addresses can fail before ordinary diagnostics are available.
- Bridge recursion is bounded by a fixed scanned-bus array; overflowing or misidentifying buses can miss devices or duplicate scans.
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: assemble/compile with SPARC LEON headers and macros; runtime signal is successful boot/trap handling, AMBA discovery, timer operation, or no-cache memory access on LEON hardware/simulator.
