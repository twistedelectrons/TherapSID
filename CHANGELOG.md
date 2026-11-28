# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

```text
                                                            IIIIIIIIII   VV          VV
                                                            IIIIIIIIII   VV          VV
                                            ...                 II       VV         VV
                                          ,xKX0xc.              II       VV         VV
                                        .dNMMWWNXd              II       VV        VV
                                       .xWMXd:''..              II        VV       VV
                                      .kWWO'                    II        VV      VV
             ........                ;0WWx.                     II         VV    VV
        .,ldk0KXNNNXK0xc,..       .;xNMNo.                      II         VV   VV
      ,dKWMMMMMMMMMMMMMMNX0xl:::lx0WMWO;                        II          VV VV
    .xNMMMMMMMMMMMMMMMMMMMMMMMMMMMMNk:.                         II          VV V
   :KMMMMMMMMMMMMMMMMMMMMMMMMMMW0dc'                            II           VVV
 .dNMMMMMMMMMMMMMMMMMMMMMMMMMMKc.                               II           VV
.kWMMMWWMMMMMMMMMWWWMMMMNXNMMX:                            IIIIIIIIII        V
dWMWOccKMXdckWMNx;,;xWMO,.;0Mk.                            IIIIIIIIII        V
KMMO. :NWl  oWNl    cNWl  .dM0,
XMMd  :NWd. lWXc    ,KM0:..;XW0,
kWMK; .:l:. .;c,     ,cl;.. '::'
.dNMXo'                              ..
  ,dKWXkl,.                    ..';::;.
    .,lxO0Okxolc::;;;;;;::ccllcccc;.
         ..,:clloodoollc::;,'..
```

## [4.0]

### Added
- Support for alternate waveform modes. These modes require a
  TESID chip; other chips will keep using normal SID waveforms:
  - NES-style triangle (`nS`): a stepped 2A03-inspired triangle voice in place
    of the SID triangle. Toggle with `ARP MODE + TRIANGLE`.
  - Sine saw alternate (`Sn`): swaps the SID saw for a smoother sine voice.
    Toggle with `ARP MODE + SAW`.
  - Big-square swarm (`BS`): turns SID pulse into a thicker moving square stack,
    with pulse width controlling the swarm width. Toggle with `ARP MODE + SQUARE`.
  - NES-style noise (`NN`): swaps SID noise for tighter clocked 15-bit NES noise.
    Toggle with `ARP MODE + NOISE`.
- Live SID model switching from the front panel. Hold `ARP MODE` and press
  `FILTER MODE` to cycle the active SID 1 emulation through three states:
  - `85`: 8580 model (Requires TESID or ARMSID).
  - `65`: 6581 model (Requires TESID or ARMSID).
  - `CB`: circuit-bent mode (TESID only).

- ARP MODE long-press shortcut: hold for about 2 seconds to turn ARP off and
  show `OF` without needing to release the button first.

### Fixed
- Fixed stuck notes after releasing the sustain pedal when duplicate CC64 pedal
  messages are received. Some Osmose keyboards may have experienced this due to
  an undebounced sustain-pedal output.

## [3.2]

### Added
- Extended the ASID tune knob to four octaves (−2 to +2), contributed by Rio Rattenrudel.

## [3.1] - 2025-04-30

### Fixed
- Minor bug fixes related to filter calibration.

## [3.0] - 2025-04-30

### Added
- Filter calibration for fine-tuning SID filter response across different chips and revisions.
- Updated manual documentation for filter calibration.

### Credits
- Big thanks to RIO for making filter calibration possible.

## [2.7] - 2025-04-30

### Added
- Many ASID mode features. See the updated manual for details.

## [2.6] - 2025-04-30

### Added
- New filter modes, thanks RIO:
  - LP+BP
  - BP+HP
  - LP+BP+HP

## [2.5] - 2025-04-30

### Added
- ARMSID/ARM2SID support:
  - improved timing
  - settings read/stored to EEPROM
  - external editor support
  - FM/OPL2 over ASID
