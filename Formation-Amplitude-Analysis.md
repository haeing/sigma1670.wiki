# Formation Amplitude Analysis

## Status

This page documents the first amplitude-based model implemented in
`formation/fit-formation-amplitude.cc`.

The code is an exploratory, energy-dependent isospin partial-wave fit to

$$
K^-p\rightarrow\Sigma\pi.
$$

It is intentionally separate from `fit-formation-global.cc`. The older code
fits the energy dependence of Legendre coefficients directly. The new code
constructs complex scattering amplitudes first and derives the differential
cross sections from them.

This first version is not yet a unitary coupled-channel analysis and its pole
parameters should not be interpreted as a final resonance determination.

## Input data

The fit reads every `TGraphErrors` object named `dsdO_*MeVc` from:

| Charge channel | ROOT file | Number of momenta | Points |
|---|---|---:|---:|
| $\Sigma^+\pi^-$ | `data/SigmaPlusPiMinus.root` | 19 | 380 |
| $\Sigma^-\pi^+$ | `data/SigmaMinusPiPlus.root` | 19 | 380 |
| $\Sigma^0\pi^0$ | `data/Sigma0Pi0.root` | 19 | 190 |
| Total | | 57 distributions | 950 |

The beam momenta cover 436--793 MeV/c. A stored non-positive vertical error is
temporarily replaced with 0.02 mb/sr, matching the legacy fitting convention.
This fallback must eventually be replaced by the uncertainty prescription of
the original measurement.

## Analysis flow

```text
ROOT differential-cross-section data
  ├── Sigma+ pi-
  ├── Sigma- pi+
  └── Sigma0 pi0
            │
            ▼
Exact channel kinematics
  ├── W = sqrt(s)
  ├── initial CM momentum k(W)
  ├── charge-dependent final momentum q_c(W)
  └── physical thresholds
            │
            ▼
Complex isospin partial waves
  ├── I=0: S01, P01 and D03
  └── I=1: S11, P11 and D13
                  ├── energy-dependent Sigma(1660) P11 pole
                  └── energy-dependent Sigma(1670) D13 pole
            │
            ▼
Construct spin amplitudes
  ├── non-spin-flip F^I(W,theta)
  └── spin-flip G^I(W,theta)
            │
            ▼
Project I=0,1 amplitudes to charge channels
            │
            ▼
d sigma/d Omega = (q_c/k)(|F_c|^2 + |G_c|^2)
            │
            ▼
950-point global chi-square
  ├── differential-cross-section likelihood
  └── optional external mass/width Gaussian priors
            │
            ▼
Minuit2 multi-start minimization
            │
            ▼
PDF, ROOT and Markdown fit summaries
```

## Exact kinematics

For a stationary proton target and kaon laboratory momentum $p_K$,

$$
W^2=s=m_p^2+m_K^2+2m_p\sqrt{p_K^2+m_K^2}.
$$

The two-body CM momentum is

$$
p(W;m_1,m_2)=
\frac{\sqrt{[W^2-(m_1+m_2)^2][W^2-(m_1-m_2)^2]}}{2W}.
$$

The initial momentum is

$$
k(W)=p(W;m_{K^-},m_p),
$$

and the final momentum is evaluated separately for each charge state,

$$
q_c(W)=p(W;m_{\Sigma_c},m_{\pi_c}).
$$

The charged and neutral masses are therefore not averaged when calculating the observable phase-space factor.

## Partial-wave convention

For spin-zero meson scattering from a spin-1/2 baryon, the non-spin-flip and spin-flip amplitudes are

$$
F^I(W,\theta)=\sum_\ell
\left[(\ell+1)T^I_{\ell+}+\ell T^I_{\ell-}\right]
P_\ell(\cos\theta),
$$

$$
G^I(W,\theta)=\sum_\ell
\left[T^I_{\ell+}-T^I_{\ell-}\right]
P^1_\ell(\cos\theta).
$$

The initial model contains:

| Isospin | Partial wave | Role in version 1 |
|---:|---|---|
| 0 | $S_{01}=T^0_{0+}$ | Complex smooth background |
| 0 | $P_{01}=T^0_{1-}$ | Complex constant background |
| 0 | $D_{03}=T^0_{2-}$ | Complex constant background |
| 1 | $S_{11}=T^1_{0+}$ | Complex smooth background |
| 1 | $P_{11}=T^1_{1-}$ | Complex background plus $\Sigma(1660)$ pole |
| 1 | $D_{13}=T^1_{2-}$ | Complex background plus $\Sigma(1670)$ pole |

