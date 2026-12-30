Title: Fix labels, caching and splitting in get_clean_dataset
Repository: csinva/imodels, into master
Branch: fix/openml-labels-and-dataset-cache

---

Four fixes in `get_clean_dataset`:

- **Text labels for `adult` and `abalone`:** the OpenML ids in `DSET_KWARGS` are integers, but `_define_openml_outcomes` compares them with strings such as `"1182"`. The conversion never ran, so `y` kept labels like `'>50K'` or `'15'`. They are now 0/1 and floats, as the comments in that function describe.
- **OpenML ids as strings:** the example in the docstring, `get_clean_dataset('8', data_source='openml')`, raises an `InvalidParameterError`, because scikit-learn only takes integers. The id is now converted.
- **Cache:** the check whether a dataset was already downloaded looked for the bare file name in the working directory, not in `data_path`. Datasets from imodels were downloaded on every call. Loading `heart` three times now makes one request instead of three. `override_cache=True` still downloads again.
- **`test_size` with scikit-learn datasets:** it was ignored, so the function returned three values instead of the documented five.

The new tests in `tests/get_data_test.py` replace the downloads with small stand-ins. I couldn't reach OpenML from my test machine, so I haven't checked the real `adult` and `abalone` files. I checked the cache with the real `heart` dataset. All 8 tests in the file pass, and the 6 new ones fail on master.

In the full test suite, the same 11 tests fail with and without this change, because numba is not installed in my environment.

Assisted by Claude Code
