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

## Shape-sharing tests

Two simultaneous fits are performed at every order.

### All-channel common shape

All datasets share the same ratios,

$$
r_{A,\ell}=r_{B,\ell}=r_{C,\ell}=r_{D,\ell}.
$$

Only $N_A,N_B,N_C,N_D$ differ.

### Decay-mode shapes

A and C share the $\Lambda(1405)\pi$ ratios, while B and D share the
$\Sigma\pi$ ratios,

$$
r_{A,\ell}=r_{C,\ell}=r_{\Lambda(1405)\pi,\ell},
$$

$$
r_{B,\ell}=r_{D,\ell}=r_{\Sigma\pi,\ell}.
$$

This is only a test of whether the normalized angular distributions differ by
decay mode. It is not a hypothesis about one or two resonances.

## Current order scan

| Shape sharing | Order | $\chi^2$/ndf | AIC | BIC |
|---|---:|---:|---:|---:|
| All-channel | 0 | 382.49/42 | 390.49 | 397.81 |
| All-channel | 1 | 330.21/41 | 340.21 | 349.35 |
| All-channel | 2 | 227.39/40 | 239.39 | 250.36 |
| All-channel | 3 | 213.24/39 | 227.24 | 240.04 |
| Decay-mode | 0 | 382.49/42 | 390.49 | 397.81 |
| Decay-mode | 1 | 291.41/40 | 303.41 | 314.38 |
| Decay-mode | 2 | 206.40/38 | 222.40 | 237.03 |
| Decay-mode | 3 | 156.99/36 | 176.99 | 195.27 |

Both information criteria prefer $P_0+P_1+P_2+P_3$ and favor separate
decay-mode shapes over a single common shape. At $L=3$ the improvement is

$$
\Delta\chi^2=213.24-156.99=56.25
$$

for three additional shape coefficients.

However, even the best tested model has $\chi^2/ndf\simeq4.36$. A cubic
Legendre expansion with decay-mode sharing is therefore not an adequate final
description. The strong forward structure may require higher orders, a
different angular basis, acceptance treatment, or a physical production
amplitude. The order scan should be used as a diagnostic for that next step.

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
amplitude must reproduce. A genuine common-pole fit requires production data
in both invariant mass and production angle,

$$
\frac{d^2N_f}{dm\,d\cos\theta_p},
$$

plus efficiency, resolution and background information. Only with that input
can the same $G_{1670}(m)$, $M_{1670}$ and $\Gamma_{1670}$ be fitted jointly
with the formation distributions.
