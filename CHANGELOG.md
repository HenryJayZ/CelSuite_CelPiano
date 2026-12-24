# Changelog

All notable changes to **CelSuite - CelPiano** will be documented in this file.

## [v2612.24.1] - 2026-12-24

### Added
- 🎹 **Instant-play keyboard instrument:** realistic pianos, choir, strings, brass & winds, organs, pads, bass, guitars and drums — click/drag the on-screen keyboard (drag = glissando, press lower = louder) or play from your laptop keys (`Z`-row lower, `Q`-row upper, `Space` = sustain pedal).
- 🎚️ **Layer blending:** stack a second instrument under the first (e.g. Grand Piano + Choir Aahs) with a smoothed volume blend, plus instant category/preset switching with no stuck notes.
- 🎤 **My Voice:** record up to 6 s, auto-trim/fade/normalize with YIN pitch detection, zero-click loop, Choir Mode (±7 cents unison detune), ADSR and offline voice presets.
- 🎙️ **Live Mic → Instrument:** sing a steady note and hear the active instrument — or your voice sample — with RMS gating, hysteresis and median smoothing (off by default).
- 🎹 **Hardware MIDI input (optional):** note on/off (velocity-0 aware), CC64 sustain, CC7 channel volume, program change and clean unplug handling via `mido`/`python-rtmidi`.
- 🔊 **Master capture:** record the full mix to `~/Music/CelPiano/celpiano-YYYYMMDD-HHMMSS.wav`.
- 📦 **Bundled SoundFonts:** GeneralUser GS 2.0.3 (`.sf2`) and MuseScore General (`.sf3`) with a resumable, checksum-verified fetcher — drop any `.sf2`/`.sf3` in and rescan.

### Audio Engine
- FluidSynth rendered offline via `fluid_synth_write_float` straight into preallocated buffers (no competing audio driver, no per-block allocations in the callback).
- Pure-NumPy voice sampler: Catmull-Rom Hermite resampling, zero-crossing crossfade loop, 16-voice polyphony with stealing.
- Vectorized Schroeder reverb (4 feedback combs → 2 series allpasses per channel) with preallocated delay lines and a fixed wet make-up gain.
- Soft limiter, 3 ms master-gain ramps, panic/swap fades and a monotonic capture ring buffer.
- Worst-case callback benchmark (512 frames @ 48 kHz, 24 FluidSynth voices + 16 sampler voices + reverb + limiter): **mean 2.60 ms, p99 3.98 ms, max 5.91 ms** against the 10.67 ms budget.

### Fixed (Pass 3 hostile audit)
- Replaced the pure-Python per-sample reverb loop with block-vectorized filtering; sanitized non-finite samples so they can never poison delay lines.
- Fixed FluidSynth reverb-width scaling (normalized 0–1 → C API 0–100), bounds-checked SoundFont preset parsing, and preset fallback reporting.
- Fixed YIN DC-offset ordering, microphone sample-rate fallback with a hard 6 s cap, live-tracker teardown order, focus-out stuck notes, glissando release on pointer-leave, and voice-preset path safety.
- Removed dead imports and aligned all branding to **CelPiano** (package `celpiano`, config slug `celpiano`, captures `~/Music/CelPiano`).

### Tests
- 41 headless tests passing (`QT_QPA_PLATFORM=offscreen python3 -m pytest -q`), including the real FluidSynth 1 s C-major smoke render to `/tmp/cel_piano_smoke.wav`.
