# `midly`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/midly/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/midly/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/midly@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/midly/](https://blood-libs.github.io/midly/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.305 ms | 0.317 ms | **Blood 1.04× faster** |
| WASM32 `Oz` gz | 6.8 KiB | 11.2 KiB | -39% |
| Native ELF / RSS | 156.3 KiB / 1816 KiB | 308.2 KiB / 2436 KiB | -49% ELF |
| LLVM Tests | 24/24 passed (1.06s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` parser, encoder, real-time MIDI 1.0 wire/stream engine, and timing toolkit for **Standard MIDI Files (SMF 0/1/2)**, **RIFF/RMID**, and **Live MIDI 1.0** — an independent Blood port inspired by [`kovaxis/midly`](https://github.com/kovaxis/midly) with an integrated **TempoMap**, **multi-track merger**, and **note extractor**.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 `extern service`**, **0 external dependencies** (Blood `std` only).
- **Freestanding `wasm32-unknown-unknown`, Blood BIR VM, and native LLVM compatible** — operates purely over `[u8]`, with zero disk, OS, or audio I/O assumptions.
- **Zero-allocation hot paths** — `peek_smf_header`, `validate_smf_header`, `read_vlq`, `read_vlq_lenient`, `write_vlq_to_slice`, `note_to_freq_hz`, and `pitch_bend_f64` are proven under **`@budget(max_heap_allocs: 0)`**.
- **Lossless roundtrips & trap-free fuzzing** — verified with `std.Tape` property tests across SMF (with and without Running Status), VLQ bijection over `0..=0x0FFFFFFF`, Live/Stream interleaving, `TempoMap`, and arbitrary byte fuzzing.

## Installation

```sh
blood pkg add github:Blood-Libs/midly@v0.2.0
```

## Quick Examples

### Parse, Inspect & Re-Encode an SMF (`.mid` or `.rmi`)

```blood
// Zero-allocation header peek (verified @budget(max_heap_allocs: 0))
assert midly.validate_smf_header(raw_bytes)
let peek: midly.PeekedHeader = midly.peek_smf_header(raw_bytes)?

// Parse in strict SMF 1.0 mode (or lenient default `midly.parse`)
let smf: midly.Smf = midly.parse_strict(raw_bytes)?

// Encode with Running Status compression (true) or explicit status bytes (false)
let compact: Vec<u8> = midly.encode(smf, true)?
let explicit: Vec<u8> = midly.encode(smf, false)?
assert midly.parse_strict(compact.view_of())? == smf
assert midly.parse_strict(explicit.view_of())? == smf
```

### Live MIDI 1.0 Byte Stream (Running Status + Interleaved System Realtime)

```blood
let parser: midly.MidiStreamParser = midly.MidiStreamParser.new()
// TimingClock (0xF8) injected mid-NoteOn and between Running Status notes:
let events: Vec<midly.LiveEvent> = parser.feed([0x90u8, 60u8, 0xF8u8, 100u8, 64u8, 90u8])
// Produces: TimingClock, NoteOn(ch 0, C4, vel 100), NoteOn(ch 0, E4, vel 90)
assert events.len() == 3u64
assert events[0u64] == .Realtime(.TimingClock)
```

### TempoMap (`O(log N)`), Multi-Track Merge & Note Extraction

```blood
let tempo_map: midly.TempoMap = midly.TempoMap.from_smf(smf)
let bpm_start: f64 = tempo_map.bpm_at(0u64)
let t_us: u64 = tempo_map.tick_to_micros(960u64)
let back_tick: u64 = tempo_map.micros_to_tick(t_us)
let duration_us: u64 = midly.total_duration_micros(smf)

// Deterministic Format-1 track merge sorted by (abs_tick, track_index, seq_index)
let timeline: Vec<midly.TimedEvent> = midly.merge_tracks(smf)

// Pair NoteOn (vel > 0) with NoteOff or NoteOn (vel == 0)
let notes: Vec<midly.NoteSpan> = midly.extract_notes(smf)
for n in notes {
    let label: str = midly.note_name(n.key)       // e.g. "C4"
    let hz: f64 = midly.note_to_freq_hz(n.key)    // e.g. 261.625565... Hz (A4 = 440.0 Hz)
    let _ = (label, hz)
}
```

## API Surface

| Module | Key Types & Functions |
|---|---|
| `primitive.blood` | `u4`, `u7`, `u14`, `u15`, `u24`, `u28` (`@derive(Copy, Eq, Ord, Hash, Show)`), `VlqRead`, `vlq_len`, `read_vlq` *(0-alloc)*, `read_vlq_lenient` *(0-alloc)*, `write_vlq`, `write_vlq_to_slice` *(0-alloc)*, `encode_vlq`, `PitchBend`, `pitch_bend_f64` *(0-alloc)*, `pitch_bend_u14_f64`, `note_name`, `note_to_freq_hz` *(0-alloc)*, `Format`, `Fps`, `Timing`, `SmpteTime`, `Header`, `PeekedHeader`, `peek_smf_header` *(0-alloc)*, `validate_smf_header` *(0-alloc)* |
| `event.blood` | `MidiMessage` (7 Channel Voice variants), `MetaMessage` (all 18 official SMF meta-events + `Unknown`), `TrackEventKind` (`.as_live_event`), `TrackEvent` |
| `smf.blood` | `Smf`, `parse`, `parse_lenient`, `parse_strict`, `parse_with_mode`, `encode`, `encode_into` (with optional Running Status) |
| `live.blood` | `MtcQuarterFrameMessage`, `SystemCommon`, `SystemRealtime`, `LiveEvent` (`.parse`, `.to_track_event_kind`), `parse_live`, `encode_live_event`, `encode_live_event_into`, `encode_live_event_with_running_status`, `MidiStreamParser` (`.new`, `.with_max_sysex_len`, `.feed_byte_into`, `.feed_into`, `.feed`, `.flush_into`, `.flush`, `.running_status`, `.reset`) |
| `timing.blood` | `TempoPoint`, `TempoMap` (`.from_smf`, `.tick_to_micros`, `.micros_to_tick`, `.bpm_at`, `.total_duration_micros`), `total_duration_micros`, `max_track_tick`, `TimedEvent`, `merge_tracks`, `NoteSpan`, `extract_notes` |
| `error.blood` | `MidiError` (`@derive(Copy, Eq, Hash, Show)` with `.format()`) |

## Parity & Coverage vs `kovaxis/midly`

| Capability | Upstream `kovaxis/midly` | `Blood-Libs/midly` | Notes |
|---|---|---|---|
| Restricted MIDI integers (`u4`/`u7`/`u14`/`u15`/`u24`/`u28`) | Yes | **100%** | Safe pure Blood structs (0 `unsafe` slice transmutes), checked + lossy constructors |
| VLQ codec (1..=4 bytes, strict & lenient) | Yes | **100%** | Plus zero-alloc `read_vlq`, `vlq_len`, `write_vlq_to_slice` |
| SMF 0 / 1 / 2 + RIFF/RMID container unwrap | Yes | **100%** | Unknown chunks skipped per SMF 1.0; extended `MThd` supported |
| Strict vs Lenient parsing modes | Cargo feature flag | **100% runtime API** | `parse_strict` vs `parse_lenient` / `parse` selectable per call |
| Running Status (decode & encode) | Yes | **100%** | Configurable `encode(smf, running_status: bool)` |
| All 18 SMF Meta-Events + `Unknown` | Yes | **100%** | `0x00`..`0x7F` including `SmpteOffset`, `TimeSignature`, `KeySignature` |
| Multi-packet SysEx (`0xF0` + `0xF7` Escape) | Yes | **100%** | Verified against real upstream `SysExTest.mid` |
| Live MIDI 1.0 wire packet parser & encoder | Yes | **100%** | `LiveEvent`, `SystemCommon`, `SystemRealtime`, `MtcQuarterFrameMessage` |
| Stateful `MidiStreamParser` (RS + interleaved Realtime) | Yes (`stream::MidiStream`) | **100%** | Chunk-invariant, configurable SysEx cap, immediate `0xF1`/`0xF2`/`0xF3`/`0xF6`/`0xF7` completion |
| Zero-alloc header validation (`@budget(max_heap_allocs: 0)`) | Lazy `parse()` | **100%** | `peek_smf_header` & `validate_smf_header` verified at 0 heap allocs |
| `TempoMap` (`O(log N)` tick ↔ μs, BPM, SMPTE) | Not in upstream | **Added** | Exact integer rational arithmetic for Metrical & all 4 SMPTE rates |
| `merge_tracks` & `extract_notes` | Not in upstream | **Added** | Stable `(abs_tick, track_index, seq_index)` merge + FIFO note pairing (`NoteOff` & `NoteOn vel=0`) |
| Musical helpers (`note_name`, `note_to_freq_hz`, `pitch_bend_f64`) | `PitchBend` only | **Added** | Exact A4=440Hz IEEE-754 octave scaling + scientific pitch notation |
| File I/O (`Smf::save`), `rayon` parallelism, `Arena` | Optional features | **Intentionally omitted** | Pure `caps: []` `[u8]` library; combine with `std.sys.Fs` in host binaries |

## Known Limitations

- **Owned payloads in `Smf`:** Because Blood views do not escape owned structs across collections, `SysEx`, `Escape`, and variable-length `MetaMessage` payloads store owned `Vec<u8>` rather than lifetime-borrowed slices (`&'a [u8]`). For zero-allocation scanning of headers and VLQs, use `peek_smf_header`, `validate_smf_header`, and `read_vlq`.
- **No direct OS/filesystem I/O or multi-threaded `rayon` decoding:** By design (`caps: []`), file I/O and audio device transport live outside the pure core.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `midly` 0.5.3 using identical fixtures, identical FNV-1a 64-bit output checksums (`18055642045504908402`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 80-midly Benchmark Workload (Standard MIDI File Format 1 Multi-Track Decode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.305 ms/call | 0.317 ms/call | **Blood 1.04× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1816 KiB | 2436 KiB | -25% |
| **Native ELF binary** (stripped release) | 156.3 KiB | 308.2 KiB | -49% |
| **Release build time** (cold) | 1.4s | 2.8s | 2.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.448 ms/call | 0.467 ms/call | **Blood 1.04× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 21.1 KiB / **7.5 KiB** | 29.5 KiB / 11.4 KiB | -34% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 14.9 KiB / **6.8 KiB** | 24.8 KiB / 11.2 KiB | -39% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=24 executed=24 passed=24 failed=0 skipped=0 refused=0` (1.06s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.04× faster natively** (`0.305 ms` vs `0.317 ms`) and **Blood is 1.04× faster in WASM32** (-39% `Oz` gz), with `0 unsafe`, `caps: []`, -49% native ELF, and -25% Peak RSS.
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

## License & Credits

Licensed under the **MIT License** — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for upstream `kovaxis/midly` attribution (`Unlicense`, commit `0f652b5880248a62c3cafeaa6b084f8ea02e5ac4`).
