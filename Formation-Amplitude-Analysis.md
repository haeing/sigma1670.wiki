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
  ├── I=0: S01 and D03
  └── I=1: S11 and D13
                  └── energy-dependent Sigma(1670) pole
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
  └── optional Kamano mass/width Gaussian prior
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

The charged and neutral masses are therefore not averaged when calculating the
observable phase-space factor.

## Partial-wave convention

For spin-zero meson scattering from a spin-1/2 baryon, the non-spin-flip and
spin-flip amplitudes are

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
| 0 | $D_{03}=T^0_{2-}$ | Complex constant background |
| 1 | $S_{11}=T^1_{0+}$ | Complex smooth background |
| 1 | $D_{13}=T^1_{2-}$ | Complex background plus $\Sigma(1670)$ pole |

With only S and D waves,

$$
F^I=T^I_S+2T^I_D P_2(\cos\theta),
$$

$$
G^I=-T^I_D P_2^1(\cos\theta).
$$

The constant imaginary part of $S_{01}$ is fixed to zero. This chooses the
otherwise unobservable overall amplitude phase.

## Smooth backgrounds

The S-wave backgrounds are expanded around $W_0=1.67$ GeV,

$$
z=\frac{W-W_0}{0.10\ {\rm GeV}}.
$$

The first implementation uses

$$
S_{01}(W)=a_0+a_1z+i\,a_2z,
$$

$$
S_{11}(W)=b_0+b_1z+i(c_0+c_1z).
$$

The $D_{03}$ and non-resonant $D_{13}$ backgrounds are complex constants.
This is a deliberately small model. Additional energy dependence or partial
waves should only be added after inspecting residuals and model-comparison
metrics.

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

## Kamano prior

The optional prior is

$$
\chi^2_{\rm prior}=
\left(\frac{M_R-1.669}{0.007}\right)^2+
\left(\frac{\Gamma_R-0.064}{0.012}\right)^2.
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
root -l -b -q 'fit-formation-amplitude.cc()'
```

The arguments are

```cpp
fit_formation_amplitude(numberOfStarts, useKamanoMassWidthPrior)
```

For example, a 64-start data-only fit is

```bash
root -l -b -q 'fit-formation-amplitude.cc(64,false)'
```

### Local-minimum diagnostics

Every multi-start trial is retained, including failed convergence attempts.
For each start the code stores

- convergence flag and Minuit status;
- $\chi^2_{\rm data}$ and $\chi^2_{\rm prior}$;
- fitted pole mass $M$;
- fitted width $\Gamma$.

The diagnostic PDF contains four views:

1. the distribution of final $\chi^2_{\rm total}$ values;
2. final $\chi^2$ versus start index;
3. the fitted solutions in the $M$--$\Gamma$ plane;
4. $\Delta\chi^2$ versus fitted mass.

The corresponding ROOT `TNtuple`, `multistart_trials`, preserves every trial
for later clustering or a larger ensemble study.

Multiple separated peaks in the final-$\chi^2$ distribution or separated
groups in the $M$--$\Gamma$ plane demonstrate competing local minima. Repeated
convergence to the same lowest basin increases confidence in that solution,
but a finite random multi-start ensemble cannot mathematically prove that it
is the global minimum. A targeted profile-likelihood scan and larger start
ensemble are still required for that claim.

## Outputs

The macro writes:

| File | Content |
|---|---|
| `Formation_Amplitude_Fit.pdf` | Cover page and all 57 fitted angular distributions |
| `Formation_Amplitude_Fit.root` | Parameters, errors, data graphs and model curves |
| `Formation_Amplitude_Fit_Summary.md` | Machine-readable fit summary in Markdown |
| `Formation_Amplitude_MultiStart.pdf` | Final-$\chi^2$ distribution and solution-basin plots |
| `Formation_Amplitude_MultiStart.root` | All trial results, graphs and `multistart_trials` ntuple |

## First 24-start result

With the Kamano mass/width prior enabled, the first implementation gives
approximately

$$
\chi^2_{\rm data}/ndf=3339.2/935,
\qquad
\chi^2_{\rm prior}=11.45.
$$

The lowest solution was reached independently from multiple starting points,
but other local minima were also found. The fit quality is substantially better
than the common-channel Legendre/Breit--Wigner model, but
$\chi^2/ndf\simeq3.6$ is still unacceptable for a precision amplitude
interpretation.

For the deterministic 24-start ensemble, the lowest total chi-square basin is

$$
\chi^2_{\rm total}=3350.65,
$$

and is reached by starts 6, 17 and 20. A nearby competing basin occurs around
$\chi^2_{\rm total}=3361.47$, while several higher basins populate the range
from roughly 3391 to 3513. This is direct evidence that the likelihood has
multiple local minima. The repeated lowest solution is the best basin found so
far, not a proof of the absolute global minimum.

The initial pole solution is near

$$
M_R\simeq1.6515\ {\rm GeV},\qquad
\Gamma_R\simeq0.0913\ {\rm GeV},
$$

which is in tension with the Kamano prior. This should be treated as evidence
that the minimal background/wave content or systematic-error treatment is
incomplete, not as a new pole measurement.

## Interpretation limits

This first version does not yet include:

- coupled-channel unitarity;
- polarization observables;
- experimental normalization nuisance parameters;
- correlated systematic uncertainties;
- explicit $\Lambda$ and other $\Sigma$ poles;
- P waves or higher waves;
- Coulomb corrections;
- a no-pole likelihood-ratio comparison;
- profile-likelihood maps for the amplitude model;
- pseudo-data closure tests.

Differential cross sections alone do not determine all complex phases. The
current solution is therefore model dependent and may have conjugate or
Barrelet-like ambiguities.

## Planned update sequence

1. Add per-channel and per-momentum residual diagnostics.
2. Fit a background-only model and compare it with the one-pole model.
3. Perform pseudo-data closure tests using known injected amplitudes.
4. Add normalization nuisance parameters when systematic uncertainties are known.
5. Add only the partial waves required by residuals and information criteria.
6. Replace the phenomenological pole with a unitary K-matrix or coupled-channel form.
7. Convert external residues to the code convention and add correlated priors.
8. Only after the one-pole model is stable, test an optional second D13 pole.

This page should be updated together with every change in amplitude convention,
wave content, prior definition or data treatment.