With the S, P and D waves used in the updated model,

$$
F^I=T^I_S+T^I_P P_1(\cos\theta)+2T^I_D P_2(\cos\theta),
$$

$$
G^I=-T^I_P P_1^1(\cos\theta)-T^I_D P_2^1(\cos\theta).
$$

The odd $P_1(\cos\theta)$ term permits the forward-backward asymmetry through
S-P and P-D interference. This is particularly important for the
$\Sigma^+\pi^-$ distributions, which the S+D-only model was forced to describe
with an exactly forward-backward-symmetric cross section.

The constant imaginary part of $S_{01}$ is fixed to zero. This chooses the
otherwise unobservable overall amplitude phase.

## Smooth backgrounds

The S-wave backgrounds are expanded around $W_0=1.67$ GeV,

$$
z=\frac{W-W_0}{0.10\ {\rm GeV}}.
$$

The normalization factor 0.10 GeV does not affect the extracted resonance parameters or observables. It only rescales the polynomial coefficients and improves the numerical stability of the minimization.

The first implementation uses

$$
S_{01}(W)=a_0+a_1z+i\,a_2z,
$$

$$
S_{11}(W)=b_0+b_1z+i(c_0+c_1z).
$$

The $P_{01}$, non-resonant $P_{11}$, $D_{03}$ and non-resonant $D_{13}$
backgrounds are complex constants.
This is a deliberately small model. Additional energy dependence or partial
waves should only be added after inspecting residuals and model-comparison
metrics.

## Sigma(1660) P11 pole

The update adds an explicit $I=1$, $J^P=1/2^+$ pole to the $P_{11}$ wave,

$$
T^{I=1}_{P11}(W)=B_{P11}+
g_{P11}e^{i\phi_{P11}}
\frac{M_{1660}\Gamma_{1660}}
{M_{1660}^2-W^2-iM_{1660}\Gamma_{1660}(W)}.
$$

