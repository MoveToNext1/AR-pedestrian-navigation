AR Pedestrian Navigation – Data & Code
=======================================

This repository contains the data and analysis code used in the paper:
"Exploring the Effects of Augmented Reality Guidance Position within a Body-Fixed Coordinate System on Pedestrian Navigation".

Dataset description
-------------------
The dataset supports analyses of the effects of AR guidance position on pedestrian navigation,
with a particular emphasis on eye-movement data.

Directory structure
-------------------
AR pedestrian navigation data/
    Eye-movement recordings, walking-behavior measurements, and subjective-evaluation scores.
    Data are organized by participant and by experimental condition:
        - top (Vis1)    : AR guidance presented at the top position
        - middle (Vis2) : AR guidance presented at the middle position
        - bottom (Vis3) : AR guidance presented at the bottom position

AR pedestrian navigation code/
    Statistical analysis scripts and algorithms, including:
        - Shapiro test, ANOVA, Friedman test, t-test, and Bonferroni correction
        - IDT_algorithm for eye-movement event detection and related analyses

Usage
-----
1. Clone or download this repository:
       git clone https://github.com/<your-username>/<your-repo>.git
2. Data
       The "AR pedestrian navigation data" folder contains .csv/.xlsx files ready for statistical
       or information-theoretic analysis (Python, R, or MATLAB).
3. Code
       The "AR pedestrian navigation code" folder provides Python/R scripts to reproduce the
       statistical tests and to detect fixation/saccade events with the IDT algorithm.
       See comments inside each script for detailed usage.

Citation
--------
If you use this code or dataset in your research, please cite:
"Exploring the Effects of Augmented Reality Guidance Position within a Body-Fixed Coordinate System on Pedestrian Navigation",
Proceedings of IEEE ISMAR 2025.

Contact
-------
For questions or collaborations, please contact:
wangshunbo@tju.edu.cn
