# `content_disposition` — Pure Blood Zero-Alloc HTTP `Content-Disposition` Parser & Formatter

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/content-disposition/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/content-disposition/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/content-disposition@v0.1.0 --name content_disposition`
> **Docs & Benchmarks:** [blood-libs.github.io/content-disposition/](https://blood-libs.github.io/content-disposition/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.404 ms | 1.296 ms | **Blood 3.21× faster** |
| WASM32 `Oz` gz | 10.0 KiB | 161.6 KiB | -94% |
| Native ELF / RSS | 166.8 KiB / 1868 KiB | 552.2 KiB / 2460 KiB | -70% ELF |
| LLVM Tests | 74/74 passed (0.84s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **HTTP `Content-Disposition`** parser, **RFC 6266 / RFC 5987 /
RFC 8187 / RFC 2231** parameter decoder, anti-path-traversal filename sanitizer, and
**RFC 6266 / RFC 8187** header formatter in pure **Blood `v0.0.26`** with semantic parity
against [`y0zong/content-disposition`](https://github.com/y0zong/content-disposition)
(`content_disposition 0.4.0`, 2.76M+ downloads, `MIT OR 0BSD`).

## Capabilities & Scope

- **Zero-Allocation Parser & Quote-Aware Parameter Scanner (`parse.blood`, `types.blood`):**
  - `parse_bytes` / `parse_bytes_range` produce a `@derive(Copy)` `ContentDispositionView`
    classifying `inline`, `attachment`, `form-data`, and arbitrary extension disposition
    tokens with **0 heap allocations**.
  - `ParamIter` yields `@derive(Copy)` `ParamSpan` slices over `;`-delimited parameters while
    properly respecting RFC 9110 `quoted-string` boundaries (`;` inside quotes, `\"` and `\\`
    `quoted-pair` escapes, whitespace around `=`, and malformed segment skipping).
  - `extract_filename_full_into`, `extract_filename_into`, and `extract_name_into` decode
    directly into caller-supplied `[u8]` stack buffers with `@budget(max_heap_allocs: 0)`.
- **Full RFC 6266 / RFC 5987 / RFC 8187 / RFC 2231 Decoding (`parse.blood`, `tables.blood`):**
  - Enforces **RFC 6266 §4.3 precedence**: valid unquoted `filename*` overrides plain
    `filename` regardless of parameter order, while invalid/quoted/unsupported `filename*`
    cleanly falls back to `filename`.
  - Decodes **UTF-8** (with full UTF-8 validation), **ISO-8859-1 / Latin-1**,
    **Windows-1252** (`0x80..=0x9F` mapped via `WIN1252_80_9F`), and **US-ASCII** aliases
    using 256-byte lookup tables (`TCHAR_LUT`, `ATTR_CHAR_LUT`, `HEX_LUT`, `WS_LUT`).
  - Assembles **RFC 2231** multi-segment continuations (`filename*0*`/`filename*1*`,
    `filename*0`/`filename*1`, out-of-order and mixed encoded/plain segments, rejecting
    leading-zero section indices).
  - Preserves lenient percent-decoding parity with `content_disposition 0.4.0` on incomplete
    or non-hex `%` sequences and never percent-decodes plain `filename` values or RFC 2047
    encoded words.
