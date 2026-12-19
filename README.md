[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001245-blue)](https://doi.org/10.82901/nemar.nm001245)

# Pharmacological Crossover BioSemi EEG with Behavioral Events and Baseline Pupil Summaries

## Upstream Citation

- **Upstream title**: Raw data (behavioral, eye-tracking, and EEG).
- **Upstream creators**: S.A. Nuiten, S. van Gaal
- **Pinned dataset release**: DOI `10.21942/uva.31297489.v1`, Version `1` (https://uvaauas.figshare.com/articles/dataset/Raw_data_behavioral_eye-tracking_and_EEG_/31297489/1)
- **Primary publication**: Nuiten, S. A. et al. (2026). *Communications Biology*. https://doi.org/10.1038/s42003-026-09776-8
- **BIDS conversion scope**: BrainVision `IEEE_FLOAT_32` conversion of the 252 continuous 512 Hz 72-channel BioSemi ActiveTwo EEG recordings (`28` participants x `3` sessions x `3` tasks, `74.93 h`), integrated trial-level behavioral events (`*_events.tsv`), and session-level pharmacology, cardiovascular vitals, and baseline bright/dark pupil summary metrics (`participants.tsv`, `*_sessions.tsv`); proprietary SR Research EyeLink raw eye-tracking binaries and standalone spreadsheets remain at `10.21942/uva.31297489.v1`.

## Overview

Continuous 512 Hz 72-channel BioSemi ActiveTwo electroencephalography (`64` scalp EEG electrodes + `2` earlobe reference electrodes `M1`/`M2` + `4` electrooculography channels `HL`/`HR`/`VU`/`VD` + `2` auxiliary electrocardiography inputs `ECD`/`ECU`) recorded across `252` runs (`74.93` hours total, `296320` BioSemi `Status` trigger events) from `28` healthy male volunteers (`aged 18–30` years) in a within-subject, randomized, double-blind, placebo-controlled pharmacological crossover study of catecholaminergic (`atomoxetine 40 mg`, `ATX`) and cholinergic (`donepezil 5 mg`, `DNP`) neuromodulation of perceptual sensitivity and strategic decision bias (Nuiten & van Gaal, 2026, UvA/AUAS Figshare v1 `10.21942/uva.31297489.v1`; Nuiten et al., 2026, *Communications Biology* `10.1038/s42003-026-09776-8`).

## Scope and Participant Reconciliation

All 28 healthy male participants with EEG recordings in Figshare v1 (sub-01 through sub-20, sub-22 through sub-27, sub-29, and sub-30) are present in this BIDS dataset; 2 of the 30 initially recruited participants (21 and 28, listed only in the randomization and baseline physiology tables) withdrew after the first experimental session and have no EEG, eye-tracking, or behavioral files in the upstream deposit, as documented in Nuiten et al. (2026).

Each of the `28` participants completed three chronological experimental sessions (`ses-01`, `ses-02`, `ses-03`, separated by `>= 7` days washout) and three tasks per session (`28 x 3 x 3 = 252` continuous recordings):
- `task-detectconservative`: Visual yes/no Gabor-in-dynamic-noise detection with aversive auditory punishment following false alarms.
- `task-detectliberal`: Visual yes/no Gabor-in-dynamic-noise detection with aversive auditory punishment following misses.
- `task-localizer`: Visual Gabor tilt discrimination (`+/-2 deg` CW/CCW vertical vs horizontal) and dynamic-noise catch localizer.

Upstream MNE FIFF recordings were converted to binary `IEEE_FLOAT_32` BrainVision format (`µV` physical units across all `72` analog channels, acquisition timestamps scrubbed) so automated privacy screening inspects every recording payload directly. Session-level pharmacological unblinding (`PLC`, `DNP`, `ATX`), three-timepoint cardiovascular vitals (`heart_rate`, `systolic_bp`, `diastolic_bp` at `t0` pre-pill, `t1` `+4 h` pre-task, and `t2` `+7 h` post-session), and pre-task bright/dark baseline pupil metrics were integrated into `participants.tsv` and `sub-*/sub-*_sessions.tsv`, and trial-level behavioral columns (`252/252` runs exact 1-to-1 stimulus-to-trial alignment) were merged into `*_events.tsv`. Proprietary SR Research EyeLink binary eye-tracking files and standalone spreadsheet tables were excluded during BIDS conversion so this repository contains strictly continuous electrophysiological BIDS recordings (`DatasetType = "raw"`).

## Acquisition Details

- **Hardware**: `BioSemi ActiveTwo` (`BioSemi B.V.`, Amsterdam, The Netherlands), `SamplingFrequency = 512 Hz`, `PowerLineFrequency = 50 Hz`, online `CMS/DRL` active common-mode feedback loop, DC-coupled (`0.0–104.0 Hz` hardware 5th-order sinc anti-aliasing response). `M1` and `M2` earlobe electrodes are retained un-referenced in the `66` `EEG` channels alongside `HL`, `HR`, `VU`, `VD` (`4` `EOG` channels) and `ECD`, `ECU` (`2` `ECG` channels).

## Observed Trigger Codes by Task

### `task-detectconservative`
- `Status 1` -> `S 1` (`n = 6`): not documented upstream
- `Status 2` -> `S 2` (`n = 4`): not documented upstream
- `Status 3` -> `S 3` (`n = 8`): not documented upstream
- `Status 8` -> `stim_present_ccw` (`n = 10349`): Stimulus onset: counter-clockwise Gabor patch + dynamic visual noise (documented as 'stim/present/CCW': 8 in Main.py, doi:10.21942/uva.31305955.v1)
- `Status 9` -> `stim_present_cw` (`n = 10321`): Stimulus onset: clockwise Gabor patch + dynamic visual noise (documented as 'stim/present/CW': 9 in Main.py, doi:10.21942/uva.31305955.v1)
- `Status 10` -> `stim_absent` (`n = 20709`): Stimulus onset: dynamic visual noise only, target absent (documented as 'stim/absent': 10 in Main.py, doi:10.21942/uva.31305955.v1)
- `Status 16` -> `S 16` (`n = 85`): not documented upstream
- `Status 17` -> `S 17` (`n = 22327`): not documented upstream
- `Status 18` -> `S 18` (`n = 23`): not documented upstream
- `Status 19` -> `S 19` (`n = 18653`): not documented upstream
- `Status 24` -> `S 24` (`n = 4`): not documented upstream
- `Status 28` -> `S 28` (`n = 1`): not documented upstream
- `Status 30` -> `S 30` (`n = 1`): not documented upstream
- `Status 32` -> `S 32` (`n = 3479`): not documented upstream
- `Status 33` -> `S 33` (`n = 270`): not documented upstream
- `Status 96` -> `S 96` (`n = 1`): not documented upstream
- `Status 100` -> `S 100` (`n = 26`): not documented upstream
- `Status 110` -> `S 110` (`n = 3`): not documented upstream
- `Status 126` -> `S 126` (`n = 304`): not documented upstream
- `Status 127` -> `S 127` (`n = 3`): not documented upstream
- `Status 254` -> `S 254` (`n = 1`): not documented upstream
- `Status 8192` -> `S 8192` (`n = 39`): not documented upstream
- `Status 12288` -> `S 12288` (`n = 3`): not documented upstream
- `Status 65536` -> `S 65536` (`n = 18`): not documented upstream

### `task-detectliberal`
- `Status 1` -> `S 1` (`n = 2`): not documented upstream
- `Status 3` -> `S 3` (`n = 2`): not documented upstream
- `Status 8` -> `stim_present_ccw` (`n = 10376`): Stimulus onset: counter-clockwise Gabor patch + dynamic visual noise (documented as 'stim/present/CCW': 8 in Main.py, doi:10.21942/uva.31305955.v1)
- `Status 9` -> `stim_present_cw` (`n = 10365`): Stimulus onset: clockwise Gabor patch + dynamic visual noise (documented as 'stim/present/CW': 9 in Main.py, doi:10.21942/uva.31305955.v1)
- `Status 10` -> `stim_absent` (`n = 20707`): Stimulus onset: dynamic visual noise only, target absent (documented as 'stim/absent': 10 in Main.py, doi:10.21942/uva.31305955.v1)
- `Status 16` -> `S 16` (`n = 73`): not documented upstream
- `Status 17` -> `S 17` (`n = 18917`): not documented upstream
- `Status 18` -> `S 18` (`n = 34`): not documented upstream
- `Status 19` -> `S 19` (`n = 22107`): not documented upstream
- `Status 30` -> `S 30` (`n = 2`): not documented upstream
- `Status 32` -> `S 32` (`n = 4228`): not documented upstream
- `Status 33` -> `S 33` (`n = 306`): not documented upstream
- `Status 63` -> `S 63` (`n = 1`): not documented upstream
- `Status 100` -> `S 100` (`n = 26`): not documented upstream
- `Status 108` -> `S 108` (`n = 1`): not documented upstream
- `Status 110` -> `S 110` (`n = 1`): not documented upstream
- `Status 126` -> `S 126` (`n = 160`): not documented upstream
- `Status 127` -> `S 127` (`n = 155`): not documented upstream
- `Status 255` -> `S 255` (`n = 1`): not documented upstream
- `Status 8192` -> `S 8192` (`n = 41`): not documented upstream
- `Status 12288` -> `S 12288` (`n = 705`): not documented upstream
- `Status 65536` -> `S 65536` (`n = 21`): not documented upstream

### `task-localizer`
- `Status 8` -> `stim_present_ccw_ver` (`n = 12291`): Stimulus onset: counter-clockwise vertical-tilted Gabor + dynamic visual noise (documented as 'stim/present/CCW/ver': 8 in Main.py, doi:10.21942/uva.31305955.v1)
- `Status 9` -> `stim_present_ccw_hor` (`n = 12274`): Stimulus onset: counter-clockwise horizontal-tilted Gabor + dynamic visual noise (documented as 'stim/present/CCW/hor': 9 in Main.py, doi:10.21942/uva.31305955.v1)
- `Status 10` -> `stim_present_cw_ver` (`n = 12109`): Stimulus onset: clockwise vertical-tilted Gabor + dynamic visual noise (documented as 'stim/present/CW/ver': 10 in Main.py, doi:10.21942/uva.31305955.v1)
- `Status 11` -> `stim_present_cw_hor` (`n = 12102`): Stimulus onset: clockwise horizontal-tilted Gabor + dynamic visual noise (documented as 'stim/present/CW/hor': 11 in Main.py, doi:10.21942/uva.31305955.v1)
- `Status 12` -> `stim_absent` (`n = 24349`): Stimulus onset: dynamic visual noise only catch trial (documented as 'stim/absent': 12 in Main.py, doi:10.21942/uva.31305955.v1)
- `Status 16` -> `S 16` (`n = 21388`): not documented upstream
- `Status 17` -> `S 17` (`n = 26605`): not documented upstream
- `Status 19` -> `S 19` (`n = 1`): not documented upstream
- `Status 27` -> `S 27` (`n = 1`): not documented upstream
- `Status 126` -> `S 126` (`n = 161`): not documented upstream
- `Status 127` -> `S 127` (`n = 169`): not documented upstream
- `Status 255` -> `S 255` (`n = 1`): not documented upstream

## Ethics and Source Provenance

- **Ethics Approval** (`10.1038/s42003-026-09776-8`, Methods — Participants): "This study was approved by the Medical Ethical Committee of the Amsterdam University Medical Center and the local ethics committee of the University of Amsterdam. All ethical regulations relevant to human research participants were followed." Written informed consent was obtained from all participants during the intake session prior to screening.
- **Source Dataset (version-pinned)**: https://uvaauas.figshare.com/articles/dataset/Raw_data_behavioral_eye-tracking_and_EEG_/31297489/1 (`10.21942/uva.31297489.v1`, `CC-BY-4.0`)
- **Companion Analysis Code**: https://doi.org/10.21942/uva.31305955.v1 (`Main.py` defines stimulus triggers `8–12`; all other BioSemi `Status` codes retain raw `S <code>` labels marked `not documented upstream`)
- **Primary Publication**: https://doi.org/10.1038/s42003-026-09776-8

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets) generated by `nemar-digest neural-report` (`NeuralReport`).

