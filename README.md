# Agent Skills

Two installable skills for collecting video footage and managing Codex sessions.

| Skill | Use it to | Works with |
| --- | --- | --- |
| [B-Roll Finder](#b-roll-finder) | Find, download, and verify edit-ready footage | Codex, Claude Code, Cursor, and other skill-compatible agents |
| [Codex Session Organizer](#codex-session-organizer) | Review, archive, and restore Codex sessions | Codex with session management available |

## B-Roll Finder

Ask your agent to find footage of a person, event, or topic. It searches for usable clips, downloads MP4s up to 1080p with `yt-dlp` and `ffmpeg`, then checks the files with `ffprobe`.

> Find b-roll of the Apollo 11 launch and download the best clips into this folder.

<a name="install"></a>

### Install B-Roll Finder

Install [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [FFmpeg](https://ffmpeg.org/) and make sure `yt-dlp`, `ffmpeg`, and `ffprobe` are on your PATH. Some formats may also require [Deno](https://deno.com/).

**macOS and Linux**

```sh
curl -fsSL https://raw.githubusercontent.com/axel0806/broll-finder-SKILL/main/install.sh | sh
```

**Windows PowerShell**

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/axel0806/broll-finder-SKILL/main/install.ps1)))
```

From a clone, run `sh ./install.sh` or `.\install.ps1`. The interactive installer preselects detected agents. Use the arrow keys to move, Space to toggle, and Enter to install. In a non-interactive shell it installs for all detected agents unless you specify a target. Restart your agent after installing.

<details>
<summary>Supported agents and installer options</summary>

| Agent | Target |
| --- | --- |
| Claude Code | `claude` |
| Codex CLI | `codex` |
| Gemini CLI | `gemini` |
| GitHub Copilot CLI | `copilot` |
| Cursor | `cursor` |
| OpenCode | `opencode` |
| Goose | `goose` |
| Shared `~/.agents/skills` folder | `agents` |
| All detected agents | `all` |

| Shell | PowerShell | Action |
| --- | --- | --- |
| `--agent claude,codex` | `-Agent claude,codex` | Choose agents |
| `--dest DIR` | `-Dest DIR` | Choose a parent skills directory |
| `--project` | `-Project` | Install under the current project's `.claude/skills` |
| `--list` | `-List` | Show supported and detected agents |
| `--dry-run` | `-DryRun` | Preview changes |
| `--force` | `-Force` | Replace an existing install |
| `--uninstall` | `-Uninstall` | Remove the skill |
| `--ref REF` | `-Ref REF` | Select a branch, tag, or commit for a remote install |

[Installer preview](assets/install-demo.svg)

</details>

Download footage you have permission to use. [Skill instructions](broll-finder/SKILL.md)

## Codex Session Organizer

Review old or inactive Codex sessions, archive them, or restore an archived session by name. A review request lists candidates. An archive request applies your cutoff and skips active work by default. The skill uses Codex's session controls when available.

> Show me Codex sessions last updated more than two weeks ago.

> Restore my archived session called “Release checklist.”

### Install Codex Session Organizer

Clone the repository and open it in your terminal.

```sh
git clone https://github.com/axel0806/broll-finder-SKILL.git
cd broll-finder-SKILL
```

Run the command for your shell. If you use a custom `CODEX_HOME`, copy the folder into its `skills` directory.

**macOS and Linux**

```sh
mkdir -p "$HOME/.codex/skills"
cp -R codex-session-organizer "$HOME/.codex/skills/"
```

**Windows PowerShell**

```powershell
$skillsDir = Join-Path $HOME '.codex\skills'
New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null
Copy-Item -LiteralPath '.\codex-session-organizer' -Destination $skillsDir -Recurse -Force
```

Restart Codex after installing. [Skill instructions](codex-session-organizer/SKILL.md) · [Original repository](https://github.com/axel0806/codex-session-organizer)

## License

B-Roll Finder is distributed under the [Apache License 2.0](LICENSE).
