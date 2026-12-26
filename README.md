# Data for "Operator connectivity as a probe of quantum chaos in degenerate quantum many-body systems"

Shivam Mishra, Department of Physics, Motilal Nehru National Institute of Technology (MNNIT) Prayagraj, India.

This repository contains the numerical data shown in the figures and tables of the article. All files are plain text (`.dat`); lines starting with `#` are headers that describe the model and the columns.

## Models

| Label | Model | Parameters | Hilbert space |
|---|---|---|---|
| H1 | XXX chain | J_x = J_y = J_z = 1, L = 14 | 16384 |
| H2 | XXZ chain | J_y = 1, J_z = 0.5, L = 14 | 16384 |
| H3 | XYZ chain | J_y = 0.7, J_z = 0.4, L = 14 | 16384 |
| H4 | J1–J2 XXX chain | J_2 = 0.5, L = 14 | 16384 |
| H5 | XXZ + J2 chain | J_z = 0.5, J_2 = 0.5, L = 14 | 16384 |
| H6 | Mixed-field Ising chain | g = 0.9045, h = 0.8090, L = 14 | 16384 |
| H7 | Bose–Hubbard chain | J = 1, U = 2.5, L = 8, N = 7 and 8 | 9867 |
| H8 | Fermi–Hubbard chain | t = 1, U = 4, J = 0, L = 8, full Fock space | 65536 |
| H9 | Fermi–Hubbard + exchange | t = 1, U = 4, J = 3, L = 8, full Fock space | 65536 |
| BH_U20 | Bose–Hubbard chain | U/J = 20 (near hard-core limit) | 9867 |
| FH_J1_L8, FH_J2_L8 | Fermi–Hubbard + exchange | J = 1, 2, L = 8 | 65536 |
| FH_J0_L7, FH_J1_L7, FH_J3_L7 | Fermi–Hubbard + exchange | J = 0, 1, 3, L = 7 | 16384 |

All chains have open boundary conditions. The probe is V = ∂H/∂λ with λ = J_2 (H1–H5), h (H6), U (H7), and J (H8, H9).

## Files

For each label `X` in the table:

| File | Content | Used in |
|---|---|---|
| `rV_theta_X.dat` | θ, r_V(θ), standard error, number of eigenspaces used | Fig. 3 (main panels), Table II |
| `weights_hist_X.dat` | histogram of log10(W_ab / mean W) for k-th neighbour pairs (k = 1–5) in the same sector: bin low, bin high, count, density | Fig. 2 |
| `spacings_X.dat` | unfolded nearest-neighbour spacings within the identified sectors (sectors with ≥ 40 levels, central 80 %, unit mean) | Fig. 3 (insets), Table II |
| `gap_ratios_X.dat` | consecutive-spacing ratios r_n within the identified sectors; ⟨r⟩ is the mean | Fig. 3 (insets), Table II |

`summary_all_models.dat` collects, for every run, the number of states, distinct eigenspaces, identified sectors with ≥ 40 levels, the gap ratio of the full spectrum, r_V(10^-12) with its error, κ (per decade of θ), the sector-resolved ⟨r⟩, the Brody parameter β with its bootstrap error, the number of spacings, P(s < 1/4), the median of log10(W/mean W), and the fractions of nearby-level weights below 10^-4 and 10^-8 of the mean weight.

Figure 1 of the article is a schematic and contains no data.

## Numerical parameters

Degeneracy tolerance δ = 10^-9; sector threshold θ_s = 10^-6; θ grid 10^-14, …, 10^-2 (one point per decade); κ fit window 10^-12 ≤ θ ≤ 10^-4; r_V computed for the central 60 % of the spectrum; P(s) from sectors with at least 40 levels, polynomial unfolding of degree ≤ 7, central 80 % of each sector; Brody parameter by maximum likelihood with 200 bootstrap resamples.

## Citation

If you use these data, please cite the article.
