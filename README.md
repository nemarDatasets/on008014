[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.on008014-blue)](https://doi.org/10.82901/nemar.on008014)

Not passive sponges: When attention wanes, our brains are less synchronized with the environment
EEG dataset

This dataset contains raw EEG data from a visual statistical learning experiment with three conditions: control, frequency, and tp.
Rejected participants (2, 5, 13, 21, 27, 29, 30, 31, 86) are excluded from this dataset.

Raw BioSemi BDF recordings are stored under each participant folder.

Processed EEGLAB datasets are stored under derivatives/:
- derivatives/ICA contains ICA-stage EEGLAB .set/.fdt files.
- derivatives/conditions_by_block contains clean EEG data ready for BC correction EEGLAB .set/.fdt files.
- derivatives/analysis_outputs contains combined data tables used for statistical analyses.

Analysis scripts are available on the accompanying OSF repository.
Project DOI: 10.17605/OSF.IO/59R6T

These data accompany the manuscript 'Not Passive Sponges: When Attention Wanes, Our Brains Are Less Synchronized with the Environment.' Please cite the associated publication once available.
