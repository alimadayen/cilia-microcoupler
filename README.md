# Microvascular Energy Coupling through Ciliated Arteriole–Venule Pairs

FEBio input files for the two-dimensional fluid–structure interaction (FSI) models in:

> Madayen A., Donmazov S., Baran Ö.U., Kabacaoğlu G., Pekkan K. *Microvascular Energy Coupling through Ciliated Arteriole–Venule Pairs.* (submitted)

The models simulate a passive ciliary microcoupler: an arterial cilium (micro-turbine) and a venous cilium (micro-pump), joined by a compliant connector, placed between an arteriole and an adjacent venule. Geometry and inflow are based on OCT and OCT-μPIV data from a 2.5-day chick embryo.

## Requirements

- [FEBio](https://febio.org) 4.5 (FSI module)
- FEBio Studio (optional, for viewing models and results)

## Running a case

```bash
febio4 -i febio/03_baseline/baseline.feb
```

Each case runs ten cardiac cycles (0.4 s each, time step 0.001 s). The paper reports values from the last cycle.

## Units

SI-consistent units are used throughout: lengths in m, time in s, pressure and moduli in Pa, density in kg/m³.

## Model summary

| Item | Value |
|---|---|
| Channel height H | 280 μm (two parallel channels, length 5H) |
| Cilium length / thickness | H/2 = 140 μm / 15 μm |
| Connector length / thickness | H / 10 μm, hinged at its centre |
| Inter-channel gap | 10 μm |
| Blood | Newtonian, 3.5 mPa·s, 1035 kg/m³ |
| Cilia (elastic) | E = 7500 Pa |
| Connector (elastic) | E = 500 Pa (Baseline) |
| Venous cilium (viscoelastic case) | uncoupled viscoelastic: γ₀ = 0.7, γ₁ = 0.3, τ₁ = 5 ms; Mooney–Rivlin c₁ = 2400 Pa, c₂ = 0; k = 1e-9 |
| Arterial inflow (Baseline) | asymmetric pulse, duty cycle 1/3, peak 6 mm/s, cycle mean 1 mm/s |

## Cases

| Folder | Cases | Paper section / figure |
|---|---|---|
| `01_verification_turek_hron` | Turek–Hron elastic-flag FSI benchmark | Section 3.1, Figure 5 |
| `02_mesh_convergence` | Baseline at about 25k, 50k and 100k elements | Section 3.1, Figure 5 |
| `03_baseline` | Elastic Baseline, Baseline waveform | Sections 3.2–3.3 |
| `04_waveforms` | Case 2 (symmetric sine), Case 3 (duty 1/2), Case 4 (duty 1/4), Case 5 (one-third amplitude) | Section 3.3.1, Figure 8 |
| `05_material_models` | Viscoelastic venous cilium; 3- and 5-segment stiffness-modulated venous cilium | Section 3.3.2, Figures 7–8 |
| `06_geometry` | Connector length 0.85H / 1.15H, thickness 5 / 15 μm; short arterial or venous cilium; thin / thick cilia | Section 3.3.3, Figures 6 and 9 |
| `07_connector_modulus` | Connector E = 1000 and 2000 Pa | Section 3.3.4, Figure 10, ESM S1 |
| `08_multi_pair` | Arrays of 1 to 5 pairs, pitch 1.5H | Section 3.4, Figure 11 |
| `09_back_pressure` | Venous back-pressure 0.05, 0.1 and 0.2 Pa | Section 3.5, ESM S4 |

## Notes

- The models are two-dimensional (one element thick in the out-of-plane direction); flow rates are per unit depth.
- The venous channel starts from rest, and both venous ends have zero resistance except in the back-pressure cases.
- The blood-interaction (volume-of-fluid) assessment in ESM S2 was performed in ANSYS Fluent and is not included here.

## Citation

If you use these models, please cite the paper above. Citation details will be updated after publication.

## Licence

These files are released under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See `LICENSE`.

## Contact

Kerem Pekkan, The Ohio State University (pekkan.1@osu.edu)
