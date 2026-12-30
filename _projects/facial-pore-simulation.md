---
title: Facial Pore Prediction and Controllable Simulation
importance: 4
dates: 2021.08–2022.08
meta: A*STAR–P&amp;G joint project | Student research lead, first author | Electronic Imaging 2023
img: /assets/img/projects/facial_pore_simulation.png
alt: Real and simulated skin images of three anonymised subjects across three time windows
link: https://ling27.github.io/human-centric-vision-demos/FacialPoreSimulation/index.html
link_text: Project demo
paper: https://doi.org/10.2352/EI.2023.35.7.IMAGE-276
---

Predicts and simulates how facial pores change over time, using 12,531 noisy longitudinal images of 60 participants. The pipeline combines U-Net segmentation, random forest-based temporal prediction, and localized flow-field deformation, leaving other facial regions intact.

It improved Dice by 51% (0.44→0.67) over the conventional DoG baseline; in a 30-participant study, simulations received above-90% real-image similarity ratings at every time point.
