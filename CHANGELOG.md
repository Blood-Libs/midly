# Changelog

All notable changes to `midly` are documented in this file.

## [0.2.0] - 2026-12-31

### Performance
- **Zero-`sret`, trap-free SMF track parser (`smf.blood`):** replaced per-event `parse_track_event_at` `sret` decoding with tight `@overflow(wrap)` `parse_track_chunk_lenient` and `parse_track_chunk_strict` loops over track subslices, featuring a `pos <= n - 4` 4-byte fast path (`51/51 PROVED, 0 CHECKED` traps in `parse_track_chunk_lenient`), unrolled 1-byte VLQ delta fast path, register running-status (`rs: u8`), single-dispatch Channel Voice decoding, out-of-line zero-`sret` meta/SysEx pushers, and `Vec.with_capacity<TrackEvent>((n >> 2) + 4)` pre-allocation (eliminating per-track reallocations while trimming over-allocation).
- **Inlined MIDI primitives & bulk payload copy (`primitive.blood`, `event.blood`):** added `@inline(always)` to `u4`/`u7`/`u14`/`u15`/`u24`/`u28`/`Format`/`Fps`/`MidiMessage` helpers, unrolled 1-byte VLQ fast path in `read_vlq`/`read_vlq_lenient`, `std.bytes.load_u32_be` in `tag_eq4`, and bulk `Bytes.push_bytes` + `into_vec` in `copy_slice_to_vec`.
- **Verification:** `blood profile midly --prove` improved from `226 proved, 58 checked (89.5% loop-proved)` to `322 proved, 43 checked (94.4% loop-proved)`; VM BIR benchmark steps reduced `16.09M → 8.73M` (`1.84×` total, `~3.5×` inside `midly.parse`) with bit-exact parity; 0 `unsafe`, `caps: []`, 24/24 tests passing.

## [0.1.0] - 2026-12-30

### Added
- **MIDI Primitives & VLQ Codec (`primitive.blood`, `error.blood`):**
  - Range-validated `@derive(Copy, Eq, Ord, Hash, Show)` restricted MIDI integer types: `u4`, `u7`, `u14` (with `from_lsb_msb`/`lsb`/`msb`), `u15`, `u24`, and `u28`.
  - Complete SMF 1.0 Variable Length Quantity codec (`vlq_len`, `read_vlq`, `read_vlq_lenient`, `write_vlq`, `write_vlq_to_slice`, `encode_vlq`).
  - Musical helpers: `note_name` (`60 -> "C4"`), `note_to_freq_hz` (equal temperament `A4 = 440.0 Hz`, 0 heap allocs), `PitchBend`, and `pitch_bend_f64`.
  - Zero-allocation SMF & RIFF/RMID header inspection (`peek_smf_header`, `validate_smf_header`), verified under `@budget(max_heap_allocs: 0)`.
- **SMF 0/1/2 & RIFF/RMID Parser and Encoder (`event.blood`, `smf.blood`):**
  - Full `Header` (`Format`: `SingleTrack`/`Parallel`/`Sequential`; `Timing`: `Metrical(u15)` and SMPTE `Timecode(Fps, u8)` for 24, 25, 29.97 drop-frame, and 30 fps).
  - All 7 Channel Voice `MidiMessage` types, `SysEx`, `Escape` (multi-packet SysEx continuations), and all 18 official SMF 1.0 `MetaMessage` events plus `Unknown`.
  - Runtime-selectable `parse_strict` vs `parse_lenient` / `parse` (tolerating missing `EndOfTrack` and truncated trailing chunks/events), unknown chunk skipping per SMF 1.0, RIFF/RMID unwrapping, and `encode(smf, running_status: bool)`.
- **Live MIDI 1.0 Wire & Streaming Engine (`live.blood`):**
  - `LiveEvent`, `SystemCommon` (`SysEx`, `MidiTimeCodeQuarterFrame`, `SongPosition`, `SongSelect`, `TuneRequest`, `Undefined`), `SystemRealtime` (`TimingClock`, `Start`, `Continue`, `Stop`, `ActiveSensing`, `Reset`, `Undefined`), `parse_live`, and `encode_live_event`.
  - Stateful `MidiStreamParser` supporting Running Status, System Common Running Status cancellation, configurable SysEx buffer cap, and interleaved System Realtime bytes anywhere in the byte stream without disturbing Running Status.
- **TempoMap, Multi-Track Merger & Note Extractor (`timing.blood`):**
  - `TempoMap.from_smf` with `O(log N)` binary search for `tick_to_micros`, `micros_to_tick`, `bpm_at`, and `total_duration_micros` (supporting both Metrical multi-tempo songs and all 4 SMPTE Timecode rates).
  - Deterministic `merge_tracks` sorted by `(abs_tick, track_index, seq_index)` with both `abs_tick` and `time_micros`.
  - FIFO `extract_notes` pairing `NoteOn (vel > 0)` with `NoteOff` or `NoteOn (vel == 0)`.
- **Verification Suite:** 24 Blood tests including authentic SMF 0/1/2/SMPTE/RMID fixtures, real upstream `SysExTest.mid`, `@budget(max_heap_allocs: 0)` proofs, and 5 `std.Tape` property/fuzz test suites.