- **Anti-Path-Traversal & Control-Character Sanitizer (`parse.blood`, `owned.blood`):**
  - `sanitize_filename_into`, `sanitize_filename_in_place`, and `sanitize_filename` strip
    Unix (`/`) and Windows (`\`) directory prefixes, remove all C0 control characters
    (`0x00..=0x1F`) and `DEL` (`0x7F`), trim outer ASCII spaces, and reject empty names,
    `"."`, and `".."`.
- **Owned Ergonomic API (`owned.blood`):**
  - `parse_content_disposition(header)` returns `ParsedContentDisposition` (`disposition:
    DispositionType`, `params: std.OrderedMap<str, str>`) with `.name()`, `.filename_full()`,
    `.filename()` (sanitized), `.filename_split()` (`FilenameSplit`, matching upstream `0.4.0`
    `filename()`), `.param(key)` (ASCII case-insensitive), and generic RFC 8187 / RFC 2231
    decoding for all parameters.
- **RFC 6266 / RFC 8187 Header Formatter (`format.blood`):**
  - Zero-allocation `format_disposition_into`, `format_attachment_into`, `format_inline_into`,
    and `format_form_data_into` plus owned wrappers (`format_attachment`, `format_inline`,
    `format_disposition`) emitting safe ASCII quoted-string fallbacks paired with canonical
    `filename*=UTF-8''...` percent-encoding.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles natively and to freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Proven zero-allocation hot paths:** 6 `@budget(max_heap_allocs: 0)` proofs verify that
  header parsing, quote-aware parameter iteration, RFC 8187 / RFC 2231 filename extraction,
  path-traversal sanitization, header formatting, and full format→parse→extract→sanitize
  round-trips perform zero heap allocations.
- **Verified & fuzz-hardened:** 74 VM tests across `content_disposition_tests.blood` (60 unit,
  upstream `0.4.0` parity, Greenbytes `tc2231`, RFC 6266/8187/2231, sanitizer, LUT, and
  formatter tests) and `budget_property_tests.blood` (6 `@budget(max_heap_allocs: 0)` proofs,
  5 `std.Tape` property tests, and 3 zero-trap fuzz suites).

## Installation

Add `content_disposition` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "content_disposition", git: "https://github.com/Blood-Libs/content-disposition", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Allocation Parse, Decode & Sanitize

```blood
let header: str = "attachment; filename=\"fallback.pdf\"; filename*=UTF-8'pt-BR'relat%C3%B3rio%202026.pdf"
let view: content_disposition.ContentDispositionView = content_disposition.parse_bytes(header)
assert view.is_attachment()

let buf: [u8; 256] = [0u8; 256]
let .Some(n) = view.extract_filename_into(header, mut buf) else {
    assert false
    return
}
assert std.bytes.eq(buf[0u64..n], "relatório 2026.pdf")
```

### Owned Ergonomic API & Path-Traversal Defense

```blood
let dis: content_disposition.ParsedContentDisposition = content_disposition.parse_content_disposition(
    "form-data; name=\"cover\"; filename=\"../../etc/exif.jpg\"",
)
assert dis.disposition_type() == .FormData
assert dis.name() == .Some("cover")
assert dis.filename_full() == .Some("../../etc/exif.jpg")
assert dis.filename() == .Some("exif.jpg")
```

### RFC 6266 / RFC 8187 Header Formatting

```blood
let hdr: str = content_disposition.format_attachment("relatório 2026.pdf")
assert hdr == "attachment; filename=\"relat_rio 2026.pdf\"; filename*=UTF-8''relat%C3%B3rio%202026.pdf"

let out: [u8; 256] = [0u8; 256]
let len: u64 = content_disposition.format_attachment_into("relatório 2026.pdf", mut out)?
assert std.bytes.eq(out[0u64..len], hdr)
```

## Parity & Coverage vs Upstream `content_disposition 0.4.0`

| Capability | Upstream `content_disposition 0.4.0` | `content_disposition` `v0.1.0` |
|---|---|---|
| Disposition types (`Inline`, `Attachment`, `FormData`, `Extension`) | Yes | Yes (both zero-alloc `DispositionKind` & owned `DispositionType`) |
| Case-insensitive header & parameter names | Yes | Yes |
| Quote-aware `;` inside quotes & RFC 9110 `\"`/`\\` `quoted-pair` unescaping | No (naive `split(';')`) | **Yes** |
| RFC 5987 / RFC 8187 `filename*` (`UTF-8`, `ISO-8859-1`, `Windows-1252`, `US-ASCII`) | Yes (via `charset` / `encoding_rs`) | Yes (built-in zero-dep LUTs) |
| RFC 6266 §4.3 `filename*` priority over plain `filename` | No (skips `filename*` when `filename` exists) | **Yes** (with automatic fallback when `filename*` is invalid) |
| RFC 2231 continuations (`*0`/`*0*`, `*1`/`*1*`, mixed & reordered) | Yes | Yes |
| Stem/extension split (`filename_split()` vs upstream `filename()`) | Yes (`Option<(String, Option<String>)>`) | Yes (`Option<FilenameSplit>`) |
| Anti-path-traversal & control-char filename sanitizer | No | **Yes** (`sanitize_filename`, `sanitize_filename_into`, `sanitize_filename_in_place`) |
| RFC 6266 / RFC 8187 header formatter (`attachment`, `inline`, `form-data`) | No | **Yes** (zero-alloc `*_into` + owned) |
| Zero-allocation streaming API (`@budget(max_heap_allocs: 0)`) | No (`BTreeMap`/`HashMap`/`String` allocs) | **Yes** (`parse_bytes`, `ParamIter`, `extract_*_into`) |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes | **Yes** (`caps: []`, 0 external deps) |

## Known Limitations

- **Supported charsets:** RFC 5987 / RFC 8187 / RFC 2231 decoding natively supports **UTF-8**,
  **ISO-8859-1 / Latin-1**, **Windows-1252**, and **US-ASCII** (plus standard IANA/WHATWG
  aliases), covering RFC 8187 §3.2 (`UTF-8` required) and legacy Latin-1 headers while
  keeping zero external dependencies and compact WASM32 binary size. Legacy non-UTF-8
  encodings such as `Shift_JIS`, `GBK`, or `ISO-2022-JP` are treated as unsupported
  charsets and cleanly fall back to plain `filename` when present.
- **Zero-allocation continuation cap:** The stack-resident zero-allocation path
  `extract_filename_full_into` supports up to 32 RFC 2231 continuation segments (`*0`..`*31`)
  without allocating; the owned `parse_content_disposition` API supports up to 1,024 segments.
- **Strict UTF-8 validation on `UTF-8` `filename*`:** Invalid UTF-8 byte sequences in
  `filename*=UTF-8''...` are rejected (falling back to plain `filename` if present) rather
  than inserting `U+FFFD` replacement characters.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `content_disposition` 0.4.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`12575516842246635425`), ABBA interleaving, and `5×` liveness gates. Full harness and all 290 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 290-content-disposition Benchmark Workload (HTTP `Content-Disposition` Parsing, RFC 5987/8187/2231 Decoding & Path-Traversal Sanitization)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.404 ms/call | 1.296 ms/call | **Blood 3.21× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1868 KiB | 2460 KiB | -24% |
| **Native ELF binary** (stripped release) | 166.8 KiB | 552.2 KiB | -70% |
| **Release build time** (cold) | 1.6s | 5.1s | 3.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.511 ms/call | 2.362 ms/call | **Blood 4.62× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 32.0 KiB / **12.2 KiB** | 262.0 KiB / 165.2 KiB | -93% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 23.1 KiB / **10.0 KiB** | 237.6 KiB / 161.6 KiB | -94% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=74 executed=74 passed=74 failed=0 skipped=0 refused=0` (0.84s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.21× faster natively** (`0.404 ms` vs `1.296 ms`) and **Blood is 4.62× faster in WASM32** (-94% `Oz` gz), with `0 unsafe`, `caps: []`, -70% native ELF, and -24% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and RFC specification notes are documented in [`NOTICE.md`](NOTICE.md).
