# AutoDocGPT

A Docker-based GitHub Action that drafts a `README.md` for a Next.js or React repository with gpt-4o-mini. Prototype from December 2024; archived.

## What it does

1. Lists the `.js`, `.jsx`, `.ts` and `.tsx` files under `src/` (or the whole repo if there is no `src/`).
2. Reads `package.json` for the name, description, dependencies and scripts.
3. Guesses the router type from the paths: `app/` means App Router, `pages/` means Pages Router, otherwise plain React.
4. Sends six prompts to gpt-4o-mini, one per section: About, Technologies, Features, File structure, Getting started, Scripts. Each call retries with exponential backoff and returns at most 600 tokens.
5. Writes the sections into `README.md`, cut at 200 lines, and commits it.

The model sees file **paths** and `package.json`, not the contents of the source files, so the sections describe structure and dependencies rather than behavior.

## Use it

Add `OPENAI_API_KEY` to the repository's secrets, then:

```yaml
name: AutoDocGPT
on:
  workflow_dispatch:

jobs:
  generate-readme:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: morepriyam/autodocgpt@v1.0
        with:
          email: ${{ github.actor }}@users.noreply.github.com
          name: ${{ github.actor }}
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

## Read this before running it

`entrypoint.sh` runs `git reset --hard origin/main`, overwrites `README.md`, and then runs `git push --force`. On a repository where anything else pushes to `main`, that can discard commits. Run it on a branch or a throwaway copy. If I picked this up again, the first change would be to open a pull request instead of pushing.

## Files

| File | What it is |
|---|---|
| `action.yml` | Action metadata; runs the Docker image |
| `Dockerfile` | Ubuntu, Python venv, `openai` and `requests` |
| `entrypoint.sh` | Git setup, file listing, runs the script, commits and pushes |
| `generate_readme.py` | Builds the six prompts and writes `README.md` |

## License

MIT
