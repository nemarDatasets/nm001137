[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001137-blue)](https://doi.org/10.82901/nemar.nm001137)

# Stroop and Simon tasks in Musicians and Non-Musicians EEG dataset

## What this dataset is

BIDS (raw) EEG dataset: Stroop and Simon tasks in Musicians and Non-Musicians EEG dataset. This deposit contains 35 participant(s); 78 EEG recording(s); task(s): recording, simon, simona, simonb, simonc, simond, simone, stroop, stroopa, stroopb, stroopc, stroopd. Source record: https://zenodo.org/doi/10.5281/zenodo.22553919.
Dataset used in Velasquez et al., 2024 recording EEG activity in musicians and non-musicians during Stroop and Simon tasks.

This BIDS dataset contains 78 recordings (78 BrainVision) from 35 subject labels, 21.2 h of data in total (measured from the file headers).


## Citation and contact

Velasquez Vasquez, Miguel. "Stroop and Simon tasks in Musicians and Non-Musicians EEG dataset". https://zenodo.org/doi/10.5281/zenodo.22553919. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream record: Stroop and Simon tasks in Musicians and Non-Musicians EEG dataset, https://doi.org/10.5281/zenodo.22553919 (CC-BY-4.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.3389/fnhum.2024.1384179

## What was converted
- Every EEG/physiological recording in EDF, BDF, BrainVision or WFDB format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- BrainVision files (header, marker and data file) are copied unmodified apart from file renaming and the references between the three files; the markers are also listed in `events.tsv`.

- The free-text `[Comment]` block of the BrainVision headers (amplifier set-up and impedance table, which the NEMAR identifier screen flags as possible names) was replaced by a one-line note in all 78 headers; channel table, markers and data are unchanged.

## What was left out
Everything that is not a raw recording: stimulus files, analysis code, derived or preprocessed data, documents, spreadsheets and archives. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 500.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The studies involving humans were approved by the Tulane University Human Research Protection Office. The study was approved by Tulane University’s Institutional Review Board.

## At a glance

- 35 participant(s); 78 EEG recording(s); task(s): recording, simon, simona, simonb, simonc, simond, simone, stroop, stroopa, stroopb, stroopc, stroopd; device (sidecar): Brain Products; sampling 500.0 Hz (conversion is signal-identical; details in Conversion above).
