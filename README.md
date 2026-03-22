# optibot-test-build-and-deploy

Test repository for OptiBot parallelize detection.

Simulates a Node.js app with build artifacts flowing to later steps:
- 3 independent steps: lint, security audit, unit tests
- 2 dependent steps: build → e2e tests (e2e needs build output)

Expected OptiBot behavior: detect that lint, security audit, and unit tests can run in parallel, while build → e2e must stay sequential.
# Run 1
# Run 2
# Run 3
# Run 4
# Run 5
