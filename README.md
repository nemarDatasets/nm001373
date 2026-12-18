[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001373-blue)](https://doi.org/10.82901/nemar.nm001373)

# MOBILE EEG RECORDINGS OF MUSICAL (JAZZ) IMPROVISATION

## What this dataset is

BIDS (raw) EEG dataset: MOBILE EEG RECORDINGS OF MUSICAL (JAZZ) IMPROVISATION. This deposit contains 3 participant(s); 6 EEG recording(s); task(s): mobilemusicalimprovisation. Source record: https://osf.io/twevm/.
Description of the upstream record (as written by its authors; it describes the whole upstream record, not only the files in this release): The use of modern Mobile Brain-Body imaging techniques, combined with hyperscanning (simultaneous and synchronous recording of brain activity of multiple participants) has allowed researchers to explore a broad range of different types of social interactions from the neuroengineering perspective. In specific, this approach allows to study such type of interactions under an ecologically valid approach. Among them, the study of collaborative, improvised musical creation offers an interesting window to understand the dynamics of shared cognitive processes for a specific goal, and can provide insight on behaviors such as anticipation, competition/collaboration, as well as brain-to-brain communication. In this database, electroencephalography (EEG) data is provided from three male professional musicians who performed a collaborative, improvised jazz performance for three 15-minute trials, in front of a live-audience. In each trial, one single musician started performing for five minutes, when a second musician joined; and after five minutes of this two-musician improvisation, the third musician joined the improvisation. The order in which the joined the performance was different at each trial. The database contains EEG data from 64 electrodes (from each musician), four of them are electrooculography (EOG), impedance values before and after the complete performance, sound and video recordings from all performances, as well as annotations to synchronize sound/video and EEG data.

This BIDS-EEG dataset contains 6 recordings from 3 subject labels, 5.00 h of data in total (measured from the converted files).


## Citation and contact

Mauricio A Ramírez-Moreno, Jesus G Cruz-Garza, Andrew Paek, Akanksha Acharya, Jose L Contreras-Vidal, Justin Brantley, Anastasiya Evgenevna Kopteva. "MOBILE EEG RECORDINGS OF MUSICAL (JAZZ) IMPROVISATION". https://osf.io/twevm/. This deposit is a BIDS conversion of that release (arrays rewritten as BrainVision float32 or BDF; see What was converted).

## Source
Upstream record: MOBILE EEG RECORDINGS OF MUSICAL (JAZZ) IMPROVISATION, https://doi.org/10.17605/osf.io/twevm (CC0-1.0), retrieved 2026-12-09.
Participant count: the 3 subject labels come from the upstream file and folder names; no mapping of labels to participants was added or inferred.

## What was converted
- 6 upstream file(s) (6 .mat), each holding an EEGLAB EEG struct (fields data, srate, chanlocs, event), were read with scipy / h5py / numpy and written as BrainVision files (`.vhdr/.vmrk/.eeg`, IEEE float32); the first and the last 30 000 samples of every recording agree with the source to float32 precision (largest relative difference 4.6e-08). Sampling rate(s) in this release: 1000 Hz. Subject, session, task and run labels come from the upstream file and folder names.
- Basis of the sampling rate (6 recording(s)): EEG.srate of the file.
- Basis of the channel names (6 recording(s)): EEG.chanlocs.labels of the file.
- Basis of the unit (6 recording(s)): microvolts, the unit of the EEGLAB data structure (complete EEG struct).
- No filtering, resampling, re-referencing or rescaling was applied here beyond the value-preserving change of the unit to the one the writer stores. 
- 7143 event markers/labels stored in the source files are written to `events.tsv` and the annotations. Their values are the codes stored in the files; what each code means is described in the upstream record or its publication, not in the files.
- Where the upstream file names carry no task name, the task label `mobilemusicalimprovisation` was taken from the upstream record title in condensed form.

## What was left out
Not included: 2 .mp4 file(s); 2 .xlsx file(s); 1 .mp3 file(s); 1 .pptx file(s). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars; signal values were carried over as described in What was converted. Sidecar sampling frequency: 1000.0 Hz.

## Licence and ethics status (2026-12-09)

- Licence recorded for this deposit: CC0-1.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The experimental methods were approved by the Institutional Review Board of the University of Houston, and are in accordance with the Declaration of Helsinki.

## At a glance

- 3 participant(s); 6 EEG recording(s); task(s): mobilemusicalimprovisation; device (sidecar): n/a; sampling 1000.0 Hz (values carried over as described in What was converted).
