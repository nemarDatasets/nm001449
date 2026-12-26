# GuttmannFlury2025 — Eye-BCI multimodal dataset: P300 Speller (5-letter) (re-hosted from Synapse, EEG converted to BDF)

## Overview
This BIDS `raw` electroencephalography (`EEG`) dataset contains the **1000 Hz `.bdf` scalp EEG subset** (**63** sessions/recordings across all **31** healthy adult participants, **13.73 hours** total header-measured duration, **15000** annotated stimulus/trigger events) for the **five-letter P300 visual speller** paradigm from the Eye-BCI multimodal dataset (Guttmann-Flury, Sheng, & Zhu, 2025, *Scientific Data*).

- **Hardware, sampling rate & channels**: Neuroscan Quik-Cap 65-channel + SynAmps2 amplifier sampled at `1000 Hz`. Each recording has `67` channel rows: `64` EEG (`62` scalp electrodes + mastoid `M1`/`M2`), `1` EOG (`HEO`), `1` trigger (`Trig`), and `1` MISC `BDF Annotations` channel sampled at `16 Hz`; the sidecar counts are `EEGChannelCount: 64`, `EOGChannelCount: 1`, `TriggerChannelCount: 1`, and `MiscChannelCount: 1`. The right-mastoid `M1` is the reference and the line frequency is `50 Hz`. Data are stored in 24-bit `.bdf` format (converted from the originating CC0 Neuroscan CSV waveforms on Synapse `10.7303/syn64005218`).

## Directory layout

```text
.
├── dataset_description.json
├── participants.tsv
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

## Upstream Source Citation & Rights
- **Upstream Zenodo title**: GuttmannFlury2025 — Eye-BCI multimodal dataset: P300 Speller (5-letter) (re-hosted from Synapse, EEG converted to BDF)
- **Upstream creators**: Guttmann-Flury, Eva, Sheng, Xinjun, Zhu, Xiangyang
- **Pinned dataset release**: DOI `10.5281/zenodo.18982867`, Version `1` (https://zenodo.org/records/18982867)
- **Originating Synapse repository**: DOI `10.7303/syn64005218` (`CC0-1.0` public domain dedication)
- **Primary publication**: Guttmann-Flury, E., Sheng, X., & Zhu, X. (2025). *Dataset combining EEG, eye-tracking, and high-speed video for ocular activity analysis across BCI paradigms*. Scientific Data, 12, 587. https://doi.org/10.1038/s41597-025-04861-9
- **License**: Creative Commons Zero v1.0 Universal (`CC0-1.0`, full text in `LICENSE`)

## What Was Converted vs. Omitted
- **Converted**: All **63** 1000 Hz `.bdf` EEG recordings (`67` channels per BDF) across all **31** participants (`sub-01` through `sub-31`, `ses-01`..`ses-03`, `task-p300speller5l`, `13.73 h`), `*_channels.tsv`, `*_eeg.json`, `*_events.tsv` (`15000` events extracted from the `Trig` channel and the BDF annotation channel), `task-p300speller5l_events.json`, `participants.tsv`, and 4-file regular-Git `derivatives/neuralreport/` QC summary. All 256-byte BDF headers were scrubbed to anonymized BIDS sentinels (`X X X X`, `Startdate X X X X`, `01.01.85`).
- **Omitted**: Identifiable high-speed (~500 fps) ocular video recordings (`*_phantom.avi`), video pupil XMLs, Tobii CSVs, Excel session sheets, and E-Prime logs (.avi (63 files), .csv (126 files), .txt (63 files), .xlsx (63 files), .xml (63 files)) plus outer `S01.zip`..`S31.zip` containers, which remain available at `10.5281/zenodo.18982867` (https://zenodo.org/records/18982867).

## Source
- **URL**: https://zenodo.org/records/18982867
- **DOI**: 10.5281/zenodo.18982867 (Version 1, upstream Zenodo record)
- The originating Synapse release is DOI 10.7303/syn64005218.

## Ethics Approval
Verbatim from Guttmann-Flury, Sheng, & Zhu (2025, `10.1038/s41597-025-04861-9` / `10.7303/syn64005218`):
> "This study was approved by the Institutional Review Board of Shanghai Jiao Tong University, Protocol No. (IRB HRP E2021216I), date of approval (March 4th, 2021) and enrolled 31 healthy volunteers (11 women, 20 men; mean age 29 ± 7), who provided written consent for anonymized data use."
