[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001286-blue)](https://doi.org/10.82901/nemar.nm001286)

# GuttmannFlury2025 — Eye-BCI multimodal dataset: Steady-State Visual Evoked Potentials (re-hosted from Synapse, EEG converted to BDF)

## What this dataset is

BIDS derivative EEG dataset (continuous recordings that were already 50 Hz notch-filtered in the source release): GuttmannFlury2025 — Eye-BCI multimodal dataset: Steady-State Visual Evoked Potentials (re-hosted from Synapse, EEG converted to BDF). This deposit contains 31 participants; 63 sessions; 63 EEG recordings; task(s): ssvep. Source record: https://zenodo.org/records/21905748.
Re-hosted EEG from the SSVEP paradigm of Guttmann-Flury, Sheng & Zhu (2025), https://doi.org/10.1038/s41597-025-04861-9, originally on Synapse (https://doi.org/10.7303/syn64005218). The Zenodo re-host converted the EEG from Neuroscan CSV to BDF.

Each recording has 40 trials, 10 for each of the 10, 11, 12 and 13 Hz targets. A trial is a cue period (about 2 s), a short break, the flicker period (about 4.5 s) and a random inter-trial interval. `events.tsv` was built from the cue log (`*_sync.csv`) of each upstream recording and aligned to the hardware trigger pulses on the `Trig` channel (one per trial at cue onset, value = trial number).

**Known defect in the signal files:** the annotations embedded in the BDF files come from the Zenodo re-host and are wrong (for example `left_hand`, `right_hand`, `event_3`). Do not use them; use `events.tsv`. The description on the Zenodo record also states 8/10/12/15 Hz and 48 trials, which does not match the cue logs or the paper.

Participants (as stated on the Zenodo record): 31 healthy volunteers (20 male, 11 female), 1 to 3 sessions each. `participants.tsv` lists subject labels only.

Recording: Neuroscan Quik-Cap with SynAmps2, 1000 Hz, 50 Hz line frequency, reference M1 (the paper describes it as the right mastoid). Channels: 62 scalp EEG, M1, M2, HEO (EOG) and Trig (66).

**66 or 67 channels:** every BDF header declares 67 signals. The 67th, `BDF Annotations`, is the text annotation track of the BDF+ format, not a recorded channel, so it is not listed in `channels.tsv` or counted in the 66. It holds the wrong annotations described above.

**50 Hz notch filter:** the signals are already notch-filtered at 50 Hz. This was measured, not read from metadata: in a 60 s segment of the Oz channel of each of the 63 files, power at 50 Hz is between 0.004 and 0.18 of the mean power at 45 and 55 Hz (median 0.009). The filter was present in the source release: this conversion did not filter the signals. The upstream record and the paper do not mention the filter, so it is not known whether it was applied by the amplifier during recording or in software afterwards. The BDF headers also contain the text `HP:0.0Hz LP:500.0Hz N:50.0Hz`, but this is not evidence of a filter, because common export software (MNE-Python) writes the `N:` value from the mains-frequency setting. The notch is recorded as `SoftwareFilters` in each `*_eeg.json` and in the `notch` column of each `*_channels.tsv`.

**Why this is labelled a derivative:** the filter cannot be shown to be part of the acquisition, so `DatasetType` is `derivative` and `GeneratedBy` lists the known processing steps. The paper calls the data its authors deposited on Synapse "raw EEG, eye-tracking, and high-speed video data", and the Zenodo record describes its own step as a CSV to BDF format conversion with a maximum error of 0.006 μV. The recordings are continuous, at the 1000 Hz acquisition rate, with all channels present, and neither source reports re-referencing, artifact removal or epoching. Users who need unfiltered data around 50 Hz should not use these files.

This BIDS dataset contains 63 recordings (63 BDF) from 31 participants (63 session recordings consolidated by subject ID), 8.1 h of data in total (measured from the file headers).


## Citation and contact

Guttmann-Flury, Eva, Sheng, Xinjun, Zhu, Xiangyang. "GuttmannFlury2025 — Eye-BCI multimodal dataset: Steady-State Visual Evoked Potentials (re-hosted from Synapse, EEG converted to BDF)". https://zenodo.org/records/21905748. This deposit packages that release into BIDS format.

## Source
Upstream record: GuttmannFlury2025 — Eye-BCI multimodal dataset: Steady-State Visual Evoked Potentials (re-hosted from Synapse, EEG converted to BDF), https://doi.org/10.5281/zenodo.21905748 (publication date 2026-08-12, CC0-1.0), retrieved 2026-12-06.
Associated publication: https://doi.org/10.1038/s41597-025-04861-9
Participant count: 31 healthy subjects (1-3 sessions each, 63 sessions total), matching the 31 subject directories (`sub-SSVEP01`..`sub-SSVEP31`) consolidated by participant ID and session.

## Overlap with related NEMAR datasets

The recordings of participants 1 to 11 (26 of the 63) are also in NEMAR dataset nm000310 as BIDS recordings: `sub-SSVEP01` to `sub-SSVEP11` are `sub-1` to `sub-11` there, and `ses-s01` to `ses-s03` are `ses-0` to `ses-2`. The `sourcedata/` folder of nm000310 also holds the original BDF files for all 63 sessions (the file for participant 20 is incomplete there), with eye-tracking, video and log files. Use this dataset for all 31 participants in BIDS form, use nm000310 for the other modalities, and do not pool the two as independent data. NEMAR datasets nm000136, nm000227, nm000235, nm000265 and nm001449 hold other tasks from the same 31 participants.

## What was converted
- Every EEG/physiological recording in BDF format found in the upstream record, one BIDS recording per upstream file. Subject (and, where present, session and run) labels come from the upstream file and folder names; the task label is explained below.
- BDF recordings retain converted signal values without further filtering, resampling, or channel removal (the 50 Hz notch described above was already present); header date, patient, and recording fields are anonymised.
- The `acq-bis` and `acq-tri` labels keep the `bis` and `tri` suffixes of the upstream file names; upstream does not explain them. Each such session has only that one SSVEP recording.
- The task label `ssvep` comes from the upstream record title and the paper's paradigm name.

## What was left out

This deposit holds the EEG recordings only. The upstream record is multimodal, and for each of the 63 recordings it also provides the files below, which are not included here:

- eye-tracking gaze data from the Tobii TX300 (`*_tobii.csv`)
- high-speed video of the eye (`*_phantom.avi`) and its annotation file (`*_phantom.xml`)
- E-Prime stimulus log (`*_eprime.txt`)
- trial annotations (`*_annotations.json`)
- cue and synchronisation log (`*_sync.csv`); its cue timing was used to build `events.tsv`, but the file itself is not included

One workbook per session (`*.xlsx`, 63 in total) is also left out. All of these files are available from the upstream Zenodo record. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `derivative`) with BIDS sidecars. Events were built from the upstream cue logs. Sidecar sampling frequency: 1000.0 Hz.

