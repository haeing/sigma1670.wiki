# Production Legendre Analysis

## Status

`production/production-fit.cc` performs a simultaneous Legendre-order analysis
of the four Timmermans production-angle distributions. The observable is
$x=\cos\theta_p$, with the target-proton direction used as the reference for
the $\Sigma(1670)$ production angle in the overall center-of-mass frame.

This fit is deliberately phenomenological. It first determines how much
angular structure the data require before introducing a dynamical production
mechanism.

## Input data

The macro reads 46 points from `data/Sigma1670PlusPiMinus.root`.

| Dataset | Decay mode | Final state | Points |
|---|---|---|---:|
| A | $\Lambda(1405)\pi$ | $\Sigma^+\pi^-\pi^+\pi^-$ | 7 |
| B | $\Sigma\pi$ | $\Sigma^0\pi^+\pi^-$ | 17 |
| C | $\Lambda(1405)\pi$ | $\Sigma^-\pi^+\pi^+\pi^-$ | 10 |
| D | $\Sigma\pi$ | $\Sigma^+\pi^0\pi^-$ | 12 |

## Connection to formation

The macro reads the common $I=1$, $D_{13}$ information from
`formation/Formation_Amplitude_Fit.root`,

$$
M_{1670}=1.67660\pm0.00231\ {\rm GeV},
$$

$$
\Gamma_{1670}=0.05221\pm0.00549\ {\rm GeV}.
$$

These are stored in the production output as formation metadata. They are not
floated in the production angular fit because the present graphs contain no
$\Sigma\pi$ or $\Lambda(1405)\pi$ invariant-mass axis. After integration over
the selected resonance region, the propagator and decay coupling are absorbed
into the independent dataset normalizations.

## How the decay modes are related

If the four samples contain the same produced $\Sigma(1670)$ state and
production and decay factorize, the event amplitude may first be written as

$$
\mathcal M_f(\theta_p,\Omega_d,m)=
P(\theta_p)G_{1670}(m)D_f(\Omega_d).
$$

Here $P$ is the common production amplitude, $G_{1670}$ is the
formation-constrained propagator and $D_f$ is the decay-mode-dependent
amplitude. With
complete decay-angle integration and uniform acceptance,

$$
\frac{dN_f}{d\cos\theta_p}=C_f|P(\theta_p)|^2,
$$

so the normalized production-angle distributions must be identical. The
decay mode then changes only $C_f$, which includes the branching fraction,
phase space, efficiency and sample normalization.

Consequently, a measured difference between the normalized A/C and B/D
shapes must not immediately be interpreted as a decay-dependent production
vertex. It can arise from polarization and decay-angle correlations,
acceptance, background, interference, or contamination by a nearby state.

### Spin-density-matrix description

