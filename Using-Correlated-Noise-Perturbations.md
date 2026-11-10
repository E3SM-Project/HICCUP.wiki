# What is correlated noise?

"Correlated noise" (CN) is a way to create initial condition (IC) perturbations as an alternative to the standard "white noise" (WN). Normally we apply WN perturbations to the IC temperature field at run time with the EAM `pertlim` namelist option. However, it typically takes many days for the ensemble spread to grow large enough to be useful for ensemble boosting. I've wondered whether this slow growth happens because grid-scale noise gets "washed out", and whether a smoother perturbation field would avoid that. That was the motivation for adding a HICCUP workflow for CN.

The CN method starts with WN and filters out the higher spatial frequencies, leaving a smooth field with a specified length scale. The HICCUP method takes an existing IC file and creates a perturbed copy with `create_perturbed_file()`:

```python
smoother = hiccup.create_perturbed_file(input_file, output_file,
                                        var_list=var_list,
                                        spatially_correlated=spatially_correlated,
                                        corr_length_km=corr_length_km,
                                        seed=member,
                                        smoother=smoother,
                                        clobber=True,
                                        verbose=True)
```

Call this function repeatedly with different seeds to create more variations of the perturbation field. A template script for creating CN perturbed copies of an IC file is here:

https://github.com/E3SM-Project/HICCUP/blob/main/template_hiccup_scripts/create_perturbed_ensemble.py

## How it works

For each variable in `var_list`, and separately for each vertical level, HICCUP takes four steps:

1. Draw independent Gaussian white noise at every grid column.
2. Smooth it with a Gaussian kernel whose width is set by `corr_length_km`, the approximate 1/e correlation length of the result. The kernel is a sparse matrix built from great-circle distances between columns, so it works on any unstructured (`ncol`) grid, including near the poles and across the dateline. The weights are normalized so that the filter preserves the mean.
3. Rescale the smoothed noise back to unit standard deviation, because smoothing reduces the variance.
4. Apply the noise to the field. By default the perturbation is additive, with a standard deviation of 1% of the variable's standard deviation. With `relative_amplitude` set, it is multiplicative instead: `x * (1 + relative_amplitude * noise)`.

A few details worth knowing:

* **Independent noise per variable.** Variables are perturbed in sequence from a single random-number stream, so each variable (and each level) gets independent noise. For example, the T and U perturbations are not correlated with each other.
* **Matching EAM `pertlim`.** EAM's `pertlim` multiplies T by `(1 + u)` where `u` is uniform on [-pertlim, pertlim]. The standard deviation of that is `pertlim/sqrt(3)`. To match a given `pertlim` with HICCUP, use `relative_amplitude = pertlim/sqrt(3)`.
* **White noise from HICCUP.** Setting `spatially_correlated=False` gives grid-point WN with the same amplitude options. This is how to make WN perturbations of variables that `pertlim` can't touch (U, V, Q, cloud water, ...).
* **Reuse the smoother.** Building the smoothing matrix is the expensive step, and larger `corr_length_km` means more neighbors. The function returns the matrix so it can be passed back in for the next member. The template script already does this.
* **Only the perturbed variables change.** The input file is copied, and only the perturbed variables are overwritten. Everything else in the file is left exactly as it was.
* **Cost.** Each member is a full copy of the IC file. In the experiment below each file was 2.3 GB at ne30np4 L80, and creating 140 members took about 30 minutes.

# Spoiler: take-away message

Here are the TL;DR conclusions:

* CN perturbations help the ensemble reach its full spread sooner, but only for sufficiently large perturbations.
* CN perturbations don't amplify ensemble extremes.
* A larger perturbation amplitude makes the spread grow faster.
* Perturbing variables other than temperature does not appear to add value.

# Is correlated noise useful?

The utility of this idea is not guaranteed, so I ran an experiment to see what the CN method can do relative to the traditional WN method. The experiment was designed to answer the following questions:

