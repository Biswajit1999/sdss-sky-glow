# Literature Seeds — Verify Before Public Release

The following are starting points, not a substitute for final citation verification.

- Official SDSS spectroscopic data-model documentation
- SDSS DR17 archive documentation
- Ahn et al. BOSS data-release paper, arXiv:1207.7137
- Noll et al. Skycorr, DOI:10.1051/0004-6361/201423908
- Guy et al. DESI spectroscopic pipeline, arXiv:2209.14482

## Verification requirement

Before finalising `references.bib`, verify each title, author list, year, journal, DOI/arXiv identifier and archive URL against a primary source. If a citation cannot be verified, mark it `VERIFICATION_PENDING` rather than inventing metadata.

## Independent context for the sky-window result — 2026-12-17

[SDSS DR17 optical spectra caveats](https://www.sdss4.org/dr17/spectro/caveats/) explicitly document residuals near 5577 and 6300 angstrom and limitations of the noise model. The repository's excesses at those wavelengths therefore reproduce a known qualitative issue in one plate, not a new survey-wide discovery. Bolton et al. (2012), *Spectral Classification and Redshift Measurement for the SDSS-III Baryon Oscillation Spectroscopic Survey*, [arXiv:1207.7326](https://arxiv.org/abs/1207.7326), provides related pipeline context but is not evidence that the earlier plate shares every BOSS calibration characteristic. A follow-up should verify vacuum/air wavelength convention, compare sky fibers and object fibers separately, stratify by plate and instrument, and bootstrap by plate for survey-level uncertainty. No new measurements here.

Primary-source records screened 2026-12-17; AI-assisted literature annotation. Not an exhaustive review.
