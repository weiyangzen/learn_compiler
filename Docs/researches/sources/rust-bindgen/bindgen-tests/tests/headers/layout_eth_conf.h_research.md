# Research: sources/rust-bindgen/bindgen-tests/tests/headers/layout_eth_conf.h

## Purpose
This c header is a bindgen regression fixture for layout, alignment, and packing validation. It is intentionally compact (428 lines) so bindgen output changes can be attributed to this specific construct rather than to a broad header surface.

## Important APIs/Data Structures
The important declarations are record/enum/union names: `rte_eth_rx_mq_mode`, `rte_eth_rxmode`, `rte_eth_tx_mq_mode`, `rte_eth_txmode`, `rte_eth_rss_conf`, `rte_eth_nb_tcs`, `rte_eth_nb_pools`, `rte_eth_vmdq_dcb_conf`, `rte_eth_dcb_rx_conf`, `rte_eth_vmdq_dcb_tx_conf`, `rte_eth_dcb_tx_conf`, `rte_eth_vmdq_tx_conf`; typedefs: `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`; variables/constants: `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`, `mq_mode`, `max_rx_pkt_len`, `split_hdr_size`, `pvid`, `rss_key_len`, `rss_hf`, `nb_queue_pools`, `enable_default_pool`. Direct preprocessor macros include `ETH_MQ_RX_RSS_FLAG`, `ETH_MQ_RX_DCB_FLAG`, `ETH_MQ_RX_VMDQ_FLAG`, `ETH_VMDQ_MAX_VLAN_FILTERS`, `ETH_DCB_NUM_USER_PRIORITIES`, `ETH_VMDQ_DCB_NUM_QUEUES`, `ETH_DCB_NUM_QUEUES`, `RTE_ETH_FDIR_MAX_FLEXLEN`, `RTE_ETH_INSET_SIZE_MAX`, `RTE_ETH_FLOW_UNKNOWN`, `RTE_ETH_FLOW_RAW`, `RTE_ETH_FLOW_IPV4`. Fixture bindgen flags are `--with-derive-hash --with-derive-partialeq --with-derive-eq --rustified-enum ".*"`. Feature cues present in the source: arrays and pointer depth, macros/constants, Rust trait derivation controls, bitfields.

## Control Flow
There is no runtime algorithm here. The file is parsed as a standalone bindgen input, clang builds the declaration graph, and bindgen then decides which Rust items, layouts, constants, methods, or trait impls should be emitted. The embedded `bindgen-flags` comment drives the harness through a specific option path before code generation. 

## Dependencies
The file is mostly self-contained and avoids external includes. Local `#define` directives are part of the test dependency surface because bindgen may translate or evaluate them. Its primary external dependency is the bindgen test harness invoking clang with the language mode implied by the extension and flags.

## Integration Points
The report target maps one-to-one with `sources/rust-bindgen/bindgen-tests/tests/headers/layout_eth_conf.h` under `bindgen-tests/tests`. The generated bindings are compared by the surrounding test suite against expectations for allowlists, blocklists, layout tests, derive decisions, naming, or codegen stability depending on the fixture name.

## Risks
Bitfield size, offset, and accessor generation can vary with target ABI and packing rules.

## Test/Build Signals
A successful signal is that bindgen can parse the file and generate Rust without panic or unsupported-type fallout. The adjacent bindgen test harness supplies compile, layout, trait, naming, and snapshot-style assertions; this header itself contains no standalone executable test. The `bindgen-flags` directive is an inline build signal consumed by the fixture runner.
