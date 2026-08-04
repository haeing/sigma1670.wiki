## Purpose

The code performs a **global fit** to the differential cross sections of
the formation reaction

$$
K^-p \rightarrow \Sigma(1670)\rightarrow\Sigma\pi
$$

using multiple beam momenta and three charge channels simultaneously.

The fitted datasets are

* $\Sigma^+\pi^-$
* $\Sigma^-\pi^+$
* $\Sigma^0\pi^0$

at three beam momenta: (should be updated to every momenta!!)

* 740 MeV/c
* 637 MeV/c
* 475 MeV/c

Therefore the fit simultaneously describes **9 angular distributions**.

# Differential Cross Section Model

The differential cross section is expanded as

$$
\frac{d\sigma}{d\Omega}(s,\cos\theta)=\sum_{L=0}^{4}A_L(s)P_L(\cos\theta).
$$

where $P_L$ are Legendre polynomials.

# Breit-Wigner Model

The resonance is represented by

$$
BW(s)=\frac{1}{M^2-s-iM\Gamma}.
$$

The implemented quantity is

$$
|BW|^2=\frac1{(M^2-s)^2+(M\Gamma)^2}.
$$

**Note**

The present implementation is a constant-width Breit--Wigner. No $D$-wave barrier factor or energy-dependent width is included.


# Energy Dependence of Legendre Coefficients

The coefficients are modeled as

$$
A_0=B_{00}+B_{01}(s-s_0)+K_{10}|BW|^2,
$$

$$
A_1=J_1\,\mathrm{Re}(BW),
$$

$$
A_2=C_{20}+C_{21}(s-s_0)+K_{12}|BW|^2,
$$

$$
A_3=J_3\,\mathrm{Re}(BW),
$$

$$
A_4=D_{40}+K_{14}|BW|^2.
$$

where

$$
s_0=(1.67\ {\rm GeV})^2.
$$

Interpretation:

* Even moments ($A_0,A_2,A_4$) contain resonance intensity.
* Odd moments ($A_1,A_3$) phenomenologically describe interference.


# Physical Picture

The model corresponds approximately to

$$
\mathcal A=\mathcal A_{\rm bg}+BW(s)\mathcal A_R.
$$

Then

$$
|\mathcal A|^2=|\mathcal A_{\rm bg}|^2+|BW|^2|\mathcal A_R|^2+2\mathrm{Re}\left[BW\mathcal A_R\mathcal A_{\rm bg}^*\right].
$$

The code parameterizes this behavior directly through the Legendre coefficients.


# Global χ²

For every channel, beam momentum, and angular point,

$$
\chi^2=\sum\left(\frac{y_i-y_{\rm model}}{\sigma_i}\right)^2.
$$

The fit minimizes one common χ² using a shared parameter set.


# Free Parameters
|Parameter|Meaning|
|-|-|
|M|resonance mass|
|Γ|resonance width|
|K10,K12,K14|resonance strength in even Legendre moments|
|B00,B01|background for A0|
|C20,C21|background for A2|
|D40|background for A4|
|J1,J3|odd-moment interference|
|r|currently unused|

# To be modified

* `r` is not used.
* Constant-width BW only.
* No Blatt-Weisskopf factor.
* No explicit $D_{13}$ helicity amplitude.
* Same model shared by all charge channels.
* No positivity constraint on $d\sigma/d\Omega$.

# 11. Physics Interpretation

This code does not directly fit a $D_{13}$ amplitude.

Instead it fits the energy dependence of the Legendre moments using a resonance-like Breit--Wigner plus smooth background. The resonance interpretation is therefore phenomenological. A future improvement would replace the Legendre parameterization with

$$
\mathcal M=\sum_{\lambda_i,\lambda_f}T^J_{\lambda_i,\lambda_f}(W)d^J_{\lambda_i,\lambda_f}(\theta)
$$

and derive the Legendre moments from the amplitude itself.