- Turbo MIDI support for Elektron TM-1 MIDI interface.
- Extended ASID with multi-SID, multi-speed, and SID+FM support. Requires Turbo MIDI.
- Optional 3SID builds supporting 9 voices in synth mode and 3 SIDs in ASID mode.
- Web settings tool with ARMSID/ARM2SID support.

### Changed
- More even detuning in F3 and F4 fat modes.

### Fixed
- Fixed an issue where negative LFO modulation could overflow.

### Notes
- 3SID builds require ARM2SID and a hardware patch cable, and disable LFO CV 3.

## [2.4] - 2023-07-05

### Added
- Option to arpeggiate, or not arpeggiate, when one key is held.

### Fixed
- Fixed Up/Down ARP mode skipping notes.

## [2.3] - 2023-06-12

### Added
- ASID support with real-time remixing.

### Credits
- Thanks to Thomas Jansson for making ASID mode possible.
- Demo: https://www.youtube.com/watch?v=_iihu5dlu4M

## [2.2] - 2023-05-31

### Added
- Global settings reset by holding reset at startup.

### Changed
- Glide now works when playing voices individually.

## [2.1] - 2023-05-23

### Added
- LFO waveform LED pulses to the LFO beat.

### Fixed
- Fixed irregular LFO updates when set to noise. Noise now updates 4 times per LFO cycle.

## [2.0] - 2023-05-02

### Added
- Firmware rebuilt from the ground up and published on GitHub:
  https://github.com/twistedelectrons/TherapSID
- New voicing fat modes, including 6-voice mode.
- New ARP modes.
- Autochord.
- Bipolar LFO.
- Online settings tool.
- Filter routing saved per preset.

### Notes
- See the updated manual for full details:
  https://www.twistedelectrons.com/_files/ugd/b8c32b_04aeeae13fb043c6953856e71663aff5.pdf

## [1.9] - 2019-11-04

### Added
- LFO MIDI send can be activated/deactivated via CC or editor.
- ARP MIDI send can be activated/deactivated via CC or editor.

### Changed
- Optimized for VST editor.

### Fixed
- Fixed long MIDI delay if MIDI is received during startup.

## [1.8] - 2019-05-16

### Added
- Alternate `1.8B` build with LFO/ARP MIDI send disabled.
- Glide in paraphonic mode.
- Aftertouch controls LFO 2 depth.

### Changed
- Glide is now legato and is not applied to the first key.
- Voice 3 is twice as sensitive to pitch modulation for more extreme ring mods.
- Smoother pulse-width modulation via linear interpolation.

### Fixed
- Fixed weak filter resonance when oscillators routed to the filter are muted on 8580.
- Fixed random preset generator bug introduced in 1.6.

## [1.6] - 2018-11-06

### Added
- Extended lower note range.

### Fixed
- Fixed limited cutoff range on some devices with OS 1.5.

## [1.5] - 2018-04-25

### Added
- MIDI Program Change support for presets 1-99.

### Changed
- LFO envelope times adjusted to match SID internal envelope times.
- Improved LFO MIDI syncing.

## [1.4] - 2018-01-09

### Added
- Pitch bend with +/-2 semitone range.
- Individual voice playing when MIDI input is set to channel 1:
  - Channel 2 controls OSC1.
  - Channel 3 controls OSC2.
  - Channel 4 controls OSC3.
- LFO sync to MIDI clock.
- Per-voice filter enable/disable: hold filter mode and press a waveform.
- MIDI CC59 cutoff modulation. CC32 is not supported by Ableton Live.

### Fixed
- Fixed Voice 1 attack bug.

## [1.3] - 2017-08-22

### Added
- Fat mode is saved per preset.

### Changed
- Quieter filter mode changes.

### Fixed
- Fixed memory leak causing occasional freezing between presets.

## [1.2] - 2017-08-14

### Changed
- Improved preset scrolling to avoid occasional preset skipping.
- Potentiometer smoothing to prevent occasional knob jitter.

## [1.1] - 2017-06-21

### Changed
- Improved arpeggiator behavior.

### Fixed
- Fixed occasional crash during preset change while MIDI is being sent.
