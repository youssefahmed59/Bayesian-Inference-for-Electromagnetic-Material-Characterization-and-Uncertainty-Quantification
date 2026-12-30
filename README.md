# Measuring refractive index with terahertz pulses

[Open the notebook](./Bayesian_THz_Colab.ipynb) · [Read the report](./Bayesian%20Estimation%20of%20the%20Terahertz%20Refractive%20Index%20of%20Porous%20Polyethylene%20%281%29.pdf) · [View the slides](./Bayesian_THz_Visual.pptx)

One pulse traveled through air. The other passed through a 2.56 mm pellet of porous polyethylene. The second pulse arrived later. How much can that delay tell us about the material?

We reanalyzed terahertz time-domain measurements from the Cambridge dataset. In the frequency domain, the slope of the unwrapped phase difference gives the refractive index. Fitting an intercept also lets the model absorb a constant phase offset.

## How precise is the estimate?

Across 0.5–2.5 THz, the posterior mean was **1.459952**, with a **95% credible interval of 1.459570–1.460335** under the fitted model.

Neighboring frequency bins share information. Treating every bin as an independent observation could make the uncertainty look too small, so the fit used 11 frequencies spaced 0.20 THz apart. The interval describes uncertainty in the fitted slope for the assumed sample thickness.

## Follow the calculation

Run the notebook from the first cell to restore the data. Steps 3–4 show the delay in time and phase. Steps 6–8 turn the phase slope into a Student-t posterior. Step 10 checks how the independence assumption affects the result.
