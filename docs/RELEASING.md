# Releasing

1. Set the version in `extension.json` and `README.md`. Keep `api_version` a floor with no upper bound.
2. Commit, and build that commit with `gufo extension install`.
3. Run the CPU tests and the GPU smoke test; record the receipts in `docs/artifacts/`.
4. Fill `docs/QUALITY.md` from the receipts.
5. Measure the commit with Gufo's `model-bench`, commit `docs/benchmarks.json` and check it with
   the registry's `tools/registry.py benchmarks`. Only benchmark files, samples and Markdown may
   change after the measured commit.
6. Tag `vX.Y.Z`. A release is never edited after tagging; a fix is a new version.
7. Compute the digest with the registry's `tools/registry.py digest` on a clean clone of
   the tag, then add the release to `extensions/reax.json` in the registry.
8. Run `registry.py index`, `check` and `verify reax`.