## Licence and ethics

- Licence recorded for this deposit: CC0-1.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: This study was approved by the Institutional Review Board of Shanghai Jiao Tong University, Protocol No. (IRB HRP E2021216I), date of approval (March 4th, 2021) and enrolled 31 healthy volunteers (11 women, 20 men; mean age 29 ± 7), who provided written consent for anonymized data use.

## At a glance

- 31 participants; 63 sessions; 63 EEG recordings; task(s): ssvep; device (sidecar): Neuroscan; sampling 1000.0 Hz (66 channels per recording: 62 scalp EEG + 2 mastoids [M1, M2] + 1 HEO [EOG] + 1 TRIG [Trig]; the BDF+ annotation track is not counted).

## File Organization

- `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`, `README.md`
- `sub-SSVEP01/`..`sub-SSVEP31/`: 31 participant directories, each containing one to three session directories (`ses-s01/`..`ses-s03/`), for 63 sessions total
- Each session directory contains one `*_scans.tsv` at its session root and an `eeg/` directory with one 66-channel, 1000 Hz BDF recording (`*_task-ssvep_eeg.bdf`, with `acq-bis` in 5 filenames and `acq-tri` in 1, `sub-SSVEP23` `ses-s02`), its `*_channels.tsv`, `*_eeg.json`, `*_events.tsv`, and `*_events.json` sidecars
- `derivatives/neuralreport/`: `README.md`, `summary.json`, `dataset_description.json`, and `report.html`
