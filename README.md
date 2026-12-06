# arxiv-2611-21667

Lean 4 formalization resolving in the affirmative Conjecture 5.5.4 (Section 5.9, Open Problem (1))
and Section 5.9, Open Problem (2) of Andrej Novikov and Irina Nikolaeva, *Michelson and Logarithmic
Operator Contrasts: Spectral Geometry, Tracial Extensions, and Random Products*
(<https://arxiv.org/abs/2611.21667>), on fractional moment asymptotics and Schatten `p`-contrasts of
products of star-free invertible operators in tracial `C*`-algebras.

## Main Results

For a unital complex `C*`-algebra `M` with tracial state `tau`, star-free invertible operators
`X : N -> M^x` with positive-square spectral laws supported on compact subsets of `(0, infinity)`,
products `A_N = X_{N-1} * ... * X_0`, and normalized Schatten `p`-contrast
`C_p(A) = (1 / (2 * p)) * ln (tau(|A|^p) * tau(|A^(-1)|^p))` (`Arxiv261121667.lean`, importing
`Mathlib.Analysis.CStarAlgebra.ContinuousFunctionalCalculus.Order` and
`Mathlib.Analysis.SpecialFunctions.Gamma.Beta`):

- `tracialState_continuous_and_spectralLaw`, `schattenContrast_two_additive`,
  `starFreeSeq_exists_for_measures`, `negPsi_strictAnti_bijOn_and_duality`,
  `haagerup_resolvent_factorization_and_sTransform_mul`,
  `starFreeProd_spectralLaw_and_sTransform`, and `log_realSTransform_covariance_and_holomorphic`:
  tracial-state continuity and reciprocal spectral laws, exact `C_2` additivity, reduced free
  product `C*`-algebra realization with faithful `tau`, Haagerup resolvent proof of real-line
  Voiculescu `S`-transform multiplicativity and reciprocal duality, global covariance derivative
  sandwich on `(0, 1)`, and uniform variance-scaled third-order holomorphic expansion of
  `log (m * S_mu(-w))`.
- `fractionalMoment_sub_one_sTransform`, `fractionalMoment_hadamard_sTransform`,
  `integerMoment_lagrange_and_cauchy_bound`, and `hadamard_exp_gamma_and_raney`: unified all-order
  Hadamard finite-part continuation of the real `S`-transform fractional-moment formula across
  every non-integer band `s in (k, k + 1)` (`k : N`), Cauchy-Lagrange integer moment inversion and
  global circle bound, and closed-form Hadamard exponential Gamma and Raney Beta identities.
- `freeMultPow_moment_second_order`, `schattenContrast_free_second_order`,
  `novikov_nikolaeva_conjecture_5_5_4`, and `freeContrastConst_special_and_limits`: for every
  non-degenerate compactly supported law `mu` on `(0, infinity)`, sharp `O(N^(-2))` second-order
  expansions `ln tau(Y_N^s) = (s - 1) * ln (v * s * N) - ln Gamma(s + 1) + c_1(s; mu) / N +
  O(N^(-2))` for all `s > 0` (and for `Y_N'`) and `C_p(A_N) = N * C_2(X_0) + (1/2 - 1/p) * ln N +
  kappa_p + beta_p(mu) / N + O(N^(-2))` for all `p > 0`, settling Conjecture 5.5.4 and Section 5.9,
  Open Problem (1), plus boundary limits of `kappa_p` and exact rational parameters for the
  Section 5.8 `Unif[1, 3]` benchmark.
- `nonIdentical_moment_variance_law`, `open_problem_5_9_2_nonIdentical_contrast`,
  `nonIdentical_bounded_defect_iff_summable`, and `nonIdentical_divergent_variance_asymptotics`:
  affirmative resolution of Section 5.9, Open Problem (2) with uniform `O(1)` cumulative-variance
  law and `|C_p(A_N) - sum_{i<N} C_2(X_i)| <= |1/2 - 1/p| * ln N + K`, four-way summability
  dichotomy for `p != 2`, and sharp `O(V_N^(-1))` asymptotics for arbitrary divergent `V_N`.
- `lambertDensity_properties_and_mellin` and `freeMultPow_vague_convergence_and_spectral_edge`:
  edge asymptotics and all-`s > 0` Mellin identity `s^(s - 1) / Gamma(s + 1)` for the Lambert-`W`
  density `rho_infty(x) = theta(x) / (pi * x)` on `(0, e)`, tilted weak and vague convergence, and
  self-contained proofs of `||Y_N|| / (v * N) -> e` and the logarithmic operator contrast limit.

## Repository Layout

- `Arxiv261121667.lean`: complete self-contained formalization and exported theorems.
- `Challenge.lean` and `Solution.lean`: standalone statement specification and solution entry point
  verified by `comparator` via `comparator.json`.
- `paper/arxiv_2611_21667.tex` and `paper/arxiv_2611_21667.pdf`: mathematical exposition.
- `formalization.yaml`: metadata formatted for the Palomar registry
  (<https://submit.palomar-registry.org/>).

## Building and Verification

Requires Lean `v4.35.0-rc2` (specified in `lean-toolchain`) and Lake:

```sh
lake exe cache get
lake build
./scripts/verify-comparator.sh
python3 scripts/check-lean-sources.py
ruby scripts/validate-formalization.rb formalization.yaml
```

All exported theorems depend only on the standard Lean axioms `propext`, `Classical.choice`, and
`Quot.sound`.

## License

Apache License 2.0 (see `LICENSE`).
