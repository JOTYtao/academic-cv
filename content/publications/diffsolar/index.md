---
title: "Prior Knowledge-Guided Residual Diffusion Model for Enhanced Short-Term Regional-Scale Probabilistic Solar Irradiance Forecasting"
date: "2027-03-01"
publishDate: "2026-12-04"
authors: ["me", "S. Chen", "T. Du", "M. Li"]
publication_types: ["article-journal"]
publication:
  name: "Expert Systems with Applications"
  volume: "338"
  pages: "135334"
featured: true
selected_work_order: 5
summary: "Prior-guided residual diffusion models uncertain regional cloud evolution around a smart-persistence forecast."
image:
  preview_only: true
selected_work:
  name: "DiffSolar"
  paper: "https://doi.org/10.1016/j.eswa.2026.135334"
  paper_label: "Paper"
  github: "https://github.com/JOTYtao/DiffSolar"
  image_alt: "DiffSolar paper figure showing regional residual diffusion forecasting"
---

[Journal article](https://doi.org/10.1016/j.eswa.2026.135334) · [SSRN preprint](https://doi.org/10.2139/ssrn.6113906) · [GitHub repository](https://github.com/JOTYtao/DiffSolar)

Available online in December 2026 and assigned to Volume 338 (March 2027) of *Expert Systems with Applications*, article 135334.

## Research question

As forecast lead time increases, cloud evolution makes regional solar irradiance difficult to predict with a single deterministic trajectory.

## Approach

DiffSolar combines a smart-persistence baseline with a diffusion model that samples the stochastic residual fields. The denoiser conditions on multiscale spatiotemporal features, and the sampler uses statistics of regional residuals to guide generation.

![DiffSolar paper figure showing regional residual diffusion forecasting](featured.png)

*The DiffSolar framework.*

[Original figure (PDF)](framework.pdf)

## Results

The study evaluated DiffSolar on the European SARAH satellite-derived irradiance dataset and independent measurements from four BSRN stations. At a four-hour lead time, DiffSolar achieved **105.9 W/m² RMSE** and a **continuous ranked probability skill score (CRPSS) of 36.7%**. The reported relative gains were larger in partly cloudy and overcast conditions.
