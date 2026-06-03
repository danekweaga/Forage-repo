# Forage-repo

Training repository for GitHub fundamentals and GitHub Actions.

## Repository link

https://github.com/danekweaga/Forage-repo

## GitHub Actions variable (required)

Before the workflow succeeds end-to-end, add a **repository variable**:

1. Open **Settings** → **Secrets and variables** → **Actions** → **Variables**
2. Click **New repository variable**
3. Name: `TRAINEE_NAME`
4. Value: your name (e.g. `Daniel`)
5. Save

The workflow in `.github/workflows/first-workflow.yml` uses:

- `env` — variables scoped to the workflow, job, or step
- `vars` — configuration variables stored in GitHub (e.g. `TRAINEE_NAME`)