The broad external constraints follow the conventional Breit--Wigner ranges
in the [PDG 2025 $\Sigma(1660)$ listing](https://pdg.lbl.gov/2025/listings/rpp2025-list-sigma-1660.pdf):
$M=1640$--$1680$ MeV and $\Gamma=100$--$300$ MeV. The implementation uses
$M_{1660}=1.660\pm0.020$ GeV and
$\Gamma_{1660}=0.200\pm0.100$ GeV as deliberately weak Gaussian priors.

The nominal width fractions are $B_{\bar KN}=0.10$,
$B_{\Sigma\pi}=0.37$ and $B_{\rm other}=0.53$. For its P-wave two-body
channels,

$$
R_c^{(P)}(W)=
\left(\frac{p_c(W)}{p_c(M_{1660})}\right)^3
\frac{M_{1660}}{W}
\frac{z_R^2+1}{z^2+1},
\qquad z=p_c(W)R.
$$

These branching fractions and the constant `other` term are effective model
inputs, not quantities extracted by this fit.

## Sigma(1670) D13 pole

The pole term is placed only in the $I=1,D_{13}$ amplitude,

$$
T^{I=1}_{D13}(W)=B_{D13}+
g_{D13}e^{i\phi_{D13}}
\frac{M_R\Gamma_R}
{M_R^2-W^2-iM_R\Gamma(W)}.
$$

The energy-dependent width is

$$
\Gamma(W)=\Gamma_R\left[
B_{\bar KN}R_{\bar KN}(W)
+B_{\Sigma\pi}R_{\Sigma\pi}(W)
+B_{\rm other}
\right],
$$

where the version-1 fractions are

$$
B_{\bar KN}=0.121,\qquad
B_{\Sigma\pi}=0.465,\qquad
B_{\rm other}=0.414.
$$

For each D-wave two-body channel,

$$
R_c(W)=
\left(\frac{p_c(W)}{p_c(M_R)}\right)^5
\frac{M_R}{W}
\frac{z_R^4+3z_R^2+9}{z^4+3z^2+9},
\qquad z=p_c(W)R.
$$

The barrier radius is currently fixed to

$$
R=4\ {\rm GeV}^{-1}\simeq0.8\ {\rm fm}.
$$

The `other` width is an effective constant contribution. Replacing it with
explicit open channels is a future coupled-channel improvement.

## Isospin projection

Using one consistent Clebsch--Gordan phase convention,

$$
\mathcal A(\Sigma^+\pi^-)
=-\frac{1}{\sqrt6}\mathcal A^{I=0}
+\frac12\mathcal A^{I=1},
$$

$$
\mathcal A(\Sigma^-\pi^+)
=-\frac{1}{\sqrt6}\mathcal A^{I=0}
-\frac12\mathcal A^{I=1},
$$

$$
\mathcal A(\Sigma^0\pi^0)
=+\frac{1}{\sqrt6}\mathcal A^{I=0}.
$$

The same projection is applied independently to $F$ and $G$. The neutral
channel has no $I=1$ contribution in the isospin limit. It therefore
constrains the $I=0$ amplitudes rather than receiving a direct
$\Sigma(1670)$ pole contribution.

## Differential cross section

For charge channel $c$,

$$
\frac{d\sigma_c}{d\Omega}
=\frac{q_c(W)}{k(W)}
\left(|F_c(W,\theta)|^2+|G_c(W,\theta)|^2\right).
$$

The fitted amplitude normalization is chosen so that this expression is in
mb/sr. At this stage the amplitude scale is empirical; matching it to an
external S-matrix or residue convention requires an explicit normalization
conversion.

## External priors

The optional prior combines the Kamano-inspired $\Sigma(1670)$ constraint and
the broad PDG-inspired $\Sigma(1660)$ constraint,

$$
\chi^2_{\rm prior}=
\left(\frac{M_R-1.669}{0.007}\right)^2+
\left(\frac{\Gamma_R-0.064}{0.012}\right)^2+
\left(\frac{M_{1660}-1.660}{0.020}\right)^2+
\left(\frac{\Gamma_{1660}-0.200}{0.100}\right)^2.
$$

The total minimized function is

$$
\chi^2_{\rm total}=\chi^2_{\rm data}+\chi^2_{\rm prior}.
$$

Kamano residues are not yet applied. They must first be converted to the exact
normalization and phase convention of this code.

## Minimization strategy

The likelihood has discrete/conjugate ambiguities and multiple local minima.
The code therefore runs Minuit2/MIGRAD from multiple deterministic random
starting points and retains the lowest total chi-square.

The default is 24 starts:

```bash
cd formation
root -l -b -q -e '.L fit-formation-amplitude.cc+' \
  -e 'fit_formation_amplitude(24,true);'
```

The arguments are

```cpp
fit_formation_amplitude(numberOfStarts, useKamanoMassWidthPrior,
                        writeProfileChi2Maps, profileGridBins)
```

For example, a 64-start data-only fit is

```bash
root -l -b -q -e '.L fit-formation-amplitude.cc+' \
  -e 'fit_formation_amplitude(64,false,true,21);'
```

### Local-minimum diagnostics

Every multi-start trial is retained, including failed convergence attempts.
For each start the code stores

- convergence flag and Minuit status;
- $\chi^2_{\rm data}$ and $\chi^2_{\rm prior}$;
- fitted pole mass $M$;
- fitted width $\Gamma$.
- fitted $\Sigma(1660)$ mass $M_{1660}$ and width $\Gamma_{1660}$.

The diagnostic PDF contains six views:

1. the distribution of final $\chi^2_{\rm total}$ values;
2. final $\chi^2$ versus start index;
3. the $\Sigma(1670)$ solutions in the $M$--$\Gamma$ plane;
4. the $\Sigma(1660)$ solutions in the $M_{1660}$--$\Gamma_{1660}$ plane;
5. $\Delta\chi^2$ versus fitted $\Sigma(1670)$ mass;
6. $\Delta\chi^2$ versus fitted $\Sigma(1660)$ mass.

The corresponding ROOT `TNtuple`, `multistart_trials`, preserves every trial
for later clustering or a larger ensemble study.

Multiple separated peaks in the final-$\chi^2$ distribution or separated
groups in the $M$--$\Gamma$ plane demonstrate competing local minima. Repeated
convergence to the same lowest basin increases confidence in that solution,
but a finite random multi-start ensemble cannot mathematically prove that it
is the global minimum. A targeted profile-likelihood scan and larger start
ensemble are still required for that claim.

### Two-dimensional profile chi-square maps

The code also calculates genuine two-dimensional profile maps for
$(M_{1670},\Gamma_{1670})$ and $(M_{1660},\Gamma_{1660})$. At every grid point,
the displayed mass and width are fixed while all other 21 amplitude parameters
are minimized again. Thus the color represents

$$
\Delta\chi^2(M,\Gamma)=
\min_{\text{other parameters}}\chi^2(M,\Gamma)-\chi^2_{\min},
$$

not the density of random starting points. The default grid is $21\times21$.
The white contours are drawn at $\Delta\chi^2=2.30$, $6.18$ and $11.83$, the
usual asymptotic 68.3%, 95.4% and 99.7% levels for two profiled parameters.
These coverage interpretations remain approximate because the model has
nonlinearities, parameter bounds and multiple minima.

The current grid minima occur near
$M_{1670}=1.675$ GeV, $\Gamma_{1670}=0.054$ GeV and
$M_{1660}=1.672$ GeV, $\Gamma_{1660}=0.457$ GeV, consistent with the
continuous best fit within the grid spacing. The $\Sigma(1660)$ map should be
read primarily as a pole/background identifiability diagnostic.

## Outputs

The macro writes:

| File | Content |
|---|---|
| `Formation_Amplitude_Fit.pdf` | Cover page and all 57 fitted angular distributions |
| `Formation_Amplitude_Fit.root` | Parameters, errors, data graphs and model curves |
| `Formation_Amplitude_Fit_Summary.md` | Machine-readable fit summary in Markdown |
| `Formation_Amplitude_MultiStart.pdf` | Final-$\chi^2$ distribution and solution-basin plots |
| `Formation_Amplitude_MultiStart.root` | All trial results, graphs and `multistart_trials` ntuple |
| `Formation_Amplitude_Profile_Chi2.pdf` | Profile $\Delta\chi^2$ maps for the 1660 and 1670 mass--width planes |
| `Formation_Amplitude_Profile_Chi2.root` | Raw profile $\chi^2$, $\Delta\chi^2$ histograms and reference minimum |

## Updated S+P+D result

With both external priors enabled, the deterministic 32-start update gives

$$
\chi^2_{\rm data}/ndf=2191.11/927,
\qquad
\chi^2_{\rm prior}=8.47.
$$

For comparison, the earlier S+D-only fit had
$\chi^2_{\rm data}=3339.19$ for 935 degrees of freedom. Adding eight
parameters lowers the data chi-square by about 1148. The channel contributions
change to

| Channel | $\chi^2$ after S+P+D update |
|---|---:|
| $\Sigma^+\pi^-$ | 770.80 |
| $\Sigma^-\pi^+$ | 939.83 |
| $\Sigma^0\pi^0$ | 480.49 |

The $\Sigma^+\pi^-$ contribution fell from about 1807.6 to 770.8. This strong
improvement confirms that the missing odd-wave interference was a major cause
of that channel's poor angular fit. The total $\chi^2/ndf\simeq2.36$ remains
too large for a precision resonance determination.

The best solution found has

$$
M_{1670}=1.67660\ {\rm GeV},\qquad
\Gamma_{1670}=0.05221\ {\rm GeV},
$$

$$
M_{1660}=1.67171\ {\rm GeV},\qquad
\Gamma_{1660}=0.44465\ {\rm GeV}.
$$

The fitted $\Sigma(1660)$ width is much broader than the PDG-centered prior.
Together with the multiple final-$\chi^2$ basins, this shows that the data can
identify a strong P-wave component but cannot yet cleanly separate a physical
$\Sigma(1660)$ pole from the constant $P_{11}$ background. These numbers are
therefore effective model parameters, not a new $\Sigma(1660)$ measurement.

## Interpretation limits

This first version does not yet include:

- coupled-channel unitarity;
- polarization observables;
- experimental normalization nuisance parameters;
- correlated systematic uncertainties;
- explicit $\Lambda$ and additional $\Sigma$ poles;
- higher waves beyond D waves;
- Coulomb corrections;
- a no-pole likelihood-ratio comparison;
- profile-likelihood maps for the amplitude model;
- pseudo-data closure tests.

Differential cross sections alone do not determine all complex phases. The
current solution is therefore model dependent and may have conjugate or
Barrelet-like ambiguities.

## Planned update sequence

1. Add per-channel and per-momentum residual diagnostics.
2. Fit background-only and pole-removed variants and compare them with the two-pole model.
3. Perform pseudo-data closure tests using known injected amplitudes.
4. Add normalization nuisance parameters when systematic uncertainties are known.
5. Add only the partial waves required by residuals and information criteria.
6. Replace the phenomenological pole with a unitary K-matrix or coupled-channel form.
7. Convert external residues to the code convention and add correlated priors.
8. Only after the present pole content is stable, test an optional second D13 pole.

This page should be updated together with every change in amplitude convention,
wave content, prior definition or data treatment.
