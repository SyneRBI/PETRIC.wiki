# PET Rapid Image Reconstruction Challenge (PETRIC)

> Main organisers: Charalampos Tsoumpas (RU Groningen), Christoph Kolbitsch (PTB), Matthias Ehrhardt (U Bath), Kris Thielemans (UCL)
>
> Technical support (CoSeC, UKRI STFC): Casper da Costa-Luis, Edoardo Pasca

<!-- TODO: "1 June to 30 September" -->
We are organising the PET Rapid Image Reconstruction Challenge (PETRIC) which will run over the summer 2024 (1 June to 30 September). Its primary aim is to stimulate research into the development of fast PET image reconstruction algorithms applicable to real world data. Motivated by the success of the clinical translation of regularised image reconstruction in PET and other modalities, the challenge will focus on a smoothed version of the relative difference prior [1]. The participants will have access to a sizeable set of phantom data acquired on a range of clinical scanners. The main task for the participants of the challenge will be to reach a solution which is close to the converged image (e.g. in terms of mean ROI SUV) as quickly as possible (as measured in terms of computation time). This task will therefore require a balance between algorithm design and implementation optimisation. An example solution which reaches the target image quality but takes a long time will be provided at the beginning of the challenge. The PET raw data will be pre-processed to enable researchers to take part even if they have little experience in handling real world data. Open-source software (SIRF [2], STIR [3], CIL [4]) will be provided to develop and test the algorithms. Implementations must use STIR (via SIRF) projectors (together with provided multiplicative and additive projection data) such that reconstructed image quality and timing performance only depends on the reconstruction algorithm.

In the spirit of open science, all competitors who want to win cash prizes must make their GitHub repositories publicly available under an open-source license fulfilling the [OSI definition](https://opensource.org/osd/) after the challenge. However, to foster inclusivity we also welcome participation without making their code open access (see below for more details). Teams will be required to submit a maximum 1000 word abstract describing their algorithm.

## Awards

The 3 teams that obtain the highest ranking will present their contributions at a workshop on Advanced Image Reconstruction Algorithms to be held in conjunction with the IEEE MIC 2024. Travel and subsistence will be covered for up to 2 participants per winning team. Online participation to the workshop will be possible.

In addition, the highest ranked 3 teams that provide an open-source solution will get a monetary award for the whole group:

1. £500
2. £300
3. £150

## Data

At the start of the challenge, we will provide example data of a small set of phantoms for participants to use for the development of their methods (we will aim for 3 different types of phantoms from 2-3 scanners -> 6 datasets). The data used for the actual competition and scoring of the different algorithms will be acquired after the end of the challenge at different sites including both Siemens and GE clinical scanners. This minimizes the bias towards a certain vendor or scanner model. In addition, this ensures that also groups involved in the organisation of the challenge can participate because at the time of the challenge, nobody has access to the final ground truth data. We welcome sites to provide acquired raw data for the final testing (together with Regions of Interest) in order to enlarge the database, see the Appendix. All phantom data will be made publicly available after the challenge. Due to difficulties with organising data sharing agreements, we will not include patient data in the current challenge.

## Timeline

<!-- TODO: "exact time TBC" -->
- Start: PETRIC starts mid-June (exact time TBC). Example code and datasets will be available from this point at https://github.com/SyneRBI/PETRIC.
- Finish: PETRIC closes on 30 September 2024 23:59 (GMT). Only submissions that fulfil the requirements listed below will be accepted.
- Last date to make repository open access to qualify for monetary award: 14 October 2024 23:59 (GMT).
- Announcement of final ranking: 15 October 2024.
- Workshop at IEEE MIC: 2 November 2024

## Spirit of the competition

The spirit of the competition is that the algorithm is a general-purpose algorithm, capable of reconstructing clinical PET data. The organizing committee has the right to disqualify any algorithms trying to violate that spirit.

## Steering Committee

Steering Panel of CCP SyneRBI