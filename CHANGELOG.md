# Changelog

All notable changes to `midly` are documented in this file.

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
