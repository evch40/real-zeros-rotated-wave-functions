# Reproducing the calculations

Run these commands from the repository root with Python 3.12. The [requirements file](../requirements.txt) records the versions used for the calculations and plot. The scripts need no experimental data or network access once the packages are installed.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python verification/check.py
mkdir -p build
(cd build && python ../verification/figure.py)
```

On Windows, activate the environment with `.venv\Scripts\activate`. The last command above runs the figure script in a separate output directory to preserve the supplied PDF.

## Interpreting the checks

[check.py](check.py) uses assertions. Run Python with optimization disabled. A successful run ends with:

```text
Centered bin: Gaussian lower bound > 0.000415, errors < 0.00405 and 0.00670.
```

| Calculation | Scope |
| --- | --- |
| Rotating roots | Verifies the quadratic example and the conditions for transverse crossings. |
| Hermite identities | Tests polynomial identities for degrees 1 through 12. The general proofs are in the paper. |
| Detector model | Checks algebraic bounds and the tolerance factors in [Supplement.tex](../paper/Supplement.tex). Keep this file in place when running the checks. |
| Sampling | Bounds the two binomial tails by integer comparisons. The script evaluates a general estimate for 2,400,000 trials and then the sharper centered-bin estimate for 100,000 trials used in the paper. |

For the centered bin, the energy bound is one mean photon, the half-width is 0.05, and the readout variance is 0.0005. At most 25 hits in 100,000 independent trials leads to rejection of the Gaussian-mixture hypothesis. These are model predictions. The calculation establishes a sufficient sample size without claiming optimality.

## Figure 1

[figure.py](figure.py) evaluates the two analytic root trajectories at L = 2. The output is `build/crossings.pdf`. One imaginary part vanishes twice and the other six times over a full turn, counting the initial angle only once. The lower panel scales the ordinate by 1,000.
