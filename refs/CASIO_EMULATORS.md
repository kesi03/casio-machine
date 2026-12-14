# Open-Source Casio Synthesizer Emulation

GitHub Repository Research Summary  
Date: 14 December 2026

## Overview

This document lists GitHub projects related to Casio synthesizer
emulation, synthesis engines, sample-based recreations, and utilities.

The projects cover several Casio instrument families:

- CZ: Phase-distortion synthesizers
- VZ: Interactive phase-distortion synthesizers
- VL: VL-Tone instruments
- SK: Sampling keyboards
- FZ: Professional samplers
- HT: Spectrum Dynamic synthesizers
- RZ: Digital drum machines
- MT / SA: Consumer keyboards

Not every project is a complete hardware emulator.

---

## 1. Primary Synthesizer Emulators

| Project | Casio Model | Technology | GitHub |
|---------|-------------|------------|--------|
| pdsynth | CZ family | C++ phase-distortion synthesis | [Repository](https://github.com/keithadler/pdsynth) |
| Cosmo PD-101 | CZ-101 | Rust / WebAssembly | [Repository](https://github.com/fpbrault/cosmo-pd) |
| CZ101Studio | CZ-101 | JUCE / MAME | [Repository](https://github.com/walterbsbbr/CZ101Studio) |
| VL1 Emulator | VL-1 | VL-Tone emulation | [Repository](https://github.com/linuxmao-org/VL1-emulator) |
| KoniSynth | VL-1 and others | C++ multi-engine synthesizer | [Repository](https://github.com/k0n1m4k1/KoniSynth) |
| VZ Editor | VZ series | WebAssembly synthesis | [Repository](https://github.com/riban-bw/vz-editor) |
| vVZ | VZ series | Reaktor instrument | [Repository](https://github.com/matthias-wolff/Casio-VZ-virtual-instrument) |
| Vintage Emulator Studio | CZ and others | JUCE / MAME | [Repository](https://github.com/antoniograzioli/VintageEmulatorStudio) |
| MAME | CZ, SK, FZ, HT, RZ | Hardware emulation | [Repository](https://github.com/mamedev/mame/tree/master/src/mame/casio) |
| PD Hybrid Synth | CZ-inspired | Hybrid phase-distortion DSP | [Repository](https://github.com/ChuckFleming/pd-hybrid-synth) |

### 1.1 pdsynth

Repository:
https://github.com/keithadler/pdsynth

Casio family: CZ

Features:
- Phase-distortion synthesis
- CZ-style waveforms
- DCW control
- Multi-stage envelopes
- Two synthesis lines
- Plugin and standalone targets

Useful for:
- Understanding Casio CZ synthesis
- Implementing phase distortion in C++
- Developing sample-free instruments

### 1.2 Cosmo PD-101

Repository:
https://github.com/fpbrault/cosmo-pd

Casio model: CZ-101

Technology:
- Rust
- WebAssembly
- Phase-distortion DSP

Useful for:
- Browser-based synthesizers
- WebAssembly instrument development
- Rust DSP implementations
- VIBE FM integration research

### 1.3 CZ101Studio

Repository:
https://github.com/walterbsbbr/CZ101Studio

Casio model: CZ-101

Technology:
- C++
- JUCE
- MAME

Notes:
- Uses hardware emulation.
- Original ROM files may be required.
- Hardware emulation completeness must be checked.

### 1.4 VL1 Emulator

Repository:
https://github.com/linuxmao-org/VL1-emulator

Casio model: VL-1

Features:
- VL-Tone instrument emulation
- Digital tone generation
- Legacy instrument behaviour

Useful for:
- Compact instrument emulation
- C++ DSP research
- Recreating early digital keyboards

### 1.5 KoniSynth

Repository:
https://github.com/k0n1m4k1/KoniSynth

Casio model: VL-1

Technology:
- C++
- Multiple synthesis engines

Useful for:
- Multi-instrument architectures
- Legacy sound generation
- Plugin integration

### 1.6 VZ Editor

Repository:
https://github.com/riban-bw/vz-editor

Casio family: VZ

Technology:
- WebAssembly
- Browser-based synthesis
- MIDI
- SysEx

Features:
- VZ patch editing
- Audio synthesis
- MIDI integration

Useful for:
- Interactive phase-distortion synthesis
- WebAssembly DSP
- VIBE FM instrument development

### 1.7 vVZ

Repository:
https://github.com/matthias-wolff/Casio-VZ-virtual-instrument

Casio family: VZ

Technology:
- Native Instruments Reaktor

Notes:
- Virtual VZ-style instrument
- Requires Reaktor
- Not a standalone DSP library

### 1.8 Vintage Emulator Studio

Repository:
https://github.com/antoniograzioli/VintageEmulatorStudio

Technology:
- JUCE
- MAME

Purpose:
- Integrating vintage hardware emulation
  into modern audio applications

Useful for:
- Plugin hosting
- MAME integration
- Legacy instrument preservation

### 1.9 MAME

Repository:
https://github.com/mamedev/mame

Casio source directory:
https://github.com/mamedev/mame/tree/master/src/mame/casio

Instrument families:
- CZ
- SK
- FZ
- HT
- RZ
- CT

Notes:
- Includes hardware-oriented emulation drivers.
- Some drivers are incomplete.
- ROM files may be required.
- Licensing must be reviewed before reuse.

### 1.10 PD Hybrid Synth

Repository:
https://github.com/ChuckFleming/pd-hybrid-synth

Technology:
- C++
- Phase-distortion DSP

Features:
- CZ-inspired synthesis
- Hybrid synthesis architecture
- Digital oscillator processing

Note:
This is a Casio-inspired synthesizer,
not a complete hardware clone.

---

## 2. Sample-Based Casio Recreations

| Project | Casio Models | Description | GitHub |
|---------|--------------|-------------|--------|
| MK-1 | SK-1 inspired | Browser sampling synthesizer | [Repository](https://github.com/ericrosenbaum/MK-1) |
| Pesto's MIDI Casio | MT-40, Rapman, SA-10, SK-1 | Sample-based instrument | [Repository](https://github.com/tnpestana/casio-samples-synth) |
| TnpCasioSamplesMIDIKeyboard | MT-40 and others | Casio sample keyboard project | [Repository](https://github.com/tnpestana/TnpCasioSamplesMIDIKeyboard) |

### MK-1

Repository:
https://github.com/ericrosenbaum/MK-1

Description:
- SK-1-inspired sampling synthesizer
- Browser-based instrument
- Sample recording and playback concepts

### Pesto's MIDI Casio

Repository:
https://github.com/tnpestana/casio-samples-synth

Models:
- MT-40
- Rapman
- SA-10
- SK-1

Description:
- Sample-based recreation
- MIDI-controlled Casio sounds

### TnpCasioSamplesMIDIKeyboard

Repository:
https://github.com/tnpestana/TnpCasioSamplesMIDIKeyboard

Description:
- Sample-based Casio keyboard recreation
- Contains instrument-specific sample resources

Note:
May overlap with Pesto's MIDI Casio.

---

## 3. Casio Patch Editors and Librarians

These projects are not necessarily complete synthesizer emulators.

| Project | Model | Purpose | GitHub |
|---------|-------|---------|--------|
| CZ Web Librarian | CZ | Patch editing and audio preview | [Repository](https://github.com/Interspock/CZ_web_librarian) |
| CZ-101 Studio | CZ | SysEx librarian | [Repository](https://github.com/ascardoso/casio-cz1-studio) |
| CZ-1 Mini Editor | CZ | Patch generation and SysEx | [Repository](https://github.com/nickcapron/cz-1-mini-editor) |

### CZ Web Librarian

Repository:
https://github.com/Interspock/CZ_web_librarian

Features:
- Browser-based patch editing
- CZ parameter management
- Experimental audio preview

### CZ-101 Studio

Repository:
https://github.com/ascardoso/casio-cz1-studio

Features:
- Patch librarian
- SysEx editing
- CZ patch management

### CZ-1 Mini Editor

Repository:
https://github.com/nickcapron/cz-1-mini-editor

Features:
- Patch generation
- Parameter editing
- SysEx support

---

## 4. Casio Sampler Utilities

| Project | Model | Purpose | GitHub |
|---------|-------|---------|--------|
| fizzle | FZ series | Sample and disk conversion | [Repository](https://github.com/philipcunningham/fizzle) |
| fz1 | FZ-1 | Sample and disk utilities | [Repository](https://github.com/jacobvosmaer/fz1) |
| Casio-FZ-1 | FZ series | Hardware and sample transfer | [Repository](https://github.com/Deftaudio/Casio-FZ-1) |
| Casio-Sk1-Rosetta-OS | SK-1 | ROM and sample experimentation | [Repository](https://github.com/yuyoi/Casio-Sk1-Rosetta-OS) |

### fizzle

Repository:
https://github.com/philipcunningham/fizzle

Purpose:
- FZ sample conversion
- Disk-image handling
- Sample format interoperability

### fz1

Repository:
https://github.com/jacobvosmaer/fz1

Purpose:
- FZ-1 sample utilities
- Disk-image processing

### Casio-FZ-1

Repository:
https://github.com/Deftaudio/Casio-FZ-1

Purpose:
- FZ hardware research
- Sample-transfer utilities

### Casio-Sk1-Rosetta-OS

Repository:
https://github.com/yuyoi/Casio-Sk1-Rosetta-OS

Purpose:
- SK-1 ROM experimentation
- Custom sample research

---

## 5. Additional Project: Blackbox Synth

Repository:
https://github.com/virtuawise/blackbox-synth

Casio models:
- CZ-101
- CZ-1000

Features:
- CZ phase-distortion synthesis
- Sound-chip-oriented emulation
- VST3 and CLAP plugin formats

Important:

The examined repository contains documentation
and a macOS plugin binary.

Public DSP source code was not established.

Therefore, Blackbox Synth should NOT be classified
as verified open source.

---

## 6. Recommended Projects for VIBE FM

### Priority 1: VZ Editor

Repository:
https://github.com/riban-bw/vz-editor

Reasons:
- Existing WebAssembly synthesis engine
- Browser audio integration
- VZ synthesis implementation
- MIDI and SysEx support

### Priority 2: Cosmo PD-101

Repository:
https://github.com/fpbrault/cosmo-pd

Reasons:
- Rust DSP implementation
- WebAssembly support
- CZ-style phase distortion

### Priority 3: pdsynth

Repository:
https://github.com/keithadler/pdsynth

Reasons:
- C++ synthesis engine
- CZ waveform generation
- DCW implementation
- Envelope implementation

### Priority 4: MAME

Repository:
https://github.com/mamedev/mame

Reasons:
- Hardware-oriented emulation
- Multiple Casio instrument families
- Reference for original instrument behaviour

Considerations:
- ROM requirements
- Licensing
- Incomplete drivers

### Priority 5: VL1 Emulator

Repository:
https://github.com/linuxmao-org/VL1-emulator

Reasons:
- Compact vintage instrument
- Relatively small synthesis architecture
- Candidate for WebAssembly adaptation

---

## 7. Important Considerations

Before integrating any repository:

1. Verify that DSP source code is publicly available.
2. Check the project's software licence.
3. Confirm that the project builds successfully.
4. Identify external dependencies.
5. Determine whether ROM files are required.
6. Check whether synthesis is algorithmic or sample-based.
7. Evaluate portability to C, C++ or WebAssembly.
8. Check the current maintenance status.

A GitHub repository does not automatically mean
that the underlying synthesizer implementation
is open source.

---

## 8. Conclusion

The most promising Casio emulation projects for
sample-free synthesis development are:

1. pdsynth
2. Cosmo PD-101
3. VZ Editor
4. VL1 Emulator
5. KoniSynth
6. MAME

For VIBE FM, the most relevant projects are
VZ Editor and Cosmo PD-101 because they already
demonstrate WebAssembly-based synthesis.

MAME provides an additional reference for
hardware behaviour.

This document is a research inventory rather than
an independently build-tested or licence-audited
catalogue.
