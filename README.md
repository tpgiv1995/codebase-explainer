# Codebase Explainer — Claude Code Skill

Generate a branded, interactive HTML walkthrough that explains how a codebase or tool works to non-technical stakeholders.

Point it at a repo, project folder, or uploaded files. Get back a professional, single-page HTML guide with animated diagrams, code-with-plain-English translations, glossary tooltips, and progressive depth from high-level overview down to implementation details.

## Who is this for?

**Working professionals** who need to understand a tool, application, or codebase they didn't build. Business analysts, project managers, system admins, or anyone who inherited a tool with no documentation.

No quizzes, no scores, no "check your understanding" gates. This is the documentation the original developer should have written but didn't.

## What it produces

A **single HTML file** — no dependencies, no setup, works offline. Includes:

- **Scroll-based sections** with progress tracking and keyboard navigation
- **Code to Plain English translations** — real code on the left, what it means on the right
- **Animated visualizations** — data flow animations, component chat simulations, architecture diagrams
- **Glossary tooltips** — hover any technical term for a plain-English definition
- **Practical callout boxes** — "Why this matters," "Watch out," "How you'd describe this"
- **Progressive depth** — starts at the big picture, zooms into implementation details

## Installation

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and working

### Install the skill

```bash
# Clone this repo
git clone https://github.com/tpgiv1995/codebase-explainer.git

# Copy the skill into your Claude Code skills directory
# (create the directory if it doesn't exist)
cp -r codebase-explainer ~/.claude/skills/codebase-explainer
```

Or manually: download this repo and copy the `codebase-explainer` folder (containing `SKILL.md`, `README.md`, and `references/`) into `~/.claude/skills/`.

### Verify installation

Open Claude Code and type any trigger phrase:

```
explain this codebase
```

Claude should respond with the skill's welcome message offering to generate a walkthrough.

## Trigger phrases

- "Explain this codebase"
- "How does this code work"
- "Create a walkthrough"
- "Make a user guide from this project"
- "Document how this tool works"
- "Turn this into a guide"
- "Technical explainer"
- "Interactive walkthrough"

## Customization

This skill ships with **Higginbotham** branding (Navy/Coral/Steel Blue palette, Arial typography). To adapt it for your own brand:

1. **`references/design-system.md`** — Update the color palette, typography, and spacing tokens
2. **`references/Higginbotham-Document-Style-Guide.md`** — Replace with your brand's voice, tone, and formatting rules
3. **`references/higginbotham_logo_kit.md`** — Replace the SVG logos with your own
4. **`SKILL.md`** — Find-and-replace "Higginbotham" with your brand name

The `references/interactive-elements.md` file contains reusable UI component patterns (animations, cards, flow diagrams) that are brand-agnostic and don't need modification.

## Skill structure

```
codebase-explainer/
├── SKILL.md                                    # Main skill instructions
├── README.md                                   # This file
└── references/
    ├── design-system.md                        # CSS tokens, typography, colors
    ├── interactive-elements.md                 # Animation and visualization patterns
    ├── Higginbotham-Document-Style-Guide.md    # Brand style guide
    └── higginbotham_logo_kit.md                # SVG logos for embedding
```

## Credits

Originally based on [codebase-to-course](https://x.com/zarazhangrui) by Zara. Adapted for branded professional walkthrough format with dark glassmorphism design system and extended interactive element library.

## License

MIT
