<h1 align="center">Epochs from events</h1>

<p align="center">
  Extracts epochs around events from continuous MEG/EEG data with MNE-Python and outputs an epochs .fif file, an epochs plot and an HTML report.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.613"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.613-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Extracts epochs around events from continuous MEG/EEG data with MNE-Python and outputs an epochs .fif file, an epochs plot and an HTML report.**

Cuts epochs from `tmin` to `tmax` around events with `mne.Epochs`, with optional baseline correction. Events are read from the optional `events` input (a BIDS-style `events.tsv` with `sample` and `value` columns) or, if it is not provided, detected on `stim_channel` with `mne.find_events` when `stim_channel` is set, and otherwise taken from the annotations of the raw data with `mne.events_from_annotations` (there is no fallback to the annotations when `stim_channel` is set but finds no events). Event codes are mapped to condition labels through `event_id_condition_mapping`. Optionally (`assess_correctness`), trial metadata is built with `mne.epochs.make_metadata` to label correct responses, and `use_correct` keeps only the correct trials. Use it after filtering/cleaning the raw data and before averaging or decoding. The app also writes `product.json` (number of epochs, time window, correct/incorrect counts and the epochs plot).

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` · `neuro/meg/fif-override` (optional) |
| **Outputs** | `neuro/meeg/mne/epochs` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 20 GB memory · 1.5 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.613](https://doi.org/10.25663/brainlife.app.613) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `raw` | `neuro/meeg/mne/raw` | yes | Continuous MEG/EEG data to epoch. |
| `events` | `neuro/meg/fif-override` (tag `events`) | no | BIDS-style `events.tsv` with `sample` and `value` columns. If absent, events are detected on `stim_channel` when it is set, and otherwise taken from the annotations of the raw data. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/epochs` | Epoched data (`meg-epo.fif`). |
| `out_figs` | `generic/image/png` | Image plot of the epochs, global field power (`epochs_plot.png`). |
| `out_report` | `report/html` | HTML report (`report.html`) with the epochs and, if `assess_correctness` is enabled, the correct/incorrect response counts. |

