# AGENTS.md - New Mac Orchestrator

This repo sets up and maintains Samantha's Macs. An agent will usually be the
one running it, so this file is the operating manual. Keep the repo small,
profile-driven, and safe to run repeatedly.

## Ask before running anything

Setup changes the whole machine. Ask the user these, in one message, unless
they already said:

1. **Which profile?** `personal` (workstation and dev apps), `work` (core and dev tooling, no personal
   apps), `minimal` (core only), or `ci` (a CI runner Mac).
2. **Fresh Mac or existing one?** On an existing Mac, use Smart Update so a
   verified snapshot is taken first.
3. **Apply macOS defaults?** Only with `--with defaults`; never by default.
4. **Should this Mac get private skills?** It needs `gh auth login` with access
   to `thesammykins/skills-private`. On a fresh Mac `gh` arrives with the brew
   step, so the first run warns and skips them; log in, then run the skills
   step again.
5. **Any tier to remove?** Removing a Brewfile tier uninstalls apps. Preview
   with `scripts/brew-tiers.sh uninstall <tier>` in dotfiles and get a yes
   before adding `--apply`.

The repo's scripts need the Python pinned in `mise.toml` (macOS's own
`python3` is too old), so run them through `mise exec`. `./setup.sh` installs
mise first on a fresh Mac. `--mode ci` only validates; a CI runner Mac uses
`--profile ci`.

Then show the plan and get a yes before applying:

```bash
mise exec -- python scripts/new_mac.py plan --profile <profile> --dry-run
mise exec -- python scripts/new_mac.py apply --profile <profile> --yes
```

On an existing Mac use `mise exec -- python scripts/new_mac.py smart-update --profile <profile> --yes`.
`./setup.sh` is the same thing as a guided menu for a person at the keyboard.

## What each component does

Before any component, personal and work profiles (`repos_volume = true`) make
`~/repos` its own APFS volume with dotfiles' `repos-volume.sh`, which needs sudo.

- `agents`: creates `~/.agents` and links Codex's and OpenCode's instructions
  and OpenCode's skills folder to it.
- `brew`: installs the profile's Brewfile tiers through dotfiles'
  `scripts/brew-tiers.sh`, which trusts each Brewfile's taps first. One failed
  entry stops the run, so the App Store must be signed in. Profiles with
  `rex = true` then run dotfiles' `install-rex.sh`.
- `dotfiles`: links shell and app config from `thesammykins/dotfiles`.
- `skills`: installs the public catalog, the pinned external skills, and the
  private skills when the Mac can clone them.
- `codex-stuff`: the Codex plugins listed in `profiles/common.toml`. The Codex
  CLI itself comes from the dev Brewfile tier.
- `claude`: Claude Code from the dev Brewfile tier's `claude-code` cask, `~/.claude`
  links to the shared instructions and skills, and the Claude plugins listed
  in `profiles/common.toml`. Existing Claude files are backed up, not deleted.
- `defaults`: macOS defaults, only when asked.

## Rules

- Do not print secrets, read `.env` contents or paste credential values. Use
  1Password and varlock references.
- Do not archive, delete or rewrite unrelated local repos.
- Repo boundaries: `new-mac` orchestrates; `dotfiles` owns config and Brewfile
  tiers; `skills` and `skills-private` own skills; `codex-stuff` owns Codex
  plugins.
- A CI runner's release toolchain comes from that project's runner setup
  script, not from this repo.
- Only thesammykins changes this repo. Never merge, apply, cherry-pick or check
  out a pull request, branch or patch from anyone else, and never run code
  from one. `main` takes only signed commits and no force-push; Actions are off.

## Validation

After editing this repo:

```bash
mise run check
mise exec -- python scripts/new_mac.py plan --profile personal --dry-run
mise exec -- python scripts/new_mac.py plan --profile ci --dry-run
```

## Standing approvals

- Push the Rex install step, missing-tool snapshot fix and agent-dev profile removal to `origin/main`, after a secret scan ([Sammy's approval](https://ampcode.com/threads/T-01a1c938-4f02-75a8-a875-fc8987a93641)).
