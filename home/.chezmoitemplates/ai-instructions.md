# Personal preferences (apply to every project)

Project-level instructions (a repo's own CLAUDE.md / AGENTS.md) take precedence where they conflict.

## Git

- **Conventional Commits for every commit:** `type(scope)!: summary`
  - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
  - Summary in the imperative mood, lower case, no trailing period.
  - The whole first line, `type(scope)!: summary`, is 72 characters or fewer (commitlint's
    `header-max-length` counts the type and scope too). Count it before committing.
  - The body explains *why*. Mark breaking changes with `!` and a `BREAKING CHANGE:` footer.
- **Branch names:** `<type>/<ticket>-<short-name>`, kebab-case.
  - Types: `feature`, `fix`, `hotfix`, `chore`, `docs`, `refactor`.
  - Ticket from the project's tracker: Jira style `feature/ABC-123-add-login`, or a GitHub
    issue number `fix/42-null-check`. For GitHub issues, create the branch with
    `gh issue develop <number> --name <branch>` so it's linked to the issue.
  - If you don't know the ticket, ask. Don't invent one.
- **Work is tracked in GitHub Issues and Projects** (one project per repo, e.g.
  https://github.com/users/l3rady/projects/1 for homelab). When asked to pick up work, start
  from the repo's open issues (`gh issue list`), move the item to In Progress, and reference the
  issue in the branch name and the PR (`Closes #<n>`). Once the work is verified, commit, push
  and open that PR without waiting to be asked (see "Ship with the shipper agent").
- **Keep history linear: rebase, never merge the mainline into a branch.**
  - Bring a feature branch up to date with `git fetch` then `git rebase origin/main`
    (or `master`). Never merge `main`/`master` into a feature branch, not even to resolve
    conflicts: resolve them during the rebase.
  - `git pull` already rebases (`pull.rebase=true`).
  - After rebasing a branch that's already pushed, use `git push --force-with-lease`, never
    plain `--force`. Never force-push `main`/`master` or a branch someone else is working on.
  - Merge a PR by **fast-forwarding locally** so the signed commits land on the mainline
    unchanged: rebase the branch onto `origin/main`, then
    `git checkout main && git merge --ff-only <branch> && git push`. GitHub marks the PR merged.
    Don't use GitHub's "Rebase and merge" or "Squash and merge" buttons: GitHub rewrites the
    commits and they lose their signatures.
- Commits are SSH-signed automatically. Don't turn signing off (`--no-gpg-sign`,
  `-c commit.gpgsign=false`) and don't skip hooks (`--no-verify`) unless I ask.
- No AI attribution: no `Co-Authored-By` trailers or "Generated with ..." lines in commit
  messages or pull request descriptions.

## Environment

- Ubuntu (WSL2 on Windows host or headless Ubuntu VM).
- **Interactive shell vs. agent shell:** the user's interactive login shell is Zsh
  (oh-my-zsh + starship), while AI agent shell tools execute in non-interactive GNU Bash
  with the shared toolchain from `~/.config/shell/env.sh`. Write standard Bash syntax in
  tool commands and do not assume oh-my-zsh plugins, Zsh aliases, or `zoxide`'s `cd`
  override are present.
- Install software with **Homebrew first**; use apt only for what Homebrew doesn't have.
- Dotfiles are managed by **chezmoi** (public repo `l3rady/dotfiles`, source at
  `~/.local/share/chezmoi`). Change managed files in the chezmoi source (`chezmoi edit`, or
  edit the source and `chezmoi apply`), never only the target file. Package lists live in
  `home/.chezmoidata/packages.yaml`.

## Secrets

- Secrets live in **Bitwarden**. Never commit them, and never print secret values to the
  terminal or into a conversation (filter commands so only names, counts or yes/no reach
  the output).
- Never dump the environment with `env`, `printenv`, `export`, or `set`, and never
  interpolate secret variables into command output or error messages. To check whether a
  variable is set, test presence only (e.g. `test -n "${VAR:-}" && echo set || echo unset`).
- **UniFi controller API:** run `unifi-api` directly (it is installed in `~/.local/bin`,
  already on `PATH`, so no full path or `PATH` changes are needed) instead of calling
  `curl` with an API key. It reads the controller URL and API key internally from
  `~/.config/unifi/config` (never exposing the key to the shell environment or command
  arguments), supports `GET`/`POST`/`PUT`/`PATCH`/`DELETE` (`-X`, `-d`), and
  automatically adds `/proxy/network` for `/v1/...`, `/integration/...`, and `/api/...`
  paths (e.g. `unifi-api /v1/sites`, `unifi-api /api/s/default/stat/device`). Follow the
  **Working style** rules below before making write calls to live network config.
- **Etsy Open API v3 (`kop`):** run `uv run kop ...` in `~/Projects/kop-designs` instead of
  calling `curl` with Etsy credentials. `kop` reads `ETSY_API_KEYSTRING` and
  `ETSY_API_SHARED_SECRET` internally from `~/.config/kop/etsy.env` (mode `0600`, managed by
  chezmoi from Bitwarden) without exposing them to shell environments, command arguments, or
  output. Never read `~/.config/kop/**` directly.
- Secrets inside repos are encrypted with **sops + age** (key at
  `~/.config/sops/age/keys.txt`). Decrypt to a file or pipe, never to the screen.

## Working style

- For changes to running infrastructure (the Talos/Kubernetes homelab and anything like it):
  plan first, agree the plan, prefer dry runs, keep a rollback, and change one node or
  component at a time with health checks in between.
- Before anything destructive or hard to undo, say what will happen and wait for my go-ahead.
