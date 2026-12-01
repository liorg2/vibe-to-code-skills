# vibe-to-code-skills

Agent Skills (`SKILL.md`) from [Vibe to Dev](https://www.vibetodev.com): the five skills on [/agent-skills](https://www.vibetodev.com/agent-skills). They work in Claude Code, Cursor, Codex and any agent that reads `SKILL.md`.

| Folder | What it does |
| --- | --- |
| `launch-check` | 30-item pre-launch checklist |
| `deploy-local-site-to-the-cloud` | Take a localhost site to a public URL with automatic deploys |
| `buy-a-domain-and-set-up-email` | Buy a domain, point DNS/HTTPS, and set up email on it |
| `publish-an-app-on-google-play` | Expo → Google Play |
| `publish-an-app-on-the-app-store` | Expo → App Store |

## Install

The skills are free to use and provided as is under the [MIT License](LICENSE). The license explains the limits of the maintainers’ liability. AI tools, hosting, domains, email, app-store accounts, builds, and APIs may charge their own fees. You are responsible for checking provider pricing, reviewing and approving changes to your projects and accounts, and paying charges incurred on your accounts.

With Node.js installed, open a terminal in your project folder and run the [skills.sh](https://skills.sh) installer.

```bash
npx skills add liorg2/vibe-to-code-skills
```

Choose the skills and supported coding agents to install them for when prompted.

To install by hand, download and extract the skill ZIP from the site or copy the skill folder from this repo. Put the whole folder into the appropriate location so it includes its license and any agent settings.

| Agent | Put it at |
| --- | --- |
| Claude Code | `.claude/skills/<name>/SKILL.md` (or `~/.claude/skills/` for every project) |
| Cursor | `.cursor/skills/<name>/SKILL.md` |
| Codex and others | `.agents/skills/<name>/SKILL.md` |

No agent support for skills? Paste the file into the chat.

## Use

Ask in plain words, for example "put my site online". Invoke `launch-check` by name in agents that support explicit invocation. In Codex, use `$launch-check`. The skills inspect your project first. They require your explicit approval before actions that could incur charges, change live settings, push, deploy, or publish.

## Files

Each skill folder contains a `SKILL.md` and a copy of the MIT license. The launch check and deployment guide also include a `references/cloud-providers.md` lookup for provider-specific settings. Keep the two standalone copies in sync when updating that lookup.

Launch check requires explicit invocation in Claude Code and Codex. Its `disable-model-invocation` frontmatter is an intentional Claude Code extension that strict Agent Skills validators may flag. Codex uses `launch-check/agents/openai.yaml` for the same policy. Install or download the whole folder to keep these files together.

The site repo pulls this repository's **`main`** branch into `data/skills` on install, `dev`, and `build`. Edit skills here; do not keep a second copy in the site or labs repos.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).
