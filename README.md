# claude-plugins

Strong Force Analytics' **Claude Code plugin marketplace**. One place to get the Claude
Code add-ons our team shares, installed with two commands. The list is public, and most
plugins install with no access request. A plugin in a private repo needs membership of the
GitHub organization; see "Install a plugin" below.

## Plugins

| Plugin | What it does |
|--------|--------------|
| [architect-crew](https://github.com/Strong-Force-Analytics/architect-crew) | Opus session delegates reading, commands and edits to cheap Haiku/Sonnet subagents. Big budget saver. |
| [ninja-nexus](https://github.com/Strong-Force-Analytics/ninja-nexus) | NinjaTrader 8 tools for agents (private repo, org members only): status, bars, backtests, charts and Playback. Internal; needs SSH access to the team's trading server. |
| [okf](https://github.com/scaccogatto/okf-skills) | Open Knowledge Format doc headers by scaccogatto (outside plugin, listed here as a team pick): write, validate and visualize OKF docs. The card gates use its format check. |
| [queue](https://github.com/Strong-Force-Analytics/queue-lanes) | Session lanes by Brett Ragozzine: one `QUEUE.md` per repo, one command per kind of session (`/queue:build`, `/queue:spec`, ...), and `/queue:end` to hand off and open the pull request. |
| [sfa](https://github.com/Strong-Force-Analytics/sfa-team) | Team kit (private repo, org members only): answers how SFA works from the team handbook, plus `/sfa:ask`, `/sfa:onboard`, the card gates (`/sfa:card-new`, `/sfa:card-start`, `/sfa:card-submit`, `/sfa:card-close`) and `/sfa:daily-update`. |

## Install a plugin

Requirements: [Claude Code](https://code.claude.com) and `git`. This repo is public, and
most plugins it lists are in public repos, so they need no GitHub access or login. Two are in
private repos: `ninja-nexus` and `sfa`. Only members of the Strong-Force-Analytics GitHub
organization can install them, and only after `gh auth login` and `gh auth setup-git`, so
git can reach the private repo (see [CONTRIBUTING](CONTRIBUTING.md)). Anyone else gets a
clone error for those two.

```
/plugin marketplace add Strong-Force-Analytics/claude-plugins
/plugin install architect-crew@sfa-plugins
/reload-plugins
```

If `/plugin marketplace list` already shows `sfa-plugins` (the `sfa` plugin's
`/sfa:setup` adds it), skip the `add` line. Claude Code refuses it with
`its source doesn't match its extraKnownMarketplaces entry`, because setup saved the
marketplace under its full git URL. Run `/plugin marketplace update sfa-plugins` instead,
then the `install` line.

The marketplace is named `sfa-plugins`; that's the part after `@`. You only add the
marketplace once, then install any plugin from it.

Get the latest versions:

```
/plugin marketplace update
/reload-plugins
```

## Enable it for everyone on a project

To have teammates prompted to install automatically when they open a repo, commit this
to that repo's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "sfa-plugins": {
      "source": {
        "source": "github",
        "repo": "Strong-Force-Analytics/claude-plugins"
      }
    }
  },
  "enabledPlugins": {
    "architect-crew@sfa-plugins": true
  }
}
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| "repository not found" | Double-check the spelling: `Strong-Force-Analytics/claude-plugins`. If it persists, run `gh auth login` and retry. |
| Plugin installed but not active | Run `/reload-plugins`, then start a new session. |
| Not seeing a new version | Run `/plugin marketplace update`. A plugin only updates when its `version` was bumped. |

## Adding or updating a plugin

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE).
