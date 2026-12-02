# Claude output styles

Custom [output styles](https://code.claude.com/docs/en/output-styles) for Claude Code. Each style is one Markdown file that changes how Claude writes its replies.

Both styles keep Claude Code's built-in software engineering instructions (`keep-coding-instructions: true`), so they change how Claude talks, not how it codes.

## Styles

| Style | Summary | Style file | Guide |
|-------|---------|------------|-------|
| Signal | Answer first, replies sized to the question, and every number with its unit, source and measured/estimated label. Points open with a fixed tag for scanning. | [`signal.md`](signal.md) | [Signal guide](docs/signal.md) |
| Wabi-Sabi | Plain, unornamented prose that accepts being imperfect, impermanent and incomplete. Uneven shape, open questions left open, corrections shown. | [`wabi-sabi.md`](wabi-sabi.md) | [Wabi-Sabi guide](docs/wabi-sabi.md) |

Signal suits technical and data work that you scan for a result. Wabi-Sabi suits written content that you read as prose, and it leaves code, commands and config alone. Both require Claude to run the real check before it says a task is done, and to mark each claim verified, assumed or unknown.

## Install

User level, available in every project:

```bash
mkdir -p ~/.claude/output-styles
curl -fsSL https://raw.githubusercontent.com/michael-denyer/claude-output-styles/main/signal.md -o ~/.claude/output-styles/signal.md
curl -fsSL https://raw.githubusercontent.com/michael-denyer/claude-output-styles/main/wabi-sabi.md -o ~/.claude/output-styles/wabi-sabi.md
```

Project level, checked in alongside the code:

```bash
mkdir -p .claude/output-styles
curl -fsSL https://raw.githubusercontent.com/michael-denyer/claude-output-styles/main/signal.md -o .claude/output-styles/signal.md
curl -fsSL https://raw.githubusercontent.com/michael-denyer/claude-output-styles/main/wabi-sabi.md -o .claude/output-styles/wabi-sabi.md
```

Each `curl` line installs one style. Remove the line for a style you do not want.

## Activate

In the terminal, run `/config` and pick the style under **Output style**. Claude Code writes the choice to `.claude/settings.local.json`.

Anywhere else, including the desktop app, set the field yourself in a settings file. The value is the style's name, `Signal` or `Wabi-Sabi`:

```json
{
  "outputStyle": "Wabi-Sabi"
}
```

The output style is part of the system prompt, which Claude Code reads once at session start. Run `/clear` or start a new session for the change to take effect.

To try a style for one session without changing a settings file, pass the setting on the command line:

```bash
claude --settings '{"outputStyle":"Wabi-Sabi"}'
```

The standalone `/output-style` command was removed in Claude Code v2.1.91. Use `/config` or the setting above.

## Licence

MIT. See [LICENSE](LICENSE).
