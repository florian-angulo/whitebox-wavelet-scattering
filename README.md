# White-Box Wavelet Scattering Networks

Paper and reproducibility artifacts for **White-Box Wavelet Scattering** (Florian Angulo, 2026).

- **Preprint (Zenodo):** [https://zenodo.org/records/25670643](https://zenodo.org/records/25670643)
- **`paper/`:** LaTeX source (`neurips_scattering_whitebox_en.tex`) and compiled PDF (`neurips_scattering_whitebox_en.pdf`, 10 pages, 4 vector figures, 50 references).

## Key Results
- Deterministic CPU execution up to `N = 16,384` samples in `0.6607 ms` (zero dynamic heap allocation)
- Parseval norm and reconstruction errors below `10^-13`
- Rényi entropy (`alpha = 0.5`) reduced from `9.4523` to `5.8771`
- Exact dyadic shift invariance (`< 10^-12` for shifts of size `2^3`)
- Bit-exact integer CDF 5/3 lifting reversibility over `Z`

## Build
```bash
cd paper && tectonic neurips_scattering_whitebox_en.tex
```

