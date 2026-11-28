# claude-grok-x-search

![Illustration: Claude Code reaching X through a bridge labeled Grok Build](docs/images/thumbnail.png)

> 日本語版: [README.ja.md](README.ja.md)

A **read-only skill that adds X (formerly Twitter) search to Claude Code**.

Claude has no tool for searching X. This skill calls the CLI of **Grok Build**, xAI's coding agent, from Claude Code and has Grok search public posts on X.

> **Unofficial.** This project is not affiliated with or endorsed by xAI (SpaceXSI), X Corp., or Anthropic.

## Features

- **Live reactions from X**: returns posts and replies with date, account, summary and URL.
- **Read-only**: Grok's tools are limited to X search. Shell, file and web tools are all removed. Every prompt also forbids posting, replying, liking, reposting and following.
- **Your Claude config stays private**: by default Grok Build loads `~/.claude/CLAUDE.md` and Claude skills. The script turns that off.
- **No access to credentials**: you sign in yourself in a browser. The skill never reads `~/.grok/auth.json`.
- **No extra API contract**: runs within your Grok Build subscription.

## Tested environment

- 2026-11-24, Linux, Grok Build 1.0.92, Claude Code
- One search took about 13–14 seconds.

Grok Build is in beta, so changes on its side may break this skill.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- The [Grok Build](https://x.ai/cli) CLI
- An account that can use Grok Build (such as a SuperGrok or X Premium plan). Eligible plans may change, so check the official information.

## Installation

**Let Claude Code do the setup.** Ask Claude Code:

> Set up the x-search skill by following SETUP.md in https://github.com/sho-ai-magic/claude-grok-x-search

Claude Code follows [SETUP.md](SETUP.md) (written in Japanese; Claude reads it fine and replies in your language):

1. It fetches the skill files, reads them and explains what they do.
2. If Grok Build is missing, it **reads the official installer before running it**, explains it, and asks how to install: a "minimal" install that leaves your shell config untouched, or the default one.
3. It shows a sign-in URL and code. **You approve in a browser on your own device.** Claude Code never touches your password or credential files.
4. It asks where to put the skill (all projects or one project) and installs it.
5. It checks that everything works, and asks whether to run a real test search (which uses one search from your quota).

It asks before anything important, such as downloading, running or overwriting files. Review and approve Claude Code's permission prompts as they appear.

The skill becomes available **in new conversations** after setup.

<details>
<summary>Manual installation</summary>

```bash
# 1. Save the official Grok Build installer, review it, then run it
curl -fsSL https://x.ai/cli/install.sh -o grok-install.sh
less grok-install.sh
bash grok-install.sh
# To leave your shell config untouched, run this instead (checked with Grok 1.0.92)
# SHELL="" PATH="$HOME/.grok/bin:$PATH" bash grok-install.sh

# 2. Sign in (open the URL shown in your own browser and approve)
~/.grok/bin/grok login --device-code

# 3. Install the skill (for all projects)
mkdir -p ~/.claude/skills
cp -r skills/x-search ~/.claude/skills/

# 4. Check it works (prints "SIGNED_IN" on success; uses no search quota)
bash ~/.claude/skills/x-search/x-search.sh --check
```

</details>

## Usage

Just ask Claude Code:

- "Search X for reactions to ..."
- "What are people on X saying about ... last week?"
- "Summarize the replies to this post" (with a URL)

If the topic, date range or number of posts is unclear, Claude asks before searching.

The skill's instructions (`SKILL.md`) are written in Japanese. Claude reads them fine either way, and you can ask in any language.

## Safety design

The script ([x-search.sh](skills/x-search/x-search.sh)) calls Grok with these settings every time:

| Measure | Details |
|---|---|
| Limit tools | `--disallowed-tools` removes shell, file read/write, web search, web fetch, image generation and more |
| Hide Claude config | `GROK_CLAUDE_*_ENABLED=0` stops loading CLAUDE.md, skills, hooks, MCP servers and rules |
| Hide your files | Runs in an empty folder, `~/.grok/x-search-work` |
| No memory | `--no-memory`, `--no-subagents`, `--no-plan` |
| Bounded runs | `--max-turns 6` and a 4-minute timeout |
| Forbid writes | Every prompt starts with a ban on write actions and invented posts |

**Limitation**: X search runs on xAI's servers and cannot be switched off tool by tool from the client. As of 2026-11-24 we found no X write tools, but if some are added later, only the prompt instructions would stop them.

**Technical note**: passing `--tools` (an allowlist) or `--disable-web-search` also disabled X search, so the script uses a denylist instead.

## Caveats

- **Risk to your account**: xAI's Acceptable Use Policy prohibits "accessing the Services through unauthorized automated or non-human means, whether through a bot, script, or otherwise". "Unauthorized" is not defined. The official docs describe headless mode as "ideal for scripts, automations, or integration into other apps", but they do not explicitly approve calling a subscription-signed-in CLI from another AI. **In the worst case, xAI could suspend your account at its discretion.** Use at your own risk. See [docs/terms-notes.ja.md](docs/terms-notes.ja.md) (Japanese) for details.
- **A less ambiguous route**: calling xAI's API directly with `XAI_API_KEY` (pay-as-you-go). This skill does not support it.
- **Uses your quota**: every search draws on your Grok subscription. Keep searches scoped and infrequent.
- **Results are Grok's summaries**: check the original post via its URL before relying on it.
- **Searches are logged**: prompts and results are saved under `~/.grok/sessions/`.

## Rules of use

- Use your own account and subscription. Do not share credentials.
- Use it for personal research. Do not collect, distribute or sell search results.
- Quote other people's posts minimally and credit them (account and URL).
- Do not use it for write actions (posting, replying, liking, following and so on).

## Troubleshooting

| Symptom | Fix |
|---|---|
| `NOT_SIGNED_IN` (exit code 3) | Your session expired. This happens from time to time. Claude Code will walk you through signing in again; approve at the URL it shows |
| `ERROR: Grok Build が見つかりません` (exit code 2) | Grok Build is not installed. Ask Claude Code to run the setup again |
| Grok says X Search is not connected | Grok Build may have changed. Please open an issue |
| Empty results | Broaden the keywords or date range, or check spelling |

## Acknowledgements

The idea of searching X through Grok Build comes from kgmkm's [muse-grok-x-search](https://github.com/kgmkm/muse-grok-x-search) (a skill for Muse, MIT License). No code was copied; this skill was written from scratch for Claude Code. Its terms research notes also helped with our own review.

## License

MIT License ([LICENSE](LICENSE))
