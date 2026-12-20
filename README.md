# Data underlying the publication "Exploring the Brain Activity Related to Missing Penalty Kicks: An fNIRS Study"

## What this dataset is

BIDS (derivative) fNIRS dataset: Data underlying the publication "Exploring the Brain Activity Related to Missing Penalty Kicks: An fNIRS Study". This deposit contains 22 participant(s); 65 SNIRF recording(s); task(s): penaltykick. Source record: https://data.4tu.nl/articles/dataset/Data_underlying_the_publication_Exploring_the_Brain_Activity_Related_to_Missing_Penalty_Kicks_An_fNIRS_Study_/14453556/1.
[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.3389%2Ffcomp.2021.661466-blue)](https://doi.org/10.3389/fcomp.2021.661466)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.
## Dataset type: derivative
- dataset_description.json says DatasetType "derivative" because the release holds oxygenated haemoglobin (HbO) and deoxygenated haemoglobin (HbR) concentration changes, not measured light intensities. The values are those of the release, unchanged.

## Citation and contact

Thammasan, Nattapong, Poel, Mannes. "Data underlying the publication "Exploring the Brain Activity Related to Missing Penalty Kicks: An fNIRS Study"". https://data.4tu.nl/articles/dataset/Data_underlying_the_publication_Exploring_the_Brain_Activity_Related_to_Missing_Penalty_Kicks_An_fNIRS_Study_/14453556/1. This deposit is a BIDS-NIRS derivative conversion of that release.

## Source

- Repository: 4tu (figshare:14453556)
- Dataset DOI: https://doi.org/10.4121/14453556.v1
- URL: https://data.4tu.nl/articles/dataset/Data_underlying_the_publication_Exploring_the_Brain_Activity_Related_to_Missing_Penalty_Kicks_An_fNIRS_Study_/14453556/1
- Creators (repository metadata): Thammasan, Nattapong; Poel, Mannes
- Publication year: 2021
- Licence stated by the source: CC0-1.0
- Associated paper: doi:10.3389/fcomp.2021.661466 (Exploring the Brain Activity Related to Missing Penalty Kicks: An fNIRS Study) [repository metadata (unknown)]


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC0-1.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The experiment has been approved by the ethics committee of the EEMCS faculty of the University of Twente (reference number: RP 2020-118).


## At a glance

- 22 participant(s); 0 session subdirectories; 65 SNIRF recording(s); 36 channels per recording (18 transmitter-receiver source-detector pairs x 2 hemoglobin chromophores, HbO and HbR); task(s): penaltykick; device (sidecar): Artinis Brite 24; sampling 10.0 Hz (conversion preserves the released HbO/HbR values; details in Conversion below).

## Directory layout

Files on disk in this copy (checked with `ls` and `find`; no other files are included):

```
README.md
CHANGES
LICENSE
dataset_description.json
participants.tsv
participants.json
task-penaltykick_events.json
.bidsignore
.gitattributes
.gitignore
sub-01/ ... sub-22/
  nirs/
    sub-XX_coordsystem.json
    sub-XX_optodes.tsv
    sub-XX_task-penaltykick_run-N_nirs.snirf
    sub-XX_task-penaltykick_run-N_nirs.json
    sub-XX_task-penaltykick_run-N_channels.tsv
    sub-XX_task-penaltykick_run-N_events.tsv
derivatives/neuralreport/
  README.md
  dataset_description.json
  summary.json
  report.html
.nemar/metadata.json          NEMAR platform metadata (listed in .bidsignore)
.github/workflows/            NEMAR CI workflows (bids-validation.yml, pr-merge.yml, version-check.yml)
```

- There are no session subdirectories and no `*_scans.tsv` files.
- 65 runs in total: 22 subjects with runs 1 to 3, except `sub-12`, which has runs 2 and 3 only.
- Every run has one `_nirs.snirf`, one `_nirs.json`, one `_channels.tsv` and one `_events.tsv`. Every subject has one `_coordsystem.json` and one `_optodes.tsv`; none of the optode files holds positions.
- There is no `sourcedata/` and no `code/` directory in this copy.

## Contents of this copy

- Recordings converted: 65 of 65 selected (table files in the release); subjects: 22; total duration: 8.175 h.
- fNIRS recording files found by the census, by format: {'table': 65}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'xlsx': 3}. They stay available from the source repository.
- PerformanceData.xlsx (per-penalty outcome, placement, anxiety report and per-round sport anxiety scale scores) and MetaData.xlsx are not converted; they remain available from the source. Column 1 (sample number) is not converted as a signal; time = row index / 10 Hz. P12_R1.csv is not converted: its HbO/HbR values are about 1e4 uM across most channels (median absolute values in the first 60 s: HbO 12079.67 uM, HbR 10558.01 uM), failing the unit-aware plausibility load check despite the unit being stated by the README; no rescaling is applied to make this recording pass.
- Tasks (BIDS task labels): penaltykick.
- Device (census): Artinis Brite 24.
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBR': 1170, 'NIRSCWHBO': 1170}. channels.tsv units are n/a unless the SNIRF file states a dataUnit or the Data provenance section below gives the unit.

