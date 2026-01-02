# Continuous Integration

This page describes the **Continuous Integration (CI) process** used in the LocalBites project.

## CI Tooling

LocalBites uses **GitHub Actions** to automate testing and code quality checks.

The CI pipeline runs automatically on:

- Every **push** to the repository  
- Every **pull request** targeting the `main` branch  


## CI Workflow Overview

The CI workflow performs the following steps:

1. Checkout the repository code  
2. Install project dependencies  
3. Run linting and formatting checks  
4. Execute tests (if available)  
5. Report pass/fail status on GitHub  

## Automated Checks

The following checks are executed in CI:

- **ESLint** – validates JavaScript code quality  
- **Stylelint** – enforces CSS standards  
- **Prettier** – ensures consistent code formatting  
- **Unit Tests** – validates core functionality (when present)  

## CI Configuration

CI workflows are defined using YAML files located in:

```text
.github/workflows/
