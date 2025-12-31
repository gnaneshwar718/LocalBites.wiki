
## Pre-commit Validation

On commit, **Husky** runs the following checks automatically:

- **ESLint** on `.js` files
- **Stylelint** on `.css` files
- **Prettier** for code formatting

If any errors are found:

- The **commit is blocked**
- Errors must be fixed before committing
This page explains the **automated checks executed before every commit** in LocalBites.


## Tools Used

- **Husky** – Git hooks for pre-commit validation  
- **lint-staged** – Runs linters only on staged files  
- **ESLint** – JavaScript linting  
- **Stylelint** – CSS linting  
- **Prettier** – Code formatting  


## How It Works

On commit, **Husky** runs the following checks automatically:

- **ESLint** on `.js` files  
- **Stylelint** on `.css` files  
- **Prettier** for code formatting  


## What Happens If Errors Are Found

- The **commit is blocked**  
- Errors must be **fixed before committing**  

This ensures:

- Consistent **code quality**  
- No **linting or formatting errors** enter the repository  
- Collaboration remains **smooth and maintainable**


## Example Workflow

```bash
git add .
# Husky automatically runs checks here
git commit -m "feat: add local food recommendation"
# If any errors, commit is blocked and must be fixed
```
## Development Workflow

This page explains the **standard workflow for feature development** in LocalBites.### 

## Branching Strategy

1. **Create a new branch** for each feature or bugfix:

```bash
git checkout -b feature/my-feature
```
Use descriptive branch names:

- `feature/<feature-name>` – for new features  
- `fix/<bug-name>` – for bug fixes  
- `chore/<task>` – for maintenance tasks