Because $\Sigma(1670)$ has $J^P=3/2^-$, its production is more generally
described by a helicity density matrix $\rho_{\lambda\lambda'}$. After decay
and reconstruction, the one-dimensional yield is

$$
\frac{dN_f}{dx}=N_f
\sum_{\lambda,\lambda'}
\rho_{\lambda\lambda'}(x)
R^f_{\lambda\lambda'}(x),
\qquad x=\cos\theta_p.
$$

The production matrix $\rho$ is common to every decay mode. The response
$R^f$ contains the decay helicity amplitudes, phase space, event selection and
detector efficiency. For complete angular coverage,

$$
R^f_{\lambda\lambda'}\propto
\mathcal B_f\delta_{\lambda\lambda'},
$$

and the common normalized production shape is recovered. With nonuniform
acceptance, different decay analyzers project the same $\rho$ differently and
can generate different observed $\cos\theta_p$ shapes.

### Different decay partial waves

Angular momentum and parity imply different lowest decay waves for the two
samples. For

$$
\Sigma(1670)(3/2^-)\rightarrow\Sigma(1/2^+)\pi(0^-),
$$

parity requires even $L$, and $J=3/2$ excludes $L=0$. The lowest contribution
is therefore

$$
\Sigma(1670)\rightarrow\Sigma\pi:\qquad L=2\quad\text{(D wave)}.
$$

For

$$
\Sigma(1670)(3/2^-)\rightarrow\Lambda(1405)(1/2^-)\pi(0^-),
$$

parity requires odd $L$, so the lowest contribution is

$$
\Sigma(1670)\rightarrow\Lambda(1405)\pi:
\qquad L=1\quad\text{(P wave)}.
$$

Thus the $\Lambda(1405)\pi$ and $\Sigma\pi$ modes are intrinsically different
spin analyzers even when the underlying $\Sigma(1670)$ production amplitude is
the same. The subsequent $\Lambda(1405)\rightarrow\Sigma\pi$ decay and its
selection can add another mode-specific response.

## Legendre model

For dataset $i$ and maximum order $L$,

$$
Y_i(x)=N_i\left[P_0(x)+\sum_{\ell=1}^{L}r_{g(i),\ell}P_\ell(x)\right],
$$

where $N_i>0$ is fitted through $N_i=e^{n_i}$. Thus
$r_{g(i),\ell}=a_\ell/a_0$ describes the normalized angular shape and each
dataset retains its own yield normalization.

The code fits $L=0,1,2,3$ and overlays all four orders on the same panels.
This is a Legendre expansion of the differential yield, not a complex
partial-wave amplitude. In particular, a coefficient $a_\ell$ should not be
identified one-to-one with an orbital-angular-momentum amplitude.

## Single-resonance sufficiency tests

Two nested single-resonance fits are performed at every order. Their purpose
is to distinguish failure of strict factorization from failure of the known
$\Sigma(1670)$ hypothesis itself.

### S0: one Sigma(1670), strict factorization

All datasets share the same ratios,

$$
r_{A,\ell}=r_{B,\ell}=r_{C,\ell}=r_{D,\ell}.
$$

Only $N_A,N_B,N_C,N_D$ differ.

S0 represents one known $\Sigma(1670)$ with production and decay fully
factorized after angular integration. It is the strictest version of the
single-resonance hypothesis.

### S1: one Sigma(1670), effective decay responses

A and C share the $\Lambda(1405)\pi$ ratios, while B and D share the
$\Sigma\pi$ ratios,

$$
r_{A,\ell}=r_{C,\ell}=r_{\Lambda(1405)\pi,\ell},
$$

$$
r_{B,\ell}=r_{D,\ell}=r_{\Sigma\pi,\ell}.
$$

This is only a test of whether the normalized angular distributions differ by
decay mode. It is not a hypothesis about one or two resonances, and the fitted
$r_{f,\ell}$ are observed effective coefficients rather than separate
production amplitudes.

S1 still contains the same single known $\Sigma(1670)$. Its additional
coefficients represent the combined effect of the P-wave and D-wave decay
analyzers, acceptance and channel-dependent background. Without a simulated
response, these contributions cannot be separated.

At the current one-dimensional level it is useful to interpret them as

$$
r^{\rm obs}_{f,\ell}
=r^{\rm prod}_{\ell}+\delta r^{\rm response}_{f,\ell}
+\delta r^{\rm background}_{f,\ell}.
$$

The present ROOT graphs cannot separately determine these three terms. The
all-channel fit corresponds to setting both corrections to zero; the
decay-mode fit permits their combined effect to differ between the two decay
modes.

## Current order scan

| Model | Order | $\chi^2$/ndf | Goodness $p$ | AIC | BIC |
|---|---:|---:|---:|---:|---:|
| S0 | 0 | 382.49/42 | $1.7\times10^{-56}$ | 390.49 | 397.81 |
| S0 | 1 | 330.21/41 | $7.3\times10^{-47}$ | 340.21 | 349.35 |
| S0 | 2 | 227.39/40 | $4.7\times10^{-28}$ | 239.39 | 250.36 |
| S0 | 3 | 213.24/39 | $7.1\times10^{-26}$ | 227.24 | 240.04 |
| S1 | 0 | 382.49/42 | $1.7\times10^{-56}$ | 390.49 | 397.81 |
| S1 | 1 | 291.41/40 | $6.4\times10^{-40}$ | 303.41 | 314.38 |
| S1 | 2 | 206.40/38 | $5.0\times10^{-25}$ | 222.40 | 237.03 |
| S1 | 3 | 156.99/36 | $4.7\times10^{-17}$ | 176.99 | 195.27 |

Both information criteria prefer $P_0+P_1+P_2+P_3$ and favor separate
decay-mode shapes over a single common shape. At $L=3$ the improvement is

$$
\Delta\chi^2=213.24-156.99=56.25
$$

for three additional shape coefficients.

The nested-test probability for this improvement is approximately

$$
p(\Delta\chi^2;3)=3.7\times10^{-12}.
$$

Therefore the strict S0 factorization of the observed one-dimensional shapes
is strongly rejected. This does not reject one known $\Sigma(1670)$: S1 is
also a single-resonance model and permits its two decay modes to project the
common production polarization differently.

However, even the best tested model has $\chi^2/ndf\simeq4.36$. A cubic
Legendre expansion with decay-mode sharing is therefore not an adequate final
description, with a goodness probability of only about
$4.7\times10^{-17}$. The strong forward structure may require higher orders, a
different angular basis, acceptance treatment, or a physical production
amplitude. The order scan should be used as a diagnostic for that next step.

The conclusion from the current data is consequently:

1. one $\Sigma(1670)$ with identical observed normalized shapes is
   insufficient;
2. one $\Sigma(1670)$ with unconstrained effective decay responses is not yet
   adequately described by the cubic Legendre model;
3. an additional resonance is not identifiable from this result because its
   effect is degenerate with decay response and background in mass-integrated
   one-dimensional data.

## Running and outputs

Run from `production/`:

```bash
root -l -b -q -e '.L production-fit.cc+' -e 'production_fit(12);'
```

| File | Content |
|---|---|
| `production-fit.pdf` | Cover, all-channel order comparison and decay-mode order comparison |
| `production-fit.root` | Formation metadata and every fitted order, parameter, dataset and curve |
| `production-fit-summary.md` | AIC/BIC, coefficients, errors and dataset-level $\chi^2$ |

## Next connection step

The Legendre scan identifies the angular complexity that a later production
amplitude must reproduce. The next physically controlled model should share
one production density matrix and use a mode-dependent decay/acceptance
response,

$$
N^{\rm pred}_{f,b}=
\sum_{\lambda,\lambda'}
\int_{b}d\Phi\,
\epsilon_f(\Phi)
\rho_{\lambda\lambda'}(\theta_p)
D^f_{\lambda}(\Omega_d)D^{f*}_{\lambda'}(\Omega_d).
$$

The $\Sigma\pi$ response should use the D-wave decay amplitude and the
$\Lambda(1405)\pi$ response the P-wave decay amplitude, including the
subsequent $\Lambda(1405)$ decay. Detector simulation is then used to build
the response matrices. This construction tests whether one common production
matrix can explain both observed shapes without assigning a different
production mechanism to each decay mode.

Before that response is available, an intermediate hierarchical Legendre
model can be used,

$$
r_{f,\ell}=r^{\rm prod}_{\ell}+\delta r_{f,\ell},
$$

with Gaussian penalties on $\delta r_{f,\ell}$. The common
$r^{\rm prod}_{\ell}$ represents the shared shape, while the constrained
$\delta r_{f,\ell}$ quantifies the minimum decay-mode distortion required by
the data. This remains phenomenological and cannot replace an
efficiency-folded helicity analysis.

A genuine common-pole fit additionally requires production data in both
invariant mass and production angle,

$$
\frac{d^2N_f}{dm\,d\cos\theta_p},
$$

plus multidimensional efficiency, resolution and background information. Its
event prediction has the schematic form

$$
N_{f,ij}=\mathcal L\int_{i,j}dm\,dx\,d\Omega_d\,
\epsilon_f(m,x,\Omega_d)\Phi_f
\left|P_{\lambda}(x)G_{1670}(m)D^f_{\lambda}(\Omega_d)
+B_f(m,x,\Omega_d)\right|^2.
$$

Only with that input can the same $G_{1670}(m)$, $M_{1670}$ and
$\Gamma_{1670}$ be fitted jointly with the formation distributions. A
$\Sigma(1660)\,P_{11}$ contribution should then be tested as a coherent
additional amplitude, not inferred only from different decay-mode Legendre
coefficients.
