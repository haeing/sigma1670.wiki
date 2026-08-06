# Production Amplitude Analysis

## Status

This page documents the hierarchical production-angle fit implemented in
`production/production-fit.cc`. It connects the Timmermans production data to
the $\Sigma(1670)$ formation result without pretending that the present
one-dimensional production data can measure the pole again.

## Input and reaction

The macro reads all four `TGraphErrors` objects from
`data/Sigma1670PlusPiMinus.root`. They contain 46 weighted-yield points at a
$K^-$ beam momentum of 4.2 GeV/c.

| Dataset | Decay mode | Reconstructed final state | Points |
|---|---|---|---:|
| A | $\Lambda(1405)\pi$ | $\Sigma^+\pi^-\pi^+\pi^-$ | 7 |
| B | $\Sigma\pi$ | $\Sigma^0\pi^+\pi^-$ | 17 |
| C | $\Lambda(1405)\pi$ | $\Sigma^-\pi^+\pi^+\pi^-$ | 10 |
| D | $\Sigma\pi$ | $\Sigma^+\pi^0\pi^-$ | 12 |

The fitted coordinate is $x=\cos\theta_p$, where the production angle is
defined using the target-proton direction and the $\Sigma(1670)$ direction in
the overall center-of-mass frame.

## Connection to formation

The production macro reads `formation/Formation_Amplitude_Fit.root` and records
the common $I=1$, $D_{13}$ state,

$$
M_{1670}=1.67660\pm0.00231\ {\rm GeV},
$$

$$
\Gamma_{1670}=0.05221\pm0.00549\ {\rm GeV}.
$$

These values are fixed physics metadata in the present fit. The Timmermans
ROOT file contains angular yields integrated over the selected resonance mass
region, rather than $d^2N/(dm\,d\cos\theta_p)$. Consequently the propagator
factor is absorbed into each dataset normalization and $M_{1670}$ and
$\Gamma_{1670}$ cannot be identified from these graphs alone.

This is therefore a formation-informed production-shape test, not yet a full
joint formation--production likelihood.

## Production amplitude

The phenomenological production amplitude is a coherent forward and backward
sum,

$$
P_f(x)=F(x)+r_f e^{i\phi_f}B(x),
$$

with

$$
F(x)=\exp\left[\frac{b_F}{2}(x-1)\right],
$$

$$
B(x)=\exp\left[-\frac{b_B}{2}(x+1)\right].
$$

The prediction for dataset $i$ is

$$
N_i(x)=e^{n_i}\left|P_{f(i)}(x)\right|^2.
$$

The four $n_i$ are independent log normalizations. They absorb event count,
acceptance, branching fraction and the mass-integrated resonance factor.

The forward/backward decomposition is an economical production model. It is
not a partial-wave expansion in the $\Sigma(1670)$ decay angle and neither
component should be identified with a second resonance.

## Hypotheses

### H0: one common production shape

All four final states share $b_F$, $b_B$, $r$ and $\phi$. Only their
normalizations differ,

$$
P_A=P_B=P_C=P_D.
$$

This is the strict single-common-production-mechanism hypothesis discussed in
`Analysis.md`.

### H1: decay-mode-dependent production shapes

Datasets A and C share one relative amplitude, while B and D share another,

$$
P_A=P_C=P_{\Lambda(1405)\pi},
$$

$$
P_B=P_D=P_{\Sigma\pi}.
$$

The slopes $b_F$ and $b_B$ remain common. H1 adds only two parameters relative
to H0: a second $\log r$ and phase.

## Minimization

Both hypotheses use deterministic 32-start Minuit2/MIGRAD fits. Every tested
start converged to the same displayed minimum for both H0 and H1 in the
current run. This is reassuring for this small model, although it is not a
mathematical proof of a global minimum.

Run from `production/` with

```bash
root -l -b -q -e '.L production-fit.cc+' \
  -e 'production_fit(32);'
```

## Current result

| Hypothesis | $\chi^2$ | ndf | AIC | BIC |
|---|---:|---:|---:|---:|
| H0: common shape | 119.467 | 38 | 135.467 | 150.097 |
| H1: decay-mode shapes | 61.187 | 36 | 81.187 | 99.474 |

Thus

$$
\Delta\chi^2_{H0-H1}=58.28
$$

for two additional parameters. Both AIC and BIC strongly favor H1. The
per-dataset contributions are

| Dataset | H0 $\chi^2$ | H1 $\chi^2$ |
|---|---:|---:|
| A | 10.73 | 5.05 |
| B | 39.88 | 29.15 |
| C | 22.30 | 7.97 |
| D | 46.55 | 19.02 |

The result rejects identical normalized angular shapes for the
$\Lambda(1405)\pi$ and $\Sigma\pi$ decay samples within this model. It does not
by itself demonstrate an additional pole: decay-mode-dependent backgrounds,
acceptance and production dynamics can produce the same effect.

The H1 best fit places $b_B$ at its lower bound, approximately zero. This means
the nominal backward component is effectively angle-independent in the fitted
region. Together with $\chi^2/ndf\simeq1.70$, this indicates that the
two-exponential ansatz is still incomplete and its individual parameters
should not yet receive a detailed dynamical interpretation.

## Outputs

| File | Content |
|---|---|
| `production-fit.pdf` | Cover page followed by A--D data with H0 and H1 curves |
| `production-fit.root` | Formation metadata, named fit parameters, data and curves in H0/H1 directories |
| `production-fit-summary.md` | Numerical result and per-dataset $\chi^2$ |

## Requirements for a true joint fit

A common pole fit requires production data binned in both invariant mass and
production angle. The event prediction would then be

$$
N_{f,ij}=\mathcal L\int_{i,j}dm\,dx\,
\epsilon_f(m,x)\Phi_f(m,x)
\left|P_f(x)G_{1670}(m)g_f+B_f(m,x)\right|^2,
$$

and the minimized objective could be

$$
\chi^2_{\rm joint}=\chi^2_{\rm formation}+\chi^2_{\rm production}.
$$

That stage requires invariant-mass spectra or event-level data, efficiency and
resolution information, and channel-specific background models. Only then
should $M_{1670}$, $\Gamma_{1670}$ and consistently normalized decay couplings
be shared as fitted parameters.
