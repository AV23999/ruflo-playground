# Ruflo Playground

This repository is a sandbox for experimenting with **Ruflo / claude-flow** multi-agent orchestration and GitHub integration.

## What's inside

- `.github/workflows/ruflo-ai-review.yml`: Example GitHub Actions workflow to run Ruflo/claude-flow AI code review on every pull request.
- This README: basic instructions and pointers.

## Getting started locally

1. Install Node.js 20 or later.
2. Install or run the Ruflo CLI:
   ```bash
   npx claude-flow@latest
   # or
   npm install -g claude-flow
   ```
3. Configure your Claude / API credentials and GitHub token as environment variables as described in the Ruflo/claude-flow docs.

## GitHub Actions setup

To enable the workflow fully:

1. Go to **Settings → Secrets and variables → Actions** for this repo.
2. Create a new secret named `RUFLO_GH_TOKEN` containing a GitHub Personal Access Token with `repo` access.
3. Open or create a pull request; the `Ruflo AI Code Review` workflow will run and post results when it can connect to Ruflo/claude-flow.

You can safely delete or modify any files in this repo as you experiment.
WOLF is Here
