Title: Use the given random forest in RFDiscretizer
Repository: csinva/imodels, into master
Branch: fix/rf-discretizer-given-forest

---

`RFDiscretizer(rf_model=...)` can't use the forest it is given, because of `if not check_is_fitted(self.rf_model)`. scikit-learn's `check_is_fitted` returns `None` for a fitted model and raises an error for an unfitted one, so both cases go wrong:

- **Fitted forest:** it is fitted again on the data passed to `fit`, which also changes the user's model. Without `y`, which the docstring says is only needed for an unfitted forest, it raises "Must provide y if rf_model has not been trained."
- **Unfitted forest:** it raises `NotFittedError` instead of being fitted.

A fitted forest is now used as it is, and an unfitted one is cloned and fitted. The forest that the splits come from is stored as `rf_model_`, and `rf_model` keeps the value that the user passed. Without this, a second `fit` would take the default forest of the first `fit` for a given one and reuse its old splits. Code that reads the default forest from `rf_model` after fitting needs to read `rf_model_` instead.

Two more errors that came up with a given forest:

- `classification` was only stored when `rf_model` is `None`, so `clone`, `get_params` and `repr` raised an `AttributeError`.
- `reweight_n_bins` raised a `KeyError` when the forest has no split on one of the columns. Such a column now gets the minimum of 2 bins.

The 5 new tests in `tests/discretizer_test.py` fail on master. I ran that file, and all 11 tests pass.

In the full test suite, the same 11 tests fail with and without this change, because numba is not installed in my environment.

Assisted by Claude Code
