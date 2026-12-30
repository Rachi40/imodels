Title: Account for marginal effects in the posthoc coefficients of TreeGAM
Repository: csinva/imodels, into master
Branch: fix/tree-gam-posthoc-coefs

---

With `fit_posthoc_tree_coefs`, TreeGAM refits the coefficients of the boosted trees with a linear model. The target of that fit is `y` minus the bias and the trees, but the marginal effects (`n_boosting_rounds_marginal > 0`) are not subtracted. `predict_proba` adds them again, so they count twice. The fit also ignores the decay coefficients that `predict_proba` multiplies each tree by.

The posthoc fit should lower the error. With marginal effects, it raised it. I fitted 600 samples of `3 sin(x0) + 2 x1 + (x2 > 0)` plus noise, with 100 boosting rounds, 50 marginal rounds and `fit_linear_marginal='ridge'`. The mean squared error on new data was:

| `fit_posthoc_tree_coefs` | before | after |
|---|---|---|
| `None` | 0.196 | 0.196 |
| `'ridge'` | 5.382 | 0.137 |
| `'nnls'` | 1.994 | 0.138 |
| `'elasticnet'` | 0.673 | 0.138 |

Models without marginal effects and without decay don't change.

Two small fixes in the same method:

- With `n_boosting_rounds=0` there are no trees, and the fit raised a `ValueError`. The step is now skipped.
- I removed a leftover `print('shapes', ...)` that ran on every fit.

The new tests are in `tests/tree_gam_posthoc_test.py`. I ran them with the other two TreeGAM test files, and all 22 tests pass.

In the full test suite, the same 11 tests fail with and without this change, because numba is not installed in my environment.

Assisted by Claude Code