## Participants

- participants.tsv lists the 22 converted subjects. Columns sex, soccer_experience come from the source participants.tsv or the recording file headers (22 subjects).
- sex (M/F) and soccer_experience (Exp = experienced, Non-Exp = inexperienced soccer player) are copied from PerformanceData.xlsx (sheet Performance, legend: 'Indicates whether the players was experienced (exp) or inexperienced (non-exp)').
- The per-penalty outcomes and the sport anxiety scale scores per round (PerformanceData.xlsx) are not converted; they remain available from the source.

## Conversion

- signal tables were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR; BIDS types NIRSCWHBO/NIRSCWHBR); values are unchanged. Source/detector indices of each column are the transmitter/receiver pairs stated by the release; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- OxySoft data exported to csv by the depositors (one file per participant and round, PXX_RYY.csv): a header row with the column numbers 1..38, then one row per sample at 10 Hz; column 1 sample number, columns 2-37 HHb/O2Hb of 18 transmitter-receiver channels (MetaData.xlsx legend), column 38 event marker text. The release holds two files named MetaData.xlsx; the 11713-byte version (used here) equals the 10278-byte one plus an 'Event Labels' block.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- Notes from the readers: probe wavelengths [760.0, 850.0] nm (hemoglobin-only source file) from the device specification, not the dataset (https://alivelearn.net/wp-content/uploads/2020/04/Brite-Leaflet-1.pdf (Artinis Brite Leaflet rev. 1902)); source/detector of each column as stated by the release (MetaData.xlsx legend 'Rx<n> - Tx<m>' per column (transmitter = source, receiver = detector); channel k of the article = the k-th Rx-Tx pair in column order (README column-to-channel list)); time = sample index / 10 Hz (MetaData.xlsx 'Data file sample rate 10 Hz' and 'Export sample rate 10 Hz'; README 'at a sampling rate of 10 Hz').

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Wavelengths (nm) | 760, 850 | https://alivelearn.net/wp-content/uploads/2020/04/Brite-Leaflet-1.pdf (Artinis Brite Leaflet rev. 1902) | LIGHT SOURCE 10 or 11 light emitting diodes, each with 2 wavelengths ... WAVELENGTHS Standard nominal 760 and 850 nm, others possible | device-spec |
| Hemoglobin unit | uM | README.txt (Data specific information) | fNIR signals are measured as haemodynamic responses in micromol (µMol). | stated |
| Device | Artinis Brite 24 (OxySoft), template Brite24 4x4+2ref | README.txt (Methodology) and MetaData.xlsx | Artinis Brite 24 was used to record oxygenated hemoglobin (O2Hb) and deoxygenated hemoglobin (HHb) in each channel at a sampling rate of 10 Hz. ... Optode-template Brite24 4x4+2ref | stated |
| Sampling frequency (Hz) | 10.0 | MetaData.xlsx | Data file sample rate 10 Hz ... Export sample rate 10 Hz | stated |
| Channel kinds | HbR (even columns 2-36) and HbO (odd columns 3-37) of 18 channels | MetaData.xlsx legend | 2 Rx1 - Tx1 HHb; 3 Rx1 - Tx1 O2Hb; ... 36 Rx5 - Tx6 HHb; 37 Rx5 - Tx6 O2Hb; 38 (Event) | stated |
| Channel layout | 18 transmitter-receiver pairs as listed in MetaData.xlsx (source = Tx, detect... | MetaData.xlsx legend; README column-to-channel list | Rxn - Txm HHb refers to the pair of receiver "n" and transmitter "m". | stated |
| Path length | sd_distance_mm=[30, 30, 30, 30, 10]; dpf=6.0 | MetaData.xlsx | Optode distance (mm) 30 30 30 30 10 ... DPF 6 6 6 6 6 | stated |

- Flag: Wavelengths (nm) not stated by the release or its paper; the value comes from the device specification, a software convention or a test on the data (see Confidence), not from the dataset.
- Wavelengths (nm): MetaData.xlsx 'Light source wavelengths' lists the actual values of the 20 light sources of device 1: 755-758 nm and 841-855 nm (Tx 1 756, Tx 2 853, ..., Tx 16 841, ..., Tx 20 853 nm). The files hold HbO/HbR only.

## Known issues

- The first data row of almost every file (sample number 0) holds values far outside the rest of the recording (e.g. 69.5 to 386.8 in P1_R1 where the following samples stay within -27 to 153); it is kept as released (P19_R1 is the exception, its first two rows are equal).
- Channels 4 (Rx2-Tx2) and 11 (Rx6-Tx7) are nearly constant in the files; the article removed them 'due to their ultra-low fNIRS activities possibly caused by bad optode connections'. They are kept as released.
- P12_R1 and P17_R1/R2/R3 hold values up to about 3e4 in most channels (the other files stay within about +-700). P12_R1 is excluded (unit-aware load check fails); P17 runs are kept as released (median absolute values in first 60 s remain below the load threshold).
- P5_R1: after sample number 3718 the sample number restarts at 3709 for the last 8 rows (values differ from the earlier rows with those numbers); the rows are kept in file order and time = row index / 10 Hz.
- The article analysed 21 participants (one excluded); all 22 released participants are converted.

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.

## Events

- 1109 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- events.tsv rows come from the marker column (column 38) of each file, onset at the marker sample, duration n/a. MetaData.xlsx 'Event Labels': R1 = Resting, Pn = Preparation n, Gn = Executing penalty kick n, Sn = Stop n (n = kick 1..5; the recommendation is to use G1..G5 as the kick time point signalled by the whistle). D1 (65 files; onset 25.3 to 54.7 s after R1; 56 of 65 between 30.2 and 31.9 s) and D2 (once, P7_R1) are not described by the release. Two files hold a sixth kick (P6/G6 in P1_R3 and P3_R3), and in P7_R1 the codes are shifted (D2 where G1 is expected, G1..G4 after P2..P5).

## Source data, code and quality checks

- No `sourcedata/` or `code/` directory is included in this copy. The original 4TU files are not redeposited here; they remain at the source DOI above.
- `derivatives/neuralreport/` holds the NeuralReport quality-control output for this copy (generated 2026-12-16): `README.md`, `dataset_description.json`, `summary.json` and `report.html`. Recorded result: QC status PASSED; tier light; 22 subjects; 65 of 65 recordings loaded; 8.1755 recording hours; sampling 10.0 Hz; 36 channels in every recording; bad channel fraction 0.109; no corrupt, all-NaN or flatline recordings.
- In that run the stimulus extractor was unavailable (the optional `spacy` package was not installed), so the check fell back to metadata and timeline QC. Its verdict is `no_signal_check`: it is not an analysis of the fNIRS signals.


## Paper and verification

- Paper: Max W. J. Slutter (first author) (2021). Exploring the Brain Activity Related to Missing Penalty Kicks: An fNIRS Study. Frontiers in Computer Science. https://doi.org/10.3389/fcomp.2021.661466
- Association with this dataset: confirmed (data statement: 4TU.ResearchData record 'Data underlying the publication ...' of this paper / deposit ReferencesAndLinks 4TU 10.4121/14453556.v1 and https://doi [...]; N: 22 participants (fNIRS of one discarded; 21 analysed) / deposit 22 sub-* folders (sex, soccer_experience), 65 recordings; task: penalty kicks in three rounds (no goalkeeper, amiable, competitive) / deposit TaskName penaltykick; device: Artinis Brite 24, 10 transmitters, 8 receivers, 4x4+2 template, 10 Hz / deposit 10 sources, 8 detectors, 18 pairs, 10 Hz (atlas Artinis Brite); authors: Slutter M. W. J., Thammasan N., Poel M. / deposit Authors: Thammasan, Nattapong; Poel, Mannes).
- Agrees (5): device.sampling_rate_hz (10); placement.n_sources (10); placement.n_detectors (8); placement.n_channels (18); participants.n (22).
- Filled in from the paper (3): Manufacturer = Artinis in *_nirs.json (65 files) (doi:10.3389/fcomp.2021.661466, page 4, paragraph 27); ManufacturersModelName = Brite 24 in *_nirs.json (65 files) (doi:10.3389/fcomp.2021.661466, page 4, paragraph 27); EthicsApprovals = The experiment has been approved by the ethics committee of the EEMCS faculty of the University of Twente (reference num [...] in dataset_description.json (doi:10.3389/fcomp.2021.661466, page 3, paragraph 20).
- Stated by the paper, not in the BIDS metadata of this deposit (documented in the source matching, not written into data or participant files) (7): placement.sd_distance_mm (<=30); placement.holder (Artinis standard '4x4+2' template (Brite 24)); placement.regions (motor cortex, right PFC, left PFC, left temporal cortex, left and right DLPFC); participants.age_mean (22.9); participants.age_sd (2); participants.age_unit (years); participants.population (adults).
- Disagrees (0): nothing.
- Ethics (paper): "The experiment has been approved by the ethics committee of the EEMCS faculty of the University of Twente (reference number: RP 2020-118)." (doi:10.3389/fcomp.2021.661466, page 3, paragraph 20); consent: "The patients/participants provided their written informed consent".
## SNIRF container notes
- HbO and HbR are in `/nirs/data1`, ordered by source-detector pair. No value was changed.
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 65 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
