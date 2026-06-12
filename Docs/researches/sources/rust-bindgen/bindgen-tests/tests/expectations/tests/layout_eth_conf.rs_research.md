# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/layout_eth_conf.rs

## Purpose

This large expectation validates DPDK Ethernet configuration bindings, including many constants, enums, unions, bitfields, and nested configuration structs. It is a broad regression snapshot for layout, enum representation, and bitfield accessor generation.

## Important APIs and Data Structures

Structs include `__BindgenBitfieldUnit`, `rte_eth_rxmode`, `rte_eth_txmode`, `rte_eth_rss_conf`, `rte_eth_vmdq_dcb_conf`, `rte_eth_vmdq_dcb_conf__bindgen_ty_1`, `rte_eth_dcb_rx_conf`, `rte_eth_vmdq_dcb_tx_conf`, `rte_eth_dcb_tx_conf`, `rte_eth_vmdq_tx_conf`, and 12 more. Unions include `rte_eth_conf__bindgen_ty_2`. Enums include `rte_eth_rx_mq_mode`, `rte_eth_tx_mq_mode`, `rte_eth_nb_tcs`, `rte_eth_nb_pools`, `rte_fdir_mode`, `rte_fdir_pballoc_type`, `rte_fdir_status_mode`, `rte_eth_payload_type`. Constants include `ETH_MQ_RX_RSS_FLAG`, `ETH_MQ_RX_DCB_FLAG`, `ETH_MQ_RX_VMDQ_FLAG`, `ETH_VMDQ_MAX_VLAN_FILTERS`, `ETH_DCB_NUM_USER_PRIORITIES`, `ETH_VMDQ_DCB_NUM_QUEUES`, `ETH_DCB_NUM_QUEUES`, `RTE_ETH_FDIR_MAX_FLEXLEN`, `RTE_ETH_INSET_SIZE_MAX`, `RTE_ETH_FLOW_UNKNOWN`, `RTE_ETH_FLOW_RAW`, `RTE_ETH_FLOW_IPV4`, `RTE_ETH_FLOW_FRAG_IPV4`, `RTE_ETH_FLOW_NONFRAG_IPV4_TCP`, and 18 more. Generated bitfield/helper methods include `get_bit`, `raw_get_bit`, `set_bit`, `raw_set_bit`, `get`, `raw_get`, `set`, `raw_set`, `set_const`, `raw_set_const`, `header_split`, `set_header_split`, and 47 more. Generated inherent or trait methods include `new`, `get_const`, `raw_get_const`. Representation attributes observed: `C`, `u32`. Derive sets include `Copy, Clone, Debug, Default, Eq, Hash, Ord, PartialEq, PartialOrd`, `Debug, Copy, Clone, Hash, PartialEq, Eq`, `Debug, Default, Copy, Clone, Hash, PartialEq, Eq`, `Copy, Clone`. The generated `__BindgenBitfieldUnit` API provides endian-aware `get_bit`, `set_bit`, `get`, `set`, raw pointer accessors, and const setters for C bitfields. There are 15 explicit `Default` implementations, generally using zeroed `MaybeUninit` for C-compatible initialization.

## Control Flow

Runtime behavior is local to generated helper methods and compile-time layout checks; no `extern "C"` block is emitted in this snapshot. Unsafe helper methods operate on raw pointers or packed storage but do not call foreign code.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. Zero-initializing defaults depend on `std::mem::MaybeUninit` and `ptr::write_bytes`. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 28 size, 22 alignment, and 82 offset assertion expression(s).

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions. Bitfield helpers are sensitive to endian handling, raw pointer offsets, and packed-field widths. Zeroed defaults may be invalid for some semantic C++ objects even when they are useful for ABI snapshots.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target.