* Do CN perturbations lead to larger ensemble spread?
* Do CN perturbations lead to faster growth of ensemble spread?
* Does perturbing more variables have any value for ensemble boosting?
* How important is the size of the perturbation?

## Experiment design

The test case is the September 2022 California heat wave, which peaked around 2022-09-06.

| Setting | Value |
|---|---|
| Model | E3SM, `FSSP245` compset, `ne30pg2_r05_IcoswISC30E3r5` |
| Initial conditions | ERA5 atmosphere and NOAA OISST SST/sea ice via HICCUP, 2022-08-27 00Z |
| Run length | 20 days. The event peak falls around lead day 10 |
| Ensemble size | 30 members per ensemble, plus one unperturbed control (CTL) |
| Perturbation types | WN, CN with a 500 km correlation length (CN500), CN with 2000 km (CN2000) |

The perturbation types were crossed with three "sets" of perturbation amplitude and variables, for 9 ensembles in total:

| Set | Amplitude | Perturbed variables | How the WN ensemble was made |
|---|---|---|---|
| P1e-6 | pertlim = 1e-6 (typical default) | T | EAM `pertlim` at run time |
| P1e-2 | pertlim = 1e-2 | T | EAM `pertlim` at run time |
| P1e-2.MV | pertlim = 1e-2 | T, U, V, Q, CLDLIQ, CLDICE | HICCUP (`spatially_correlated=False`) |

In every set the CN ensembles were made with HICCUP using `relative_amplitude = pertlim/sqrt(3)`. That makes the CN and WN perturbations the same size, so any difference comes from the spatial structure alone. Each perturbed field was checked after creation: the relative standard deviation was within about 1% of the target, and the noise was uncorrelated across members.

**Diagnostic.** The analysis uses daily maximum 2 m temperature (TREFHT) averaged over California. The region is the 26 grid cells that overlap California and have a land fraction above 50%. Ocean cells were excluded because the fixed SST would artificially suppress the spread there. Spread is the standard deviation across members at each day. Confidence intervals come from bootstrap resampling of the members (1000 resamples, 90% level).

<img src="https://github.com/user-attachments/assets/523eaee7-ee13-4812-a555-d041fdece3cb" width="400" alt="California Cells for Statistics">

*Native grid cells used for regional statistics of the target eat wave event. Gray shaded cells are discarded because they contain more than 50% ocean.*

## Results: ensemble spread

