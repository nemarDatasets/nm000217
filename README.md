[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000217-blue)](https://doi.org/10.82901/nemar.nm000217)

# P300 dataset BI2015b from a "Brain Invaders" experiment

P300 dataset BI2015b from a "Brain Invaders" experiment.

## Dataset Overview

- **Code**: BrainInvaders2015b
- **Paradigm**: p300
- **DOI**: https://doi.org/10.5281/zenodo.3267307
- **Subjects**: 44
- **Sessions per subject**: 1
- **Events**: Target=2, NonTarget=1
- **Trial interval**: [0, 1] s
- **Runs per session**: 4
- **File format**: mat and csv
- **Contributing labs**: GIPSA-lab

## Acquisition

- **Sampling rate**: 512.0 Hz
- **Number of channels**: 32
- **Channel types**: eeg=32
- **Channel names**: AFz, C3, C4, CP1, CP2, CP5, CP6, Cz, F3, F4, F7, F8, FC1, FC2, FC5, FC6, Fp1, Fp2, O1, O2, Oz, P3, P4, P7, P8, PO10, PO7, PO8, PO9, Pz, T7, T8
- **Montage**: 10-10
- **Hardware**: g.USBamp (g.tec, Schiedlberg, Austria)
- **Software**: OpenVibe
- **Reference**: right earlobe
- **Ground**: Fz
- **Sensor type**: wet Silver/Silver Chloride electrodes
- **Line frequency**: 50.0 Hz
- **Online filters**: no digital filter applied
- **Cap manufacturer**: g.tec
- **Cap model**: g.GAMMAcap
- **Electrode type**: wet
- **Electrode material**: Silver/Silver Chloride

## Participants

- **Number of subjects**: 44, recorded in pairs
- **Health status**: healthy
- **Species**: human

The source record gives no ages, sexes or BCI experience.

## Experimental Protocol

- **Paradigm**: p300
- **Number of classes**: 2
- **Class labels**: Target, NonTarget
- **Study design**: Pairs of subjects played the multi-user version of Brain Invaders in four randomised conditions (Cooperation 1-Target, Cooperation 2-Targets, Competition 1-Target, Competition 2-Targets).
- **Feedback type**: visual (game interface with reward screen)
- **Stimulus type**: visual flash
- **Stimulus modalities**: visual
- **Primary modality**: visual
- **Mode**: online
- **Training/test split**: False

## HED Event Annotations

Schema: HED 8.4.0 | Browse: https://www.hedtags.org/hed-schema-browser

```
  Target
    ├─ Sensory-event
    ├─ Experimental-stimulus
    ├─ Visual-presentation
    └─ Target

  NonTarget
    ├─ Sensory-event
    ├─ Experimental-stimulus
    ├─ Visual-presentation
    └─ Non-target

```
## Paradigm-Specific Parameters

- **Detected paradigm**: p300

## Data Structure

- **Trials**: variable per subject
- **Runs**: 4, one per condition (Cooperation 1-Target, Cooperation 2-Targets, Competition 1-Target, Competition 2-Targets)

## Preprocessing

- **Data state**: raw EEG with synchronized hardware tagging via USB digital-to-analog converter (reduced jitter compared to software tagging)
- **Preprocessing applied**: False
- **Notes**: Data were stored with no digital filter applied. USB digital-to-analog converter connected to the g.USBamp trigger channel was used to synchronize experimental tags produced by Brain Invaders with EEG signals to reduce jitter.

## Signal Processing

- **Classifiers**: Riemannian Minimum Distance to Mean (RMDM), xDAWN, Riemannian MDM
- **Feature extraction**: Covariance/Riemannian, xDAWN

## Cross-Validation

- **Evaluation type**: within_session

## BCI Application

- **Applications**: gaming
- **Online feedback**: True

## Tags

- **Pathology**: Healthy
- **Modality**: Visual
- **Type**: Perception

## Documentation

- **Description**: EEG recordings of 44 subjects playing in pair to the multi-user version of a visual P300 Brain-Computer Interface (BCI) named Brain Invaders. The interface uses the oddball paradigm on a grid of 36 symbols (1 or 2 Target, 35 or 34 Non-Target) that are flashed pseudo-randomly to elicit the P300 response. Four randomised conditions: Cooperation 1-Target, Cooperation 2-Targets, Competition 1-Target, Competition 2-Targets.
- **DOI**: 10.5281/zenodo.3267307
- **Technical report**: https://hal.archives-ouvertes.fr/hal-02173913
- **License**: CC-BY-4.0
- **Investigators**: Louis Korczowski, Martine Cederhout, Anton Andreev, Grégoire Cattan, Pedro Luiz Coelho Rodrigues, Violette Gautheret, Marco Congedo
- **Senior author**: Marco Congedo
- **Institution**: GIPSA-lab, CNRS, University Grenoble-Alpes, Grenoble INP
- **Address**: GIPSA-lab, 11 rue des Mathématiques, Grenoble Campus BP46, F-38402, France
- **Country**: France
- **Repository**: Zenodo
- **Data URL**: https://doi.org/10.5281/zenodo.3267307
- **Publication year**: 2019
- **Ethics approval**: Ethical Committee of the University of Grenoble Alpes (Comité d'Ethique pour la Recherche Non-Interventionnelle)
- **Keywords**: Electroencephalography (EEG), P300, Brain-Computer Interface, Experiment

## Abstract

This dataset contains electroencephalographic (EEG) recordings of 44 subjects playing in pair to the multi-user version of a visual P300 Brain-Computer Interface (BCI) named Brain Invaders. The interface uses the oddball paradigm on a grid of 36 symbols (1 or 2 Target, 35 or 34 Non-Target) that are flashed pseudo-randomly to elicit the P300 response. EEG data were recorded using 32 active wet electrodes per subject (total: 64 electrodes) during four randomised conditions (Cooperation 1-Target, Cooperation 2-Targets, Competition 1-Target, Competition 2-Targets). The experiment took place at GIPSA-lab, Grenoble, France, in 2015.

## Methodology

See the technical report for the full description of the experiment: https://hal.archives-ouvertes.fr/hal-02173913

## References

Korczowski, L., Cederhout, M., Andreev, A., Cattan, G., Rodrigues, P. L. C., Gautheret, V., & Congedo, M. (2019). Brain Invaders Cooperative versus Competitive: Multi-User P300-based Brain-Computer Interface Dataset (BI2015b) https://hal.archives-ouvertes.fr/hal-02173913
Appelhoff, S., Sanderson, M., Brooks, T., Vliet, M., Quentin, R., Holdgraf, C., Chaumon, M., Mikulan, E., Tavabi, K., Hochenberger, R., Welke, D., Brunner, C., Rockhill, A., Larson, E., Gramfort, A. and Jas, M. (2019). MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. Journal of Open Source Software 4: (1896). https://doi.org/10.21105/joss.01896

Pernet, C. R., Appelhoff, S., Gorgolewski, K. J., Flandin, G., Phillips, C., Delorme, A., Oostenveld, R. (2019). EEG-BIDS, an extension to the brain imaging data structure for electroencephalography. Scientific Data, 6, 103. https://doi.org/10.1038/s41597-019-0104-8

---
Generated by MOABB 1.5.0 (Mother of All BCI Benchmarks)
https://github.com/NeuroTechX/moabb
