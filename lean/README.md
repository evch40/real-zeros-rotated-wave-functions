# Finite Hermite expansions

[RotationZeros.lean](RotationZeros.lean) proves `RotationZeros.real_quadrature_zero`. For a finite Hermite expansion of positive degree with a nonzero leading coefficient, some real outcome and real rotation angle make the expansion vanish. The coefficients may be complex. The normalization of the Hermite basis is absorbed into the coefficients.

The proof uses the maximum modulus principle on a reciprocal polynomial and the intermediate value theorem. The extension to general finite-energy states, the winding formula, the classification of crossing counts and the sampling bounds are proved in the manuscript and supplement.

## Replaying the proof

With Git and Lean's toolchain manager (elan) installed, run from the repository root:

```sh
cd lean
lake update
lake exe cache get
lake env lean -DwarningAsError=true RotationZeros.lean
```

The [toolchain](lean-toolchain) selects Lean 4.36.0. The [Lake configuration](lakefile.toml) pins Mathlib to revision `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`. The file ends with six axiom reports, including the report for the real-angle theorem.
