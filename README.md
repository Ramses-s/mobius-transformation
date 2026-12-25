# A Möbius map of the upper half-disk

**English** · [Español](README.es.md)

How can a finite arc turn into an infinite ray? The map $w=(1-z)/(1+z)$ has a pole at $z=-1$, where the arc meets the diameter.

[Open the derivation and plots](mobius_transformation.ipynb)

## From the half-disk to the fourth quadrant

The arc maps to the negative imaginary ray and the diameter to the positive real ray. The interior point $z=i/2$ maps to $w=0.6-0.8i$.

Section 4 checks the geometry with NumPy. Of 1,000 samples on each curve, 874 on the arc and 833 on the diameter satisfy $|w|\leq5$. The cutoff keeps the region near the origin visible. Both rays extend beyond the plot.

## Run locally

Early examples include the pole and may trigger division warnings. The appendix contains two separate exercises on the complex logarithm and boundary conditions.

```bash
python -m pip install -r requirements.txt notebook
jupyter notebook mobius_transformation.ipynb
```