<details>
<summary><b>Parameters</b> (15)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `event_id_condition_mapping` | string | required | Event codes mapped to condition labels, as comma-separated `label-ID` entries (e.g. `stimulus/auditory/left-1,response/left-3`). |
| `tmin` | number | required | Start of the epoch relative to each event, in seconds. |
| `tmax` | number | required | End of the epoch relative to each event, in seconds. |
| `picks` | string | required | Channels to include: `all`, `data`, or a comma-separated list of channel types or names. The key must be present; a blank value picks all channels. |
| `stim_channel` | string | empty | Stimulus channel to detect events from; used only when no `events` input is given. If also empty, events come from the raw annotations. |
| `assess_correctness` | boolean | `false` | Build trial metadata and flag whether each response was correct. |
| `use_correct` | boolean | `false` | With `assess_correctness`, keep only the epochs with a correct response. |
| `metadata_tmin` | number | required if `assess_correctness` | Start of the window, relative to each event, used to build the trial metadata. |
| `metadata_tmax` | number | required if `assess_correctness` | End of the window, relative to each event, used to build the trial metadata. |
| `event1kw` | string | required | Keyword identifying the first event (e.g. the stimulus) in the labels of `event_id_condition_mapping`. |
| `event2kw` | string | required | Keyword identifying the second event (e.g. the response) in the labels of `event_id_condition_mapping`. |
| `baseline` | string | `(None, 0)` | Baseline correction window `(a, b)` in seconds; empty = `(None, 0)` (MNE default), `none` applies no correction. |
| `reject_by_annotation` | boolean | `true` | `true` drops epochs overlapping annotations whose label starts with `bad` (MNE default); `false` keeps them, with the annotations, so they can be dropped later by annotation. |
| `event_delay` | number | `0` | Seconds added to every event onset before epoching (e.g. a known trigger-to-stimulus delay). |
| `decim` | number | `1` | Keep every n-th sample while epoching (`mne.Epochs(decim=...)`). The data must already be low-passed below the new Nyquist frequency. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.613](https://doi.org/10.25663/brainlife.app.613).
2. Select the continuous data as the `raw` input (`neuro/meeg/mne/raw`) and, optionally, an `events.tsv` as the `events` input (`neuro/meg/fif-override`, tag `events`).
3. Set `event_id_condition_mapping`, `tmin`, `tmax`, `event1kw`, `event2kw` and the other parameters as needed.
4. Press **Execute**.
5. The epochs (`meg-epo.fif`), the epochs plot (`epochs_plot.png`) and the HTML report (`report.html`) are saved to the project, and the epochs plot and a summary are shown in the output viewer.

### Locally

Requires Singularity/Apptainer, which pulls the image named in `main` (`brainlifemeeg/mne:1.12.1`).

1. Clone the repository with its submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/epoch.git
   cd epoch
   ```

2. Create a `config.json` with the config keys and your own file paths (`events` is optional; the app reads `config.json` from the working directory):

   ```json
   {
       "raw": "/path/to/sub-01_task-example_raw.fif",
       "events": "/path/to/sub-01_task-example_events.tsv",
       "event_id_condition_mapping": "stimulus/auditory/left-1,stimulus/visual/right-2,response/left-3,response/right-4",
       "tmin": -0.2,
       "tmax": 0.5,
       "picks": "all",
       "stim_channel": "",
       "baseline": "(None, 0)",
       "assess_correctness": false,
       "use_correct": false,
       "event1kw": "stimulus",
       "event2kw": "response"
   }
   ```

3. Run the App:

   ```bash
   ./main
   ```

   The outputs are written to `out_dir/`, `out_figs/` and `out_report/`, and `product.json` to the working directory.

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `event_id_condition_mapping` | string | required | Mapping from numeric event codes to condition labels, formatted `type/label[/category]-ID`, comma-separated (e.g. `stimulus/auditory/left-1,stimulus/visual/right-2,response/left-3,response/right-4`). Parsed into the `event_id` dict passed to `mne.Epochs()`. |
| `tmin` | number | required | Start of the epoch relative to each event, in seconds (passed to `mne.Epochs(tmin=...)`, e.g. `-0.5`). |
| `tmax` | number | required | End of the epoch relative to each event, in seconds (passed to `mne.Epochs(tmax=...)`, e.g. `1.1`). |
| `picks` | string | required | Channels to include, passed to `mne.Epochs(picks=...)`. `all` or `data` pick all/data channels; a comma-separated list of channel types or names picks only those. The key must be present in `config.json` (the App fails with a `KeyError` otherwise), but a blank value picks all channels. |
| `stim_channel` | string | empty | Name of the stimulus channel to detect events from with `mne.find_events()` (e.g. `STI101`). Only used when the `events` input is not provided; if also empty, events are instead taken from annotations in the raw data via `mne.events_from_annotations()`. |
| `assess_correctness` | boolean | `false` | If `true`, build trial metadata with `mne.epochs.make_metadata()` and add a `<event2kw>_correct` column recording whether each response matched the expected target. Requires `metadata_tmin`/`metadata_tmax`. |
| `use_correct` | boolean | `false` | If `true` (and `assess_correctness` is also `true`), keep only epochs whose response was correct. |
| `metadata_tmin` | number | required if `assess_correctness` | Start of the window (relative to each event) used by `mne.epochs.make_metadata()` to build trial metadata; may differ from `tmin`. |
| `metadata_tmax` | number | required if `assess_correctness` | End of the window (relative to each event) used by `mne.epochs.make_metadata()` to build trial metadata; may differ from `tmax`. |
| `event1kw` | string | required | Hierarchical Event Descriptor (HED) keyword identifying "event 1" (e.g. `stimulus`) labels in `event_id_condition_mapping`; used to build metadata and assess correctness. |
| `event2kw` | string | required | HED keyword identifying "event 2" (e.g. `response`) labels in `event_id_condition_mapping`; used to build metadata and assess correctness. |
| `baseline` | string | empty | Baseline correction window passed to `mne.Epochs(baseline=...)`: a `(a, b)` string in seconds. Each bound may be a number or one of `none`, `tmin` and `tmax`, which are all treated as `None`: as the first bound `a` this means the start of the epoch, as the second bound `b` the end of the epoch (e.g. `(tmax, 0)` is the interval from the epoch start to 0). An empty value means `(None, 0)` (the MNE default); `none` applies no baseline correction. |
| `reject_by_annotation` | boolean | `true` | Passed to `mne.Epochs`. `true` (the MNE default) drops every epoch that overlaps an annotation whose label starts with `bad` (case-insensitive), e.g. `BAD_muscle`. `false` keeps all epochs; the raw annotations are stored with them, so a later step can drop epochs by annotation label. |
| `event_delay` | number | `0` | Seconds added to every event onset (rounded to the nearest sample) before epoching, e.g. to compensate a known delay between trigger and stimulus presentation. A value that is not a number fails the App. |
| `decim` | number | `1` | Decimation factor passed to `mne.Epochs(decim=...)`: keep every n-th sample. No anti-aliasing filter is applied, so the data must already be low-passed below the new Nyquist frequency; MNE's aliasing warning is reported in `product.json`. Decimating also keeps the epochs of long recordings small in memory. Must be an integer >= 1. |

### Event ID Condition Mapping Format

Format: `type/label[/category]-ID`, comma-separated.

**Examples:**
- Simple: `stimulus/auditory-1,stimulus/visual-2,response/left-3,response/right-4`
- With targets (for `assess_correctness`): `stimulus/auditory/left-1,stimulus/visual/right-2,response/left-3,response/right-4`

## Technical Details

### Event Detection and Metadata
- Events are read from an `events.tsv` input if provided, otherwise detected on `stim_channel` when it is set, or taken from the annotations in the raw data when it is empty.
- Metadata is created using MNE's [`make_metadata`](https://mne.tools/stable/generated/mne.epochs.make_metadata.html) function, only when `assess_correctness` is enabled. In that case epochs are cut around the events whose label contains `event1kw` (the rows of the metadata).
- Behavioral responses can be aligned with stimulus information for accuracy analysis.

### Response Correctness Assessment
When `assess_correctness` is enabled:
1. Stimulus and response events are mapped to target categories.
2. Response correctness is determined by matching response type with stimulus target.
3. A `<event2kw>_correct` column is added to epoch metadata.
4. If `use_correct` is `true`, only correct-response epochs are kept.

### Output Report
The HTML report includes:
- An interactive display of the epochs
- Correct/incorrect response counts, if `assess_correctness` is enabled

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Epochs from events. brainlife.io App. [doi:10.25663/brainlife.app.613](https://doi.org/10.25663/brainlife.app.613)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Kami Salibayeva (https://github.com/KSalibay)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
