[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001449-blue)](https://doi.org/10.82901/nemar.nm001449)

# GuttmannFlury2025 — Eye-BCI multimodal dataset: P300 Speller (5-letter) (re-hosted from Synapse, EEG converted to BDF)

## Overview
This BIDS `raw` electroencephalography (`EEG`) dataset contains the **1000 Hz `.bdf` scalp EEG subset** (**63** sessions/recordings across all **31** healthy adult participants, **13.73 hours** total header-measured duration, **69405** speller events) for the **five-letter P300 visual speller** paradigm from the Eye-BCI multimodal dataset (Guttmann-Flury, Sheng, & Zhu, 2025, *Scientific Data*).

- **Hardware, sampling rate & channels**: Neuroscan Quik-Cap 65-channel + SynAmps2 amplifier sampled at `1000 Hz`. Each recording has `67` channel rows: `64` EEG (`62` scalp electrodes + mastoid `M1`/`M2`), `1` EOG (`HEO`), `1` trigger (`Trig`), and `1` MISC `BDF Annotations` channel sampled at `16 Hz`; the sidecar counts are `EEGChannelCount: 64`, `EOGChannelCount: 1`, `TriggerChannelCount: 1`, and `MiscChannelCount: 1`. The right-mastoid `M1` is the only reference; `M2` is a recorded channel and was not used as a reference. The line frequency is `50 Hz`. Data are stored in 24-bit `.bdf` format (converted from the originating CC0 Neuroscan CSV waveforms on Synapse `10.7303/syn64005218`).

## Directory layout

```text
.
├── dataset_description.json
├── participants.tsv
├── participants.json
├── task-p300speller5l_events.json
├── README.md
├── CHANGES
├── LICENSE
├── .bidsignore
├── .gitattributes
├── .gitignore
├── sub-01/ .. sub-31/
│   └── ses-01/ (and, where present, ses-02/ and ses-03/)
│       └── eeg/
│           ├── *_channels.tsv
│           ├── *_eeg.json
│           ├── *_eeg.bdf
│           └── *_events.tsv
├── derivatives/
│   └── neuralreport/
│       ├── dataset_description.json
│       ├── summary.json
│       ├── README.md
│       └── report.html
└── .github/
    └── workflows/
        ├── bids-validation.yml
        ├── pr-merge.yml
        └── version-check.yml
```

There are 31 subject directories and 63 recording directories on disk. The session entries above are a compact representation of those real directories; no additional session or file paths are implied.

## Recording filters
All 63 BDF headers declare `HP:0.0Hz LP:500.0Hz N:50.0Hz` for the 66 signal channels, so the deposited signals carry a **50 Hz notch filter**. The same values are given in `SoftwareFilters` in every `*_eeg.json`. No filter was applied during the BIDS conversion.

The dataset is labelled `raw` because it is the continuous recording as released upstream: the Zenodo record describes only a CSV to BDF format conversion, and neither that record nor the paper describes re-referencing, artifact removal, resampling or epoching of the released EEG. Neither source mentions the notch filter, so it is not known whether it was set during acquisition or applied at export. Treat the signals as already notch-filtered at 50 Hz.

## Channel quality
No per-recording channel quality assessment was made, so `status` is `n/a` for every row of `*_channels.tsv`. It does not mean that a channel is good.

The paper lists **11 electrodes** "identified as either malfunctioning or exhibiting bridging": `PO3`, `F1`, `POz`, `Oz`, `F3`, `O2`, `P8`, `PO7`, `FC3`, `P7` and `P4`. It does not say which sessions or paradigms were affected, and it recommends "that any channel marked as defective in any session be excluded from the entire analysis". These 11 channels are kept in the BDF files and marked in the `status_description` column of all 63 `*_channels.tsv` files.

## Events
Each trial shows a target letter, a blank screen, a flashing sequence of 18 groups of six symbols (3 of the 18 contain the target), and a random break. There are 50 trials per recording.

| `trial_type` | Meaning | Count |
|---|---|---|
| `welcome` / `goodbye` | Opening and closing screens | 62 / 63 |
| `target_cue` | Target letter indicated | 3149 |
| `blank_screen` | Blank screen after the cue | 3149 |
| `sequence_start` | Start of the flashing sequence | 3150 |
| `flash_target` | Highlighted group contains the target | 9447 |
| `flash_nontarget` | Highlighted group does not contain the target | 47235 |
| `random_break` | Random-length rest | 3150 |

The columns `trial`, `target_symbol`, `word`, `sequence` and `flashed_symbols` come from the same upstream cue log. The unhighlighted intervals between flashes are not listed as events.

- **Do not use the annotations embedded in the BDF files as labels.** The Zenodo re-host wrote `fixation`, `left_hand`, `right_hand`, `event_3` to `event_40` and `rest` into the `BDF Annotations` channel. These names do not describe the speller task: `left_hand` and `right_hand` are simply trial codes 1 and 2, no hand movement or imagery took place, and the `fixation` and `rest` intervals do not match the logged screens. The BDF files keep them unchanged; use `*_events.tsv` instead. Software that reads BDF annotations (for example MNE-Python) will show them.
- **Trigger codes** (column `trigger_code`): the `Trig` code is the trial number, not an event type, normally sent at the target cue and at the sequence start. The deposited channel has codes for trials 1 to 40 only; trials 41 to 50 are taken from the cue log.
- **Known gaps**: in `sub-08_ses-01` the log starts during trial 1, so that trial has no target cue or flashes. In `sub-03_ses-01` the `Trig` channel holds 41 codes instead of 80 (two for trial 1, one for each later trial up to 40); its cue log is complete. The upstream log gives the target letter but no word for trials 41 to 50, so `word` is `n/a` there.

## Upstream Source Citation & Rights
- **Upstream Zenodo title**: GuttmannFlury2025 — Eye-BCI multimodal dataset: P300 Speller (5-letter) (re-hosted from Synapse, EEG converted to BDF)
- **Upstream creators**: Guttmann-Flury, Eva, Sheng, Xinjun, Zhu, Xiangyang
- **Pinned dataset release**: DOI `10.5281/zenodo.18982867`, Version `1` (https://zenodo.org/records/18982867)
- **Originating Synapse repository**: DOI `10.7303/syn64005218` (`CC0-1.0` public domain dedication)
- **Primary publication**: Guttmann-Flury, E., Sheng, X., & Zhu, X. (2025). *Dataset combining EEG, eye-tracking, and high-speed video for ocular activity analysis across BCI paradigms*. Scientific Data, 12, 587. https://doi.org/10.1038/s41597-025-04861-9
- **License**: Creative Commons Zero v1.0 Universal (`CC0-1.0`, full text in `LICENSE`)

## What Was Converted vs. Omitted
- **Converted**: All **63** 1000 Hz `.bdf` EEG recordings (`67` channels per BDF) across all **31** participants (`sub-01` through `sub-31`, `ses-01`..`ses-03`, `task-p300speller5l`, `13.73 h`), `*_channels.tsv`, `*_eeg.json`, `*_events.tsv` (`69405` events rebuilt from the `Cues` column of the upstream `P3005L*_sync.csv` files and checked against the `Trig` channel), `task-p300speller5l_events.json`, `participants.tsv`, and 4-file regular-Git `derivatives/neuralreport/` QC summary. All 256-byte BDF headers were scrubbed to anonymized BIDS sentinels (`X X X X`, `Startdate X X X X`, `01.01.85`).
- **Omitted**: Identifiable high-speed (~500 fps) ocular video recordings (`*_phantom.avi`), video pupil XMLs, Tobii CSVs, Excel session sheets, and E-Prime logs (.avi (63 files), .csv (126 files, of which the 63 sync files were read to build `*_events.tsv`), .json (63 re-host annotation files), .txt (63 files), .xlsx (63 files), .xml (63 files)) plus outer `S01.zip`..`S31.zip` containers, which remain available at `10.5281/zenodo.18982867` (https://zenodo.org/records/18982867).

## Source
- **URL**: https://zenodo.org/records/18982867
- **DOI**: 10.5281/zenodo.18982867 (Version 1, upstream Zenodo record)
- The originating Synapse release is DOI 10.7303/syn64005218.

## Ethics Approval
Verbatim from Guttmann-Flury, Sheng, & Zhu (2025, `10.1038/s41597-025-04861-9` / `10.7303/syn64005218`):
> "This study was approved by the Institutional Review Board of Shanghai Jiao Tong University, Protocol No. (IRB HRP E2021216I), date of approval (March 4th, 2021) and enrolled 31 healthy volunteers (11 women, 20 men; mean age 29 ± 7), who provided written consent for anonymized data use."
