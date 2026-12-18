# GitHub Actions setup for AI Receipt

This project bundle includes a GitHub Actions workflow at `.github/workflows/ci.yml`.

## What runs automatically

The workflow runs when code is pushed to `main`, when a pull request targets `main`, or when you manually start it from the GitHub Actions tab. It runs three jobs:

1. **Backend unit tests** — installs `backend/requirements-test.txt` with Python 3.12 and runs `python -m unittest discover -s tests -v`.
2. **Frontend checks** — installs the locked npm dependencies, runs the two frontend tests listed in the project README, and creates the Vite production build.
3. **Docker build check** — builds the Docker image but does not publish it or deploy the application.

## Add this complete project to GitHub

Keep the folder structure intact, including the hidden `.github` folder. The workflow must be committed at exactly `.github/workflows/ci.yml` in the repository root. If you use GitHub's web uploader, make sure hidden files and folders are included; uploading only the ZIP file will store it as an archive and will not activate the workflow.

After the files are committed to the repository's `main` branch, open **GitHub → Actions → AI Receipt CI** to view the run and its logs.

## Secrets and deployment

The included CI workflow does not require repository secrets because it only runs tests and builds. It does **not** deploy the app, connect to a production database, publish a Docker image, or run live provider requests. Add a separate deployment workflow only after choosing a hosting provider and configuring its required secrets. Never commit `.env`, passwords, API keys, private keys, database files, or production data.

## Important validation note

The workflow uses the test and build commands documented in this project's README. A green workflow means those automated checks passed in GitHub's runner; it does not replace manual acceptance testing of integrations, Windows installers, live AI providers, or a real PostgreSQL deployment.
