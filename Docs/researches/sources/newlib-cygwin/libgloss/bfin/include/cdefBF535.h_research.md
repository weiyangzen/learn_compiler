# Research: sources/newlib-cygwin/libgloss/bfin/include/cdefBF535.h

## Purpose

`cdefBF535.h` is the ADSP-BF535 register pointer map. It targets a different Blackfin register layout from the low-power BF52x/BF53x headers and exposes BF535-specific system, USB, memory-map, DMA, PCI, SPORT, SPI, UART, and bus-interface pointer macros.

## Important APIs/Data Structures

The header includes `defBF535.h` and `cdefblackfin.h`, defines `_PTR_TO_VOL_VOID_PTR`, and maps address macros to typed pointer macros. It warns when included under `__ADSPLPBLACKFIN__`, because BF535 is not an LP Blackfin target in this header's model.

Important groups include clock/system control with BF535-specific `pPLL_IOCKR` and `pPLL_IOCK`, JTAG/debug `pCHIPID`, SIC, watchdog, RTC, FIO, EBIU async and SDRAM controls, a `pUSBD_*` USB device register block with endpoint configuration/address/length macros for endpoints 0-7, memory map base pointers for core/system MMR, L1/L2, PCI spaces, async banks, and SDRAM banks, UART0/UART1 with DMA descriptor-style registers, timers 0-2 split into low/high counter/period/width halves, SPORT0/SPORT1 with DMA registers, SPI0/SPI1 with DMA registers, memory DMA controller registers, PCI bridge internal/external config registers, and system bus interface registers.

## Control Flow

There is no runtime control flow. Preprocessing gates repeated inclusion, emits a target warning under LP Blackfin, includes core/address headers, optionally suppresses MISRA macro diagnostics, defines pointer helper macros, and declares the register pointer macros.

## Dependencies

The file depends on `defBF535.h` for all numeric address names and on `cdefblackfin.h` for BF535-era core pointer definitions. It does not use `cdef_LPBlackfin.h`. `_PTR_TO_VOL_VOID_PTR` behavior changes under `_USE_LEGACY_CDEF_BEHAVIOUR`, affecting PCI and memory DMA pointer macros. `_MISRA_RULES` enables compiler-specific diagnostic pragmas.

## Integration Points

BF535 runtime, boot, board support, and device drivers include this header for direct MMR and memory-window access. Its API differs from BF534/BF52x naming in several places, such as `pUSBD_*` instead of `pUSB_*`, split timer registers, `pSPI0_*`/`pSPI1_*`, and PCI bridge register macros, so shared drivers need target-specific conditional code.

## Risks

Including this header for an LP Blackfin configuration only raises a warning, so incorrect target selection can continue compiling. Several pointer macros expose memory windows, PCI config space, and raw bus-interface registers, which carry high side-effect risk. Some DMA-related registers are cast as `volatile unsigned short *` even when they represent addresses split across high/low registers, so consumers must respect the BF535 register model. Naming differs significantly from adjacent headers, increasing porting risk.

## Test/Build Signals

Compile tests should include `cdefBF535.h` under a BF535 target and reference one macro from each distinctive area: `pPLL_IOCK`, `pUSBD_EPCFG0`, `pL1_DATA_A`, `pUART0_CONFIG_RX`, `pTIMER0_COUNTER_LO`, `pSPORT1_CONFIG_DMA_TX`, `pSPI1_DMA_INT`, `pPCI_CFG_CMD`, and `pDB_ACOMP`. A negative preprocess check under `__ADSPLPBLACKFIN__` should observe the intended warning.
