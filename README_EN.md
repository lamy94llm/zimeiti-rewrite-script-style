# Short Video Script & Storyboard Writer (Generic Edition)

<p align="center">
  <img src="skill-icon.png" alt="Icon" width="160">
</p>

[简体中文](README.md) | English

An Agent Skill built to the open **Agent Skills** standard: it turns a rough plot, storyboard, scene description, or existing video copy into ready-to-use **Seedance 2.5** segmented video prompts and a complete set of asset-image prompts.

**Cross-platform by design**: installable in WorkBuddy, Claude Code, Cursor, and any other tool that supports Agent Skills. The skill itself consists only of `SKILL.md` (YAML frontmatter + instructions) and `references/` — no platform-specific tool calls.

No hardcoded accounts, characters, subjects, art styles, durations, or segment counts — the art style and timing are confirmed by the user step by step during the conversation.

## Key Features

- **Three-step gated workflow**: expand the plot and confirm the art style → propose a total duration → generate segmented scripts and asset images only after the duration is confirmed. Each step pauses for user confirmation.
- **Full asset-image set**: every character state, group shots, key props, and each scene gets its own prompt, with the user-confirmed art-style string written out verbatim in every single prompt.
- **Seven pitfall rules**: never treat a scene image as a standalone shot, never let the weather drift, never generate extra hands; plus dialogue added verbatim to the script, no character appearance or outfit drift across segments, no text subtitles in the frame, and one active action per shot.
- **Universal adaptability**: works with any subject, art style, or duration.

## Repository Structure

```
zimeiti-rewrite-script-style/
├── SKILL.md                    # Skill definition (YAML frontmatter + instructions)
├── references/
│   ├── workflow.md             # Details of the three gated steps
│   ├── hard-rules.md           # Hard constraints, three core pitfalls, iteration rules
│   ├── project-profile.md      # Per-task variable sheet (collected from scratch, no defaults)
│   ├── seedance-spec.md        # Seedance 2.5 template, ≤15s segmentation, asset images, QA
│   └── example-60s.md          # Neutral placeholder delivery-format example
└── skill-icon.png              # Skill icon (512×512, optional)
```

## Installation

Agent Skills are discovered by directory: simply copy the entire `zimeiti-rewrite-script-style` folder into your tool's skills directory. Common tools are listed below; other compatible tools work the same way.

### WorkBuddy

1. Copy the entire folder to:
   - Windows: `%USERPROFILE%\.workbuddy\skills\`
   - macOS / Linux: `~/.workbuddy/skills/`
2. Restart WorkBuddy and invoke it with `@skill:zimeiti-rewrite-script-style` in a conversation.

### Claude Code

1. Copy the entire folder to `~/.claude/skills/zimeiti-rewrite-script-style/`
   - For a single project only, place it under `.claude/skills/` in the project root instead.
2. Restart the session and invoke it with `/zimeiti-rewrite-script-style`.

### Cursor (2.4+)

1. Copy the entire folder to `~/.cursor/skills/zimeiti-rewrite-script-style/` (or `~/.agents/skills/`).
2. Restart Cursor and invoke it with `/zimeiti-rewrite-script-style`.

### Other tools

Place the folder in the tool's skills directory (usually `~/.<tool-name>/skills/`). If the tool supports project-level skills, you can also put it in the project's skills directory.

## About the frontmatter

The frontmatter in `SKILL.md` contains the standard `name` and `description` fields, plus marketplace display fields (`display_name`, `description_zh`, `description_en`, `examples_zh`, `examples_en`, `version`, `author`) and `agent_created: true`. Tools such as Claude Code and Cursor only read `name` and `description`; the extra fields are ignored and do not affect usage.

## Usage

Invoke the skill by name (or just say one of the trigger words) and provide your plot, storyboard, scene description, or video copy. The skill will first expand the plot and ask you to confirm the art style, then provide a duration assessment, and only after confirmation will it output the segmented script and asset images.

Trigger words: storyboard, scene description, plot expansion, duration assessment, segmented script, asset images, Seedance 2.5.

## Publishing to a skill marketplace (optional)

To publish on the WorkBuddy Open Platform: zip `SKILL.md` + `references/` (the icon is selected separately and does not go into the zip), then go through developer verification → publish skill → upload the zip → review. Other marketplaces have their own packaging requirements.

## License

MIT
