# Real zeros of rotated wave functions characterize non-Gaussian pure states

**Evyavan Choudhary** · Georgia Institute of Technology

[Manuscript](paper/RealZerosPRL.pdf) · [Supplemental material](paper/Supplement.pdf) · [Verification scripts](verification/) · [Lean proof](lean/RotationZeros.lean)

## Results

A pure state of one optical mode with finite mean photon number is Gaussian if and only if its quadrature probability density is strictly positive at every outcome and every angle. For a state of infinite stellar rank, zeros occur arbitrarily far into both tails as the angle varies.

For finite stellar rank, the phase winding of the rotated wave function at sufficiently large quadrature outcomes gives the rank exactly. Counting real crossings can give an ambiguous result. Even for arbitrarily large initial root separation, a state of rank two and a state of rank four can each exhibit eight crossings per rotation.

[Figure 1](paper/crossings.pdf) shows the rank-two example. One root crosses the real axis twice and the other six times.

## Reproducing the results

| Material | Contents |
| --- | --- |
| [Python checks](verification/README.md) | Symbolic identities, detector tolerances, binomial tail bounds and the script for Figure 1 |
| [Lean formalization](lean/README.md) | Real quadrature zeros for finite Hermite expansions, with the Lean toolchain and Mathlib revision pinned |
| [Manuscript source](paper/RealZerosPRL-source.zip) | REVTeX source and the compiled figure |
| [Supplement source](paper/Supplement.tex) | Measurement model, finite-resolution bounds and sampling calculations |

The statistical example uses a specified noise model and exact probability bounds. No experimental data were collected. The infinite-rank argument, crossing counts and statistical guarantees are established by the written proofs. The [verification guide](verification/README.md) distinguishes the two sample sizes reported by the script.

To rebuild both documents, install REVTeX 4.2 and pdfLaTeX, then run:

```sh
cd paper
for file in RealZerosPRL Supplement; do
  for pass in 1 2 3; do
    pdflatex -halt-on-error -interaction=nonstopmode "$file.tex" || exit 1
  done
done
```

## Citation and provenance

E. Choudhary, *Real zeros of rotated wave functions characterize non-Gaussian pure states*, research manuscript (2026).

[Software snapshot cited in reference 11](https://github.com/evch40/real-zeros-rotated-wave-functions/tree/054b901a88a7af843cac8670f70f12532ecb6ae2/verification) · [Software citation metadata](CITATION.cff)

The [original proof dated December 16, 2026](https://github.com/evch40/Math-Research/tree/0b99dfd1199f574864b108a95438f633517e1b77/real-zeros) predates the centered-bin refinement and the one-photon sampling example.

## License

The [MIT license](LICENSE) applies only to the Python and Lean code. It does not cover the manuscript, supplement, figures or LaTeX sources.