![Ensemble spread](https://github.com/user-attachments/assets/5687c69a-8f60-4ced-aa1b-d050e94bdefd)

*Left column: daily-max TREFHT for every member (CTL in black). Right column: ensemble standard deviation on a log scale. Bottom row: all sets together, and the ratio of CN spread to WN spread.*

Ensemble spread (K) of California daily-max TREFHT, given as WN / CN500 / CN2000:

| Set | Day 1 | Day 5 | Day 10 |
|---|---|---|---|
| P1e-6 | 0.012 / 0.011 / 0.011 | 0.12 / 0.13 / 0.16 | 1.5 / 1.3 / 1.4 |
| P1e-2 | 0.044 / 0.18 / 0.32 | 0.19 / 0.60 / 0.52 | 1.7 / 2.0 / 1.9 |
| P1e-2.MV | 0.044 / 0.18 / 0.32 | 0.29 / 0.55 / 0.55 | 1.9 / 1.8 / 1.6 |

**Small perturbations (P1e-6): the noise structure doesn't matter.** WN, CN500 and CN2000 can't be told apart at any lead time, and the CN/WN ratio stays within its confidence interval of 1. At this amplitude the initial perturbation is far below the "noise floor" of the model's fast physics. Within hours the chaotic response of the model's own physics swamps whatever structure was put in, so every ensemble ends up on the same growth curve.

**Large perturbations (P1e-2): CN gives a head start.** CN spread is about 4–7× the WN spread at day 1 and about 2–3× through day 8. That difference is clearly outside the confidence intervals. After about day 9–10 all three converge to the same saturated spread. The CN curves look like the WN curve shifted earlier by about 2 days, rather than a faster growth rate. The two correlation lengths behave alike. CN2000 is slightly ahead for the first day or two, but after that 500 km and 2000 km are equivalent.

Part of the early CN advantage likely comes from how the spread is measured. Averaging over a region cancels out much of the grid-scale WN, but not the large-scale CN. The WN spread also dips from day 0 to day 1, which suggests that the model damps grid-scale noise quickly. A spread measured at individual grid points would show how much of the CN advantage is real.

**Bigger perturbations grow the spread faster.** Comparing P1e-6 with P1e-2 (bottom-left panel), the larger perturbation starts the spread 1–2 orders of magnitude higher. It also reaches the saturated level a few days sooner, for both WN and CN. By about day 10 everything converges regardless of amplitude.

**Perturbing more variables adds nothing (P1e-2.MV).** The idea behind perturbing U, V, moisture and cloud water was this: below the Rossby radius (roughly 1000 km), a temperature anomaly that isn't balanced by the winds is quickly carried away by gravity waves, while wind perturbations persist. If that were limiting the T-only perturbations, perturbing winds and moisture as well should have helped. In practice P1e-2.MV matches the T-only P1e-2 set at every lead time, for both WN and CN.

## Results: does CN produce a warmer extreme?

For ensemble boosting the real question is whether a method produces hotter members, not just more spread. For each member I took the peak of the California daily-max TREFHT over lead days 8–14, which covers the event.

![Ensemble mean and max](https://github.com/user-attachments/assets/d3307ae3-099e-4554-ba88-06e4be053ced)

*Left: ensemble mean with 90% CI. Middle: ensemble max (the single hottest member on each day). Right: the event peak of each member, with the box showing the quartiles, the diamond the mean, and the dashed line the CTL peak.*

Event peak (K) of California daily-max TREFHT over lead days 8–14. The CTL peak is 306.9 K.

| Set | WN mean | CN500 − WN (90% CI) | CN2000 − WN (90% CI) | Hottest member: WN / CN500 / CN2000 |
|---|---|---|---|---|
| P1e-6 | 306.6 | −0.45 (−0.99, +0.16) | −0.68 (−1.19, −0.18) | 308.7 / 308.4 / 308.1 |
| P1e-2 | 306.1 | −0.27 (−0.93, +0.36) | −0.07 (−0.68, +0.54) | 309.1 / 308.9 / 308.1 |
| P1e-2.MV | 305.7 | +0.00 (−0.51, +0.51) | +0.40 (−0.08, +0.92) | 307.7 / 308.4 / 308.0 |

* **The mean peaks are the same.** The CN−WN differences are small and mixed in sign. Only one of the six intervals excludes zero, and it shows a cooler result in the P1e-6 set, where CN and WN are otherwise identical. With six comparisons, one is expected to look significant by chance.
* **The hottest members are similar.** Every ensemble produces members 1–2 K hotter than the control, and no method is consistently hotter. The ensemble max is a single member, so it is a noisy statistic.
* **Most members peak below the control.** Ensemble mean peaks sit 0.3–1.2 K below CTL. The control's sharp peak around day 11 appears to be a fortunate trajectory that the perturbed runs tend to smear out.

## Practical recommendations

* If you need the ensemble to reach its full spread early (for example, for an event 3–8 days after initialization), use a large perturbation amplitude. CN gives an extra head start of about 2 days at that amplitude.
* For events 10 or more days out, the choice of method doesn't matter much. By then all ensembles have converged to the same spread.
* Perturbing T alone is enough. Adding U, V and water species didn't change the results.
* Don't expect CN to make the extremes hotter. To get more extreme members, the better options are a larger ensemble or picking members by their state partway through the run.