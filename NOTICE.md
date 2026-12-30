# Third-Party Notices and Upstream Attribution

`midly` (`github:Blood-Libs/midly`) is an independent, clean-room port written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `kovaxis/midly` (Rust)
- **Repository:** <https://github.com/kovaxis/midly> (originally `negamartin/midly`, crate `midly v0.5.3`)
- **Commit Studied:** `0f652b5880248a62c3cafeaa6b084f8ea02e5ac4`
- **Original License:** The Unlicense (Public Domain dedication — <https://unlicense.org>)
- **Original Author:** `negamartin` and `kovaxis/midly` contributors
- **Notes:** API design, restricted MIDI integer types (`u4`/`u7`/`u14`/`u15`/`u24`/`u28`), SMF/RIFF-RMID parsing rules (strict and lenient modes), Running Status codec, Live MIDI 1.0 packet & stream state machine, and test fixtures (`SysExTest.mid` byte vector) were studied from this upstream repository. This Blood implementation is independently authored in idiomatic Blood `v0.0.26` and additionally provides a built-in `TempoMap` (`O(log N)` binary search), deterministic multi-track timeline merger (`merge_tracks`), paired note extractor (`extract_notes`), and musical helpers (`note_name`, `note_to_freq_hz`, `pitch_bend_f64`).

## Open Specifications Implemented

### 1. Standard MIDI Files (SMF) 1.0 Specification
- **Reference:** MIDI Manufacturers Association (MMA), *Standard MIDI-File Format Spec. 1.0* (and RP-019 Program/Device Name Meta-Events)
- **Scope:** `MThd` / `MTrk` chunks, unknown chunk skipping, Format 0 (`SingleTrack`), Format 1 (`Parallel`), Format 2 (`Sequential`), Metrical PPQN (`u15`) and SMPTE Timecode (`24` / `25` / `29.97` drop-frame / `30` fps), 1..=4 byte VLQ (`u28`), Running Status compression/decompression, multi-packet SysEx (`0xF0` + `0xF7` Escape), all 18 official Meta-Events, and RIFF/RMID container unwrapping.

### 2. MIDI 1.0 Detailed Specification
- **Reference:** MIDI Manufacturers Association (MMA), *The Complete MIDI 1.0 Detailed Specification*
- **Scope:** Channel Voice messages (`0x80..=0xEF`), System Common messages (`0xF0..=0xF7` including MTC Quarter Frame, Song Position Pointer, Song Select, Tune Request, and SysEx), System Realtime messages (`0xF8..=0xFF`) interleaved transparently in byte streams without disturbing Running Status.
