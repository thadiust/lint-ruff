# lint-ruff

**Not published yet.** This repository is a placeholder for a future standalone Ruff composite action.

Today, Ruff runs in the default **`workflow-python`** pipeline via **pre-commit** (Black formats, Ruff lints). There is no separate Ruff job in **`ci.yml`**.

If you need Ruff **without** pre-commit, use the composite in **`workflow-python`**:

```yaml
- uses: thadiust/workflow-python/.github/actions/ruff@v…
  with:
    ruff_version: "0.15.9"
```

Pin the same semver tag as your **`ci.yml`** reference. Do not use **`@main`** in production consumers.

A standalone **`thadiust/lint-ruff`** action may ship here later for parity with **`sast-bandit`** and **`pip-audit-scan-action`**.
