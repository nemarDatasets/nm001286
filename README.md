# GuttmannFlury2025 — Eye-BCI multimodal dataset: Steady-State Visual Evoked Potentials (re-hosted from Synapse, EEG converted to BDF)

## What this dataset is

BIDS (raw) EEG dataset: GuttmannFlury2025 — Eye-BCI multimodal dataset: Steady-State Visual Evoked Potentials (re-hosted from Synapse, EEG converted to BDF). This deposit contains 31 participant(s); 3 session label(s); 63 EEG recording(s); task(s): ssvep. Source record: https://zenodo.org/records/21905748.
Re-hosted EEG multimodal data (Steady-State Visual Evoked Potentials) from Guttmann-Flury, Sheng & Zhu (2025), originally deposited on Synapse (DOI: 10.7303/syn64005218) under a CC0 public domain dedication. EEG data converted from Neuroscan CSV to BDF format for ~3x space reduction with negligible loss (max 0.006 μV error). Paper E. Guttmann-Flury, X. Sheng, and X. Zhu, “Dataset combining EEG, eye-tracking, and high-speed video for ocular activity analysis across BCI paradigms,” Scientific Data, 12, 587, 2025.DOI: 10.1038/s41597-025-04861-9 Paradigm: Steady-State Visual Evoked Potentials Classes4 classes: 8, 10, 12, 15 Hz flickering targetsTrials48 trials/session (4 freq x 4 blocks x 3 reps)Timing1 s cue + 5 s flickering + 1 s restDuration~7-8.5 min per recordingEventsTrig codes correspond to target frequency Participants 31 healthy subjects (20 male, 11 female) Age: 20–57 years (mean 28.3) 25 right-handed, 2 left-handed, 4 ambidextrous 1–3 sessions per subject (63 sessions total) Recording setup ParameterValueSystemNeuroscan Quik-Cap 65-ch + SynAmps2Channels62 EEG + 2 mastoid (M1/M2) + 1 EOG (HEO) + 1 STIM (Trig) = 66Sampling rate1000 HzReferenceRight mastoid (M1)Line frequency50

This BIDS dataset contains 63 recordings (63 BDF) from 31 participants (63 session recordings consolidated by subject ID), 8.1 h of data in total (measured from the file headers).


## Citation and contact

Guttmann-Flury, Eva, Sheng, Xinjun, Zhu, Xiangyang. "GuttmannFlury2025 — Eye-BCI multimodal dataset: Steady-State Visual Evoked Potentials (re-hosted from Synapse, EEG converted to BDF)". https://zenodo.org/records/21905748. This deposit packages that release into BIDS format.

## Source
Upstream record: GuttmannFlury2025 — Eye-BCI multimodal dataset: Steady-State Visual Evoked Potentials (re-hosted from Synapse, EEG converted to BDF), https://doi.org/10.5281/zenodo.21905748 (publication date 2026-08-12, CC0-1.0), retrieved 2026-12-06.
Associated publication: https://doi.org/10.1038/s41597-025-04861-9
Participant count: 31 healthy subjects (1-3 sessions each, 63 sessions total), matching the 31 subject directories (`sub-SSVEP01`..`sub-SSVEP31`) consolidated by participant ID and session.

## What was converted
- Every EEG/physiological recording in BDF format found in the upstream record, one BIDS recording per upstream file. Subject (and, where present, session and run) labels come from the upstream file and folder names; the task label is explained below.
- BDF recordings retain converted signal values without filtering, resampling, or channel removal; header date, patient, and recording fields are anonymised.
- The file names carry no task name; the task label `ssvep` was taken from the upstream record text (the upstream record title names the paradigm 'Steady-State Visual' ("...GuttmannFlury2025 — Eye-BCI multimodal dataset: Steady-State Visual Evoked Potentials (re-hosted from Synapse, EEG co..."); no file or folder name carries a task name).

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: everything in the 31 upstream archive(s) other than the recording files. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars with original recordings packaged into BIDS. Sidecar sampling frequency: 1000.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC0-1.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: This study was approved by the Institutional Review Board of Shanghai Jiao Tong University, Protocol No. (IRB HRP E2021216I), date of approval (March 4th, 2021) and enrolled 31 healthy volunteers (11 women, 20 men; mean age 29 ± 7), who provided written consent for anonymized data use.

## At a glance

- 31 participant(s); 3 session(s); 63 EEG recording(s); task(s): ssvep; device (sidecar): Neuroscan; sampling 1000.0 Hz (66 channels per recording: 62 EEG + 2 mastoid + 1 EOG + 1 STIM).

## File Organization

- `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`, `README.md`
- `sub-SSVEP01/`..`sub-SSVEP31/ses-*/eeg/`: 63 BDF recordings (`task-ssvep`, 66 channels, 1000 Hz) with BIDS sidecars
- `derivatives/neuralreport/`: NeuralReport QC outputs shipped with this release
