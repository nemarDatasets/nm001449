# NeuralReport Quality Control & Feasibility Report

Automated signal quality and feasibility summary for `GuttmannFlury2025 — Eye-BCI multimodal dataset: P300 Speller (5-letter) (re-hosted from Synapse, EEG converted to BDF)`.

- **QC Status**: PASSED
- **Modality**: EEG
- **Tier**: light
- **NeuralReport Mode**: metadata_timeline_qc
- **Subjects Analyzed**: 31
- **Recordings Loaded**: 63 / 63
- **Total Recording Duration**: 13.7256 hours
- **Sampling Frequencies (Hz)**: 1000.0
- **Channel Counts**: `66` signal channels per recording as read by MNE-Python (`64` EEG + `1` EOG + `1` TRIG). MNE-Python does not return the `BDF Annotations` channel as a signal, so `*_channels.tsv` and the BDF headers list `67` channels.
- **Flat or non-finite channels**: none found in short windows at the start, middle and end of each recording (`bad_channel_fraction` is 0.0 in `summary.json`). This is not a channel quality assessment: it does not detect noisy or bridged electrodes, and it does not count the 11 electrodes that the source paper lists as malfunctioning or bridging (see the main `README.md`).
- **Event count**: `n_events` in `summary.json` (7721) covers only the report's light tier, which reads the first 3 subjects: 7714 rows of `*_events.tsv` plus 7 recordings. The full dataset has 69405 events.
- **Signal check**: `report.html` shows the verdict "No signal check" because no evoked or decoding analysis was run; this report covers metadata, timelines and channels.
