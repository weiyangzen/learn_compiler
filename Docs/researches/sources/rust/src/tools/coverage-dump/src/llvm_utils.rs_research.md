# Research: sources/rust/src/tools/coverage-dump/src/llvm_utils.rs

## Purpose

Provides low-level helpers for LLVM IR coverage/profile string payloads: string unescaping, truncated MD5 hashing, and decoding optional zlib-compressed chunks.

## Important APIs/Data Structures

`unescape_llvm_string_contents` decodes LLVM `\\` and `\xx` escapes. `truncated_md5` returns the low 64 bits in LLVM little-endian order. `Parser::read_chunk_to_uncompressed_bytes` reads ULEB128 chunk lengths and returns borrowed or owned uncompressed bytes.

## Control Flow

String unescaping uses a byte regex replacement. Chunk reading first reads uncompressed and compressed lengths; zero compressed length borrows raw bytes, otherwise it inflates with a size limit and validates the final length.

## Dependencies

Depends on `regex::bytes`, `md-5`, `miniz_oxide`, `anyhow`, and the local `Parser` abstraction.

## Integration Points

Shared by `covmap` and `prf_names`, and indirectly by `covfun` through payload parsing. It centralizes LLVM-specific binary conventions so higher-level parsers stay simpler.

## Risks

The escape regex accepts two alphanumeric characters and then parses them as hex, so invalid LLVM-like escapes can panic. Compression support assumes zlib framing and exact uncompressed length.

## Test/Build Signals

Unit tests cover string unescaping. Integration signals include profile-name and filename table decoding; failures often manifest as bad hashes, UTF-8 errors, decompression errors, or leftover payload bytes.
