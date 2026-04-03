# midi-recorder

A browser-based two-track MIDI recorder for piano teachers.
Record right hand and left hand separately. **This is only midi, not audio.

## How to use

1. Connect your piano via USB
2. Open the tool in **Chrome** and allow MIDI access when prompted
3. Enter the song name and set your BPM, time signature, and count-in bars
4. Choose a **quantize grid** based on the student's level:
5. Record **Right Hand** first — the metronome counts you in
6. Record **Left Hand** — your right hand plays back so you can sync

## Requirements

- Google Chrome (Web MIDI is not supported in Safari or Firefox)
- A piano with USB MIDI output

## Notes

- Quantization snaps note attacks to the nearest grid value at export time —
  the original timing is preserved during recording
- Note durations (legato vs staccato) are preserved regardless of quantize setting
- Set quantize to **Off** if the piece has deliberately free or rubato timing
