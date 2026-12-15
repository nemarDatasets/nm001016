[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001016-blue)](https://doi.org/10.82901/nemar.nm001016)

# Data from: Measuring instability in chronic human intracortical neural recordings towards stable, long-term brain-computer interfaces

## What this dataset is

Longitudinal intracortical brain-computer interface (iBCI) neural recordings from two participants with tetraplegia enrolled in the BrainGate2 pilot clinical trial (NCT00912041; `sub-T5` and `sub-T11`), released on Dryad with Pun et al. (2024, *Communications Biology* 7:1363, doi:10.1038/s42003-024-06784-4). Participants used fixed decoders for 2D computer cursor control across multiple post-implant days (spanning 142 days for `sub-T11` and 28 days for `sub-T5` in this longitudinal dataset) during radial/target cursor tasks (`circleofcircles`, `fitts`) and free computer use (`personaluse`).

Each recording holds 192 Utah-array channels (`UTAH001`-`UTAH192`) of 20 ms binned spike-band power (250-5,000 Hz passband), sampled at 50 Hz.

## Source and license

- Source record: https://datadryad.org/dataset/doi:10.5061/dryad.n2z34tn5s (`doi:10.5061/dryad.n2z34tn5s`)
- License on the source record: CC0-1.0
- Primary publication: Pun TK, Khoshnevis M, Hosman T, Wilson G, Kapitonava A, Kamdar F, Henderson J, Simeral J, Vargas-Irwin C, Harrison M, Hochberg L. *Measuring instability in chronic human intracortical neural recordings towards stable, long-term brain-computer interfaces.* Communications Biology 7:1363 (2024), https://doi.org/10.1038/s42003-024-06784-4 (PMC11494208)

## Contents

- Participants: 2 (`sub-T5`, `sub-T11`).
- Sessions and recordings: 54 continuous BrainVision recordings across 21 post-implant day sessions (`ieeg/`), totaling 4.348 h (239.90-603.70 s per recording):
  - `sub-T11`: 15 sessions (`ses-day658` through `ses-day800`), 33 runs (29 `task-circleofcircles`, 2 `task-fitts`, 2 `task-personaluse`).
  - `sub-T5`: 6 sessions (`ses-day2121` through `ses-day2149`), 21 runs (21 `task-fitts`).
- Sampling rate: 50 Hz (20 ms bins; `PowerLineFrequency` 60 Hz).
- Channels: 192 channels per recording (`UTAH001`-`UTAH192`; 10,368 channels across all runs; typed `SEEG` in `*_channels.tsv`, `units` = `n/a`).
- Events: 54 `*_events.tsv` files marking trial onset, duration, and `trial_type`.

## Conversion

The Dryad release's 192-channel spike-band power time series (250-5,000 Hz passband, 20 ms bins, documented in `SoftwareFilters.SpikeBandPower`) were written unchanged to continuous BrainVision files (`.vhdr`/`.vmrk`/`.eeg`) at 50 Hz under `ieeg/`, organized by post-implant trial day (`ses-day<N>`). Trial timing was exported to `*_events.tsv`.

## Known limitations

- Signal representation: signals are 20 ms binned spike-band power (250-5,000 Hz) as released on Dryad, not raw broadband voltages; physical units are not stated (`n/a`).
- Electrode coordinates (`*_electrodes.tsv` / `*_coordsystem.json`) and recording reference (`iEEGReference`) are not provided by the source (`n/a`).
- `participants.tsv` contains only `participant_id`; participant clinical summaries are provided in the Dryad Methods metadata and published paper.

## Ethics

> The Institutional Review Boards of Mass General Brigham/Massachusetts General Hospital, Brown University, Providence VA Medical Center, and Stanford University granted permission for this study. All ethical regulations relevant to human research participants were followed.

Source: Pun et al. (2024), *Communications Biology* 7:1363, https://doi.org/10.1038/s42003-024-06784-4 (Europe PMC PMC11494208).

## Citation and contact

Tsam Kiu Pun, Mona Khoshnevis, Thomas Hosman, Guy Wilson, Anastasia Kapitonava, Foram Kamdar, Jaimie Henderson, John Simeral, Carlos Vargas-Irwin, Matthew Harrison, Leigh Hochberg. "Data from: Measuring instability in chronic human intracortical neural recordings towards stable, long-term brain-computer interfaces". Dryad, https://datadryad.org/dataset/doi:10.5061/dryad.n2z34tn5s, and *Communications Biology* 7:1363 (2024), https://doi.org/10.1038/s42003-024-06784-4.

## At a glance

- 2 participant(s); 21 sessions; 54 BrainVision recording(s); 192 channels at 50 Hz (20 ms spike-band power bins); 4.348 h total; task(s): circleofcircles, fitts, personaluse (conversion is converted from upstream recordings; details in Conversion above).
