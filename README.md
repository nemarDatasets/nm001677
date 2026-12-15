[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001677-blue)](https://doi.org/10.82901/nemar.nm001677)

# EEG dataset of consumer- and research-grade systems

This raw EEG dataset contains 574 recordings from 30 healthy adults acquired with four consumer systems and one research system. Deposited EDF signal bytes were retained while day/month acquisition-date precision was coarsened to year-only; the two EEG columns of each NeuroNicle FX2 text file were converted to BrainVision without filtering or resampling.

Source and scope
================
The exact source is Figshare version 1, https://doi.org/10.6084/m9.figshare.30162868.v1 (CC BY 4.0). The registry title and registry creators are retained verbatim. All 30 source participants and all 574 raw recording files were converted: 118 BrainLink Pro EDFs, 118 DSI-24 EDFs, 118 NeuroNicle FX2 text recordings, 102 Muse 2 EDFs, and 118 MindWave Mobile 2 EDFs. Participant 26 lacks MVC and MVO files for every device; participants 5, 6, 7, and 24 lack all Muse 2 files; participant 16 also lacks the Muse 2 MVC and MVO files. Those are source-release gaps and no recordings were invented.

The source derivative archive and MATLAB/Python examples, survey workbook, and other documents were omitted. The derivative MAT files were used only to recover their deposited event markers for the corresponding raw recordings. For FX2, the non-neural PPG, differentiated PPG, pulse, and peak-interval columns were omitted; EEG1 and EEG2 were retained. The source states that each recording comprises a pre-task rest, task performance, and post-task rest phase. No direct participant crosswalk is included.

Labels and devices
==================
Task labels retain the source codes: `EB` is eye blinking, `BT` is jaw clenching, `MVO` is head movement with eyes open, and `MVC` is head movement with eyes closed. Acquisition labels retain the source device codes: `BLP` is BrainLink Pro, `DSI` is DSI-24, `FX2` is NeuroNicle FX2, `Muse2` is Muse 2, and `MW2` is MindWave Mobile 2. Sampling rates measured from the deposited headers are 512, 300, 250, 256, and 512 Hz respectively. Channel units in deposited EDF headers are microvolts; FX2 EEG values are documented in and retained as microvolts. Electrode reference and ground details were not found in the record and are recorded as n/a.

Events
======
The 456 derivative MAT files corresponding to deposited EDF recordings supply structured one-based sample latencies and event codes for experiment start, task start, repeated task-performance beeps, task end, and experiment end. This conversion subtracts one sample before converting to seconds and retains both the numerical source code and source event string. The FX2 MAT files instead contain an opaque MATLAB table object without those documented event fields, so events are absent for the 118 FX2 recordings rather than inferred. No event meaning or duration was invented.

Participants and ethics
=======================
The source participant table contains 30 adults (14 male, 16 female), ages 19–27, matching the 30 participant directories. The source README says all participants gave informed consent and were free from neurological disorders. No statement naming an approving committee, board, or IRB was found in the record, so EthicsApprovals is absent.

License and citation
====================
The source release states CC BY 4.0. Cite the versioned release 10.6084/m9.figshare.30162868.v1 and registry creators Minkyu Ahn and Yeeun Lee.
