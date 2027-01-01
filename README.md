# IsoHarbor support

Inspect a multichannel WAV on your iPhone or iPad. Listen to one microphone at a time, then write verified mono files for handoff. Processing takes place on your device. Requires iOS or iPadOS 18 or later.

[Get help](https://github.com/zhlicen/isoharbor-support/issues/new) · [Privacy policy](PRIVACY.md)

## Practice without a recorder

1. Choose **Try a sound check**. The practice take contains four tracks of generated test noise and silence. It uses the same file parser and exporter as a recording from Files.
2. Tap **Door mic**. Its peak is around +4.9 dBFS. A floating-point recording can store this value. It does not tell you whether an earlier stage clipped. Set a low listening volume before pressing **Listen**. The app attenuates hot previews and never changes the exported samples.
3. Return to the list. **Spare** contains only zeros, so it starts unchecked. The other three tracks are selected.
4. Choose **Review export** and **Split & verify**. With the defaults, the folder contains ISO-01.wav, ISO-02.wav, ISO-03.wav and Channels.csv. Loud float exports can distort when played directly. Lower the gain in a float-capable editor before monitoring or converting them.

## Bring your own take

Open **Files** and make sure the entire recording is available. Attach a drive if needed. In IsoHarbor, tap **Open WAV in Files** and choose one file. Keep it connected until verification finishes. Allow free local space for the selected tracks.

- Supported inputs are little-endian RIFF WAV and common RF64 with a ds64 header, a single data chunk and 1–32 interleaved channels. Use 16, 24 or 32-bit integer PCM or 32-bit IEEE float at 8–192 kHz. Each output must fit in a standard RIFF WAV under 4 GB. Compressed audio, WAVE64, split data chunks, mixed-down speaker separation and packed nonstandard formats are outside this workflow.
- Each waveform is scaled to its own largest magnitude. Compare numeric sample peaks for level differences. This is not a true-peak or perceived loudness meter. Orange bars indicate float samples beyond full scale. Gray silent tracks can still be selected.
- Tap a waveform. Drag the slider to move the cursor, then choose **Listen** for up to six seconds of isolated audio. **To peak** returns to the largest sample. Preview uses a short 16-bit monitor copy with edge fades. It does not affect exported audio. Preview support depends on the system audio route.
- When available, standard iXML track names are matched by INTERLEAVE_INDEX. Missing, conflicting or unsupported names fall back to the channel number. Tap the name in the solo view to edit it for this session.
- **Use track names** adds cleaned labels to file names. A channel number always distinguishes same-name tracks. **Keep BWF start sample** carries the 64-bit time reference in a new minimal bext chunk when present. This does not preserve frame rate, the original metadata block or other production metadata. Keep the original recording.
- **Split & verify** reads the audio again, writes mono tracks, and compares every resulting sample with the original. The CSV lists channel numbers, output names, format, frame count, sample peak, zero-based peak frame, over-range count and optional start sample.

## Find the results

Open Files → On My iPhone or On My iPad → IsoHarbor. Each export uses a new folder. Share individual files or the entire set from the receipt. The exported folder stays in Documents until you delete it. To keep a copy after removing the app, save it to another location first.

## Troubleshooting

For an incomplete file, copy the take from the original card again. For a changed source, reopen and rescan it. If storage is low, export fewer channels or free space. Keep the app in front during the job. If track labels look wrong, use channel numbers and verify by ear.

For support, [open an issue](https://github.com/zhlicen/isoharbor-support/issues/new) with the app and iOS versions, channel count, bit depth and steps using the practice take. GitHub requires an account. Issues are public. Do not post actual recordings, names, client information, private links or confidential metadata.
