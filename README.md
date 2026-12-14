# Worldline Monte Carlo for the Casimir Effect

Monte Carlo implementation of the **worldline algorithm** for computing Casimir interaction energies of a massless scalar field with Dirichlet boundary conditions, following Gies & Klingmüller (2006).

Two geometries are studied:

- **Parallel plates**: a benchmark against the exact result.
- **Sphere above a plate**: a curved geometry where the proximity force approximation (PFA) breaks down.

## Method

In the worldline formalism the Casimir interaction energy becomes an average over closed random paths (worldlines):

$$
E_{\text{Casimir}} = -\frac{1}{2}\frac{1}{(4\pi)^2}\int_0^\infty \frac{dT}{T^3}\int d^3x_{\text{CM}}\,\left\langle \Theta_\Sigma\!\left[x_{\text{CM}} + \sqrt{T}\,y(\tau)\right]\right\rangle
$$

where $\Theta_\Sigma = 1$ if a loop touches **both** surfaces and $0$ otherwise. In practice:

1. Generate an ensemble of $n_L$ unit loops with $N$ points each using the **v-loop** algorithm.
2. Scale and translate each loop: $x = x_{\text{CM}} + \sqrt{T}\,y$.
3. Check which loops intersect both surfaces and integrate over $T$ and $x_{\text{CM}}$.
4. Estimate statistical errors with jackknife analysis.

## Results checked against

- **Plates:** $E/A = -\dfrac{\pi^2}{1440\,a^3}$ (Dirichlet scalar).
- **Sphere–plate:** PFA at small separations $a \ll R$.

## Usage

```bash
git clone https://github.com/<user>/<repo>.git
cd <repo>
pip install numpy scipy matplotlib
jupyter notebook
```

## Reference

H. Gies and K. Klingmüller, *Worldline algorithms for Casimir configurations*, Phys. Rev. D **74**, 045002 (2006). [arXiv:quant-ph/0605141](https://arxiv.org/abs/quant-ph/0605141)

---

Course project for *Física Estadística Computacional*, Universidad de Costa Rica. Author: Matías Machado Garro.
