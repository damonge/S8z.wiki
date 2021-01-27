# Reference papers:
* DES 3x2pt: https://arxiv.org/pdf/1708.01530.pdf
* DES 5x2pt: https://arxiv.org/pdf/1810.02322.pdf
* DES galaxy clustering: https://arxiv.org/pdf/1708.01536.pdf
* DES comic shear: https://arxiv.org/pdf/1708.01538.pdf
* DES WL shape catalogs: https://arxiv.org/pdf/1708.01533.pdf
* Planck 2015 lensing: https://arxiv.org/pdf/1502.01591.pdf
* KV450 paper: https://arxiv.org/pdf/1812.06076.pdf

# Data repositories:
* DES Y1: https://des.ncsa.illinois.edu/releases/y1a1
* KV450: http://kids.strw.leidenuniv.nl/DR3/kv450data.php
* KV450 science products: http://kids.strw.leidenuniv.nl/cosmicshear2018.php

# Fiducial cosmology:
* ~~For the old Gaussian covariance matrix (note that we'll need to regenerate the Gaussian covariance so we compute both parts consistently - i.e. these numbers will change)~~:
  - ~~`Omega_c=0.2501, Omega_b=0.0479, h=0.685, sigma8=0.805, n_s=0.973`~~
* ~~For the new Gaussian covariance and the Non-Gaussian parts (sigma8, Omega_m and biases from DES 5x2pt Section V.C and Table II, respectively)~~:
  - ~~`Omega_b=0.0479, h=0.685, n_s=0.973, sigma8=0.821, Omega_m=0.260`~~
  - ~~`b1=1.41, b2=1.60, b3=1.60, b4=1.91, b5=1.96` (Linear galaxy biases)~~
* The final, correctly estimated, Gaussian covariance matrix have been computed with the fiducial cosmology of Planck 2018 in Table 2 of 1807.06209 (more details in `data_recompute_newfid.yml`):
  - `Omega_c=0.2640, Omega_b=0.0493, h=0.6736, n_s=0.9649, sigma8=0.8111`
  - `b1=1.48, b2=1.76, b3=1.78, b4=2.19, b5=2.23`
* The non-Gaussian part of the covariance matrix was computed with the same fiducial cosmology and the following biases:
  - `b1=1.41, b2=1.60, b3=1.60, b4=1.91, b5=1.96`
We had to increase the biases for the Gaussian part to match the amplitude of the BF power spectra (focusing on the bins that enter in the MCMC).

# Bandpowers
 * Linear first, then logarithmic: `[0, 30, 60, 90, 120, 150, 180, 210, 240, 272, 309, 351, 398, 452, 513, 582, 661, 750, 852, 967, 1098, 1247, 1416, 1608, 1826, 2073, 2354, 2673, 3035, 3446, 3914, 4444, 5047, 5731, 6508, 7390, 8392, 9529, 10821, 12288]`

# Power spectra
* Computed with `Cls/compute_cls_from_map_all.py`
* Galaxy clustering mask cut: 0.5

# Scale cuts
* Computed with `Cls/cls_scale_cuts.py`
* The lowest ell for the Cl's with the PLAcv field is `lmin = 8` as explained in Planck 2015 lensing paper.
* We have computed the upper scale cuts as the minimum ell that comes from `kmax = 0.1 h^-1 Mpc^-1` or a maximum relative difference between the Cl's computed with and without baryonic effects (`reldev = baryons/nobaryons - 1 > reldev_max`), except for the gc-gc Cls for which we chose the ell cut corresponding to kmax, and wl-wl for which we took the scale estimated by the contribution of the baryonic effects.
* If `reldev_max = 2%` the length of the Cl vector is `326` given by the following ell cuts:
  - gc0 - X: [0, 145]
  - gc1 - X: [0, 225]
  - gc2 - X: [0, 298]
  - gc3 - X: [0, 371]
  - gc4 - X: [0, 435]
  - wl0 - wl0: [0, 101]
  - wl0 - wl1: [0, 115]
  - wl0 - wl2: [0, 129]
  - wl0 - wl3: [0, 137]
  - wl1 - wl1: [0, 135]
  - wl1 - wl2: [0, 156]
  - wl1 - wl3: [0, 167]
  - wl2 - wl2: [0, 188]
  - wl2 - wl3: [0, 207]
  - wl3 - wl3: [0, 235]
  - wl0 - PLAcv: [8, 172]
  - wl1 - PLAcv: [8, 210]
  - wl2 - PLAcv: [8, 263]
  - wl3 - PLAcv: [8, 325]
* If `maxreldev = 5%` the length of the Cl vector is `380` given by the new modified ell cuts:
  - wl0-wl0: [0, 178]
  - wl0-wl1: [0, 203]
  - wl0-wl2: [0, 228]
  - wl0-wl3: [0, 241]
  - wl1-wl1: [0, 238]
  - wl1-wl2: [0, 274]
  - wl1-wl3: [0, 294]
  - wl2 -wl2: [0, 328]
  - wl2-wl3: [0, 361]
  - wl3-wl3: [0,410]
  - wl0-PLAcv: [8, 303]
  - wl1-PLAcv: [8, 366]
  - wl2-PLAcv: [8, 452]
  - wl3-PLAcv: [8, 560]

# Main equations
* Clustering: <img src="https://render.githubusercontent.com/render/math?math=\delta=\frac{N_p}{\bar{N}_p w_p} -1">, with <img src="https://render.githubusercontent.com/render/math?math=\bar{N}=\frac{\sum_p N_p}{\sum_p w_p}">.

* Shear: DES sample has a non-zero mean ellipticity
<img src="https://render.githubusercontent.com/render/math?math=\langle%20e_\alpha\rangle%20\sim%2010^{-4}"> [1708.01533]. The ellipticity components maps are obtained by <img src="https://render.githubusercontent.com/render/math?math=e_\alpha%20(p)%20=%20\left[\frac{(we_\alpha)(p)}{w(p)}-\langle%20e_\alpha%20\rangle_{z_i}\right]\frac{1}{1%2B\langle%20m%20\rangle}">.

Note that now the mean is removed when the maps are generated, so they have 0 mean ellipticity.