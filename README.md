# gradient-descent-from-scratch

Full-batch gradient descent, stochastic gradient descent and gradient descent with momentum, implemented by hand for linear regression, with animated contour plots of each optimiser's path.

## Notebooks

| Notebook | What it covers |
|---|---|
| `01_gd_sgd_momentum.ipynb` | Full-batch GD, SGD and both with momentum on two synthetic datasets; steps needed to reach within ε = 0.001 of the true minimiser; loss curves and contour animations showing the gradient, the parameters and the momentum vector |
| `02_feature_scaling.ipynb` | Full-batch GD on a badly scaled feature, before and after z-score normalisation |

## Convergence animations

### Dataset 1

| Full batch | Full batch with momentum |
|---|---|
| ![](figures/Dataset1_FB_GD_animation.gif) | ![](figures/Dataset1_FB_MGD_animation.gif) |

| Stochastic | Stochastic with momentum |
|---|---|
| ![](figures/Dataset1_SGD_animation.gif) | ![](figures/Dataset1_SDG_M_animation.gif) |

### Dataset 2

| Full batch | Full batch with momentum |
|---|---|
| ![](figures/Dataset2_FB_GD_animation.gif) | ![](figures/Dataset2_FB_MGD_animation.gif) |

| Stochastic | Stochastic with momentum |
|---|---|
| ![](figures/Dataset2_SGD_animation.gif) | ![](figures/Dataset2_SDG_M_animation.gif) |

## Run it

```bash
pip install numpy pandas matplotlib torch
```

Running notebook 01 regenerates the frames under `figures/Dataset*/` (ignored by git) and the GIFs.
