# Short Video Script & Storyboard Writer (Generic Edition)

<p align="center">
  <img src="skill-icon.png" alt="Icon" width="160">
</p>

[简体中文](README.md) | English

A [WorkBuddy](https://www.workbuddy.cn/) Skill that turns a rough plot, storyboard, scene description, or existing video copy into ready-to-use **Seedance 2.5** segmented video prompts and a complete set of asset-image prompts.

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
└── skill-icon.png              # Skill icon (512×512)
```

## Installation

### Option 1: Copy into the WorkBuddy skills directory

1. Download or clone this repository.
2. Copy the entire `zimeiti-rewrite-script-style` folder into:
   - Windows: `%USERPROFILE%\.workbuddy\skills\`
   - macOS / Linux: `~/.workbuddy/skills/`
3. Restart WorkBuddy and invoke it with `@skill:zimeiti-rewrite-script-style` in a conversation.

### Option 2: Package as a zip and upload to the open platform

1. Zip the `SKILL.md` + `references/` folders from this repository (the icon is selected separately and does **not** go into the zip).
2. Sign in to the [WorkBuddy Open Platform](https://open.workbuddy.cn/) → developer verification → publish skill → upload the zip.

## Usage

Simply say "self-media script rewrite" (or the skill name) in a conversation and provide your plot, storyboard, scene description, or video copy. The skill will first expand the plot and ask you to confirm the art style, then provide a duration assessment, and only after confirmation will it output the segmented script and asset images.

Trigger words: storyboard, scene description, plot expansion, duration assessment, segmented script, asset images, Seedance 2.5.

## License

MIT
