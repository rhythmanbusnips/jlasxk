---
paths:
  - "tests/**"
  - "**/test_*.py"
  - "**/*_test.jl"
  - "**/test_*.m"
  - "**/tests/testthat/**"
  - "**/test-*.R"
---
# Rules: Tests

- Tests verify identities, steady state, known analytical cases and regression baselines
- Use tolerance-based comparisons for floating point; document tolerances
- Tests must be deterministic: fixed seeds, no network access
- Add a regression test for every bug fixed


---

📡 Signals: [free trading signals — daily picks](https://194-242-56-10.sslip.io/m/gh)
