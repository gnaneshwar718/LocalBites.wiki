# Pre-commit Validation

This page explains the **automated checks executed before every commit**.

## Tools Used

- **Husky** – Git hooks
- **lint-staged** – Runs linters only on staged files
- **ESLint** – JavaScript linting
- **Stylelint** – CSS linting
- **Prettier** – Code formatting

## Workflow

1. Stage your changes:
   ```bash
   git add .

On commit, **Husky** runs the following checks automatically:

- **ESLint** on `.js` files
- **Stylelint** on `.css` files
- **Prettier** for code formatting

If any errors are found:

- The **commit is blocked**
- Errors must be fixed before committing
