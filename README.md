<div align="center">

<img src="icon.webp" alt="CelSuite Logo" width="130" height="130" />

# CelSuite - CelPiano

**Instant-play PC keyboard instrument with realistic pianos, choir, strings, brass & winds, organs, pads, bass, guitars, drums — plus your own recorded voice playable across every key.**

[![Release](https://img.shields.io/github/v/release/HenryJayZ/CelSuite_CelPiano?style=for-the-badge&color=e8912d)](https://github.com/HenryJayZ/CelSuite_CelPiano/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-blue?style=for-the-badge)](#-downloads--releases)
[![GUI](https://img.shields.io/badge/GUI-PySide6%20LGPL-success?style=for-the-badge)](https://www.qt.io/qt-for-python)
[![Audio](https://img.shields.io/badge/Audio-FluidSynth%20%2B%20Voice%20Sampler-06b6d4?style=for-the-badge)](#-audio-engine--dsp)
[![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)](LICENSE)

<br/><br/>

<img src="banner.webp" alt="CelSuite CelPiano Banner" width="100%" style="border-radius: 14px; max-width: 820px;" />

<br/>

</div>

---

## 🌟 Overview

**CelSuite - CelPiano** is an offline-first, instant-play keyboard instrument (part of the CelSuite ecosystem): realistic pianos, choir, strings, brass & winds, organs, pads, bass, guitars, drums — plus your own recorded voice playable across every key. No DAW, no timeline, no login, no telemetry. Offline-first after the SoundFont fetch.

Click or drag the on-screen keyboard (drag = glissando; press lower on a key = louder), or play from your laptop keyboard: lower row `Z S X D C V G B H N J M`, upper row `Q 2 W 3 E R 5 T 6 Y 7 U`, with `Space` as the sustain pedal. Octave and transpose controls shift the range, category pills switch instruments instantly, and **Layer** blends a second instrument underneath (e.g. Grand Piano + Choir Aahs).

---

## 📸 Screenshots

<div align="center">

**Main window — Grand Piano, C-major chord held**

<img src="screenshots/main.png" alt="CelPiano main window with Grand Piano and a C-major chord held" width="100%" style="border-radius: 14px; max-width: 820px;" />

<br/><br/>

**Choir category with Layer blend enabled**

<img src="screenshots/choir-layer.png" alt="CelPiano choir category with layer blend" width="100%" style="border-radius: 14px; max-width: 820px;" />

<br/><br/>

**My Voice — record your voice and play it across every key**

<img src="screenshots/my-voice.png" alt="CelPiano My Voice panel" width="100%" style="border-radius: 14px; max-width: 820px;" />

<br/><br/>

**Settings — output/input devices, buffer size, SoundFonts and MIDI input**

<img src="screenshots/settings.png" alt="CelPiano settings drawer" width="100%" style="border-radius: 14px; max-width: 820px;" />

</div>

---

## 📦 Downloads & Releases

All portable bundles are published on the Releases tab. Source code lives privately at [HenryJayZ/CelSuite_CelPiano_Source-Code](https://github.com/HenryJayZ/CelSuite_CelPiano_Source-Code).

👉 **[Download the Latest Release (v2612.24.1)](https://github.com/HenryJayZ/CelSuite_CelPiano/releases/latest)**

| Platform | Edition | Format | Description |
| :--- | :--- | :--- | :--- |
| 🐧 **Linux** | Portable AppImage | `.AppImage` | Single-file portable app with bundled Qt/Python, FluidSynth/PortAudio libraries + both SoundFonts — `chmod +x`, then run |
| 🪟 **Windows** | Portable Single-File | `.exe` | Onefile Nuitka executable with bundled FluidSynth DLLs + both SoundFonts — download and double-click |

Current attached release assets: `CelSuite.CelPiano-v2612.24.1-Linux-x86_64.AppImage` (Linux) and `CelSuite.CelPiano-v2612.24.1-Windows-x86_64.exe` (Windows) — both complete Nuitka-packaged builds with GeneralUser GS + MuseScore General SoundFonts bundled.

---

## ✨ Key Features

- 🎹 **Instant-play categories:** Grand/Bright/Electric/Upright pianos, Choir Aahs/Oohs/Synth, strings, brass & winds, organs, pads, bass, guitars and full drum kits — switch instantly, no stuck notes.
- 🎚️ **Layer blending:** stack a second instrument under the first with a smoothed blend slider.
- 🎤 **My Voice sampler:** record up to 6 s, auto-trim/fade/normalize + YIN pitch detection, zero-click loop, Choir Mode (±7 cents unison), ADSR, offline presets.
- 🎙️ **Live Mic → Instrument:** sing and hear the active instrument (or your voice sample) — RMS gate, hysteresis and median smoothing, off by default.
- 🎹 **Hardware MIDI (optional):** notes, CC64 sustain, CC7 volume, program change and clean unplug handling.
- 🔊 **Master capture:** export the full mix to `~/Music/CelPiano/*.wav`.
- 📦 **Drop-in SoundFonts:** any `.sf2`/`.sf3` in `assets/soundfonts/` or `~/.local/share/celpiano/soundfonts/` appears after a rescan.

---

## 🎧 Audio Engine & DSP

- **FluidSynth, offline-rendered:** `fluid_synth_write_float` via ctypes straight into preallocated float32 buffers — no competing audio driver, no `get_samples()` allocations in the callback.
- **Pure-NumPy voice sampler:** Catmull-Rom Hermite resampling, zero-crossing crossfade loop, 16-voice polyphony with quietest-voice stealing.
- **Vectorized Schroeder reverb:** 4 parallel feedback combs → 2 series allpasses per channel, preallocated delay lines, block-chunked filtering (no per-sample Python loop), non-finite sanitization.
- **Safe master chain:** soft limiter, 3 ms gain ramps, panic/swap fades, monotonic capture ring.
- **Benchmark:** worst-case 512-frame blocks @ 48 kHz (24 FluidSynth voices + 16 sampler voices + choir + reverb + limiter) — **mean 2.60 ms, p99 3.98 ms, max 5.91 ms** vs the 10.67 ms budget.

---

## 🚀 Architecture

| Module | Role |
| :--- | :--- |
| `celpiano/audio/engine.py` | Event queue, mixer, limiter, capture ring, PortAudio stream |
| `celpiano/audio/synth_backend.py` | FluidSynth wrapper, preset discovery, category map, reverb scaling |
| `celpiano/audio/voice_sampler.py` | 16-voice sampler, Hermite interpolation, loop, Choir Mode, reverb |
| `celpiano/audio/pitch.py` | Pure-NumPy YIN pitch detection + voice-sample processing |
| `celpiano/audio/mic.py` | 6 s mic recorder + live YIN tracker |
| `celpiano/audio/midi_input.py` | Optional `mido` hardware MIDI input |
| `celpiano/ui/` | Main window, piano widget, voice panel, settings drawer, icons |
| `celpiano/config.py` | OS-aware paths + atomic JSON config |

---

## 🛠️ Quick Setup

### 🐧 Linux AppImage:

```bash
chmod +x CelSuite.CelPiano-v2612.24.1-Linux-x86_64.AppImage
./CelSuite.CelPiano-v2612.24.1-Linux-x86_64.AppImage
```

### 💻 Windows EXE:

Download `CelSuite.CelPiano-v2612.24.1-Windows-x86_64.exe` and double-click — no install, no Python needed (FluidSynth DLLs are bundled inside).

### 🐧 Linux (from source):

```bash
sudo apt install libfluidsynth3 libportaudio2   # Debian/Ubuntu/Mint/MX
# Arch/CachyOS: sudo pacman -S fluidsynth portaudio
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
./run.sh
```

### 💻 Windows (from source):

```bat
py -3 -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
run.bat
```

FluidSynth on Windows is not bundled by pyfluidsynth: put `libfluidsynth-3.dll` (from the FluidSynth Windows release, MSYS2, or QSynth) on `PATH` or in `C:\tools\fluidsynth\bin`. If it is missing the app still opens (voice sampler works) and shows a "FluidSynth is not installed" banner.

---

## 📜 Changelog

Latest release **v2612.24.1** — see [CHANGELOG.md](CHANGELOG.md) for the full history.

---

## 📄 License

CelPiano code is released under the **MIT License** (see [LICENSE](LICENSE)).

Bundled SoundFonts keep their own licenses: GeneralUser GS 2.0.3 is free for private/commercial music, and MuseScore General is MIT licensed.

<div align="center">
<img src="banner_footer.webp" alt="CelSuite CelPiano Footer" width="100%" style="border-radius: 14px; max-width: 820px;" />

<br>

<sub>Part of the <b>CelSuite</b> ecosystem - programs you didn't know you needed. Built with love by HenryJayz.</sub>
</div>
