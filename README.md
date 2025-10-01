# ui-design-diff-agent

This project powers visual comparison between two UI design comps (A and B), extracting the design differences and translating them into implementation-ready requirements for engineering and design teams.

## Purpose

Automatically detect differences in color, layout, font, and component usage between two design comps, and express those differences as user stories and investigation tasks (spikes) suitable for Jira workflows.

## Key Features

### 1. PNG-Based Comparison (Vision Mode)
- Compare two `.png` design exports visually using GPT-4o's multimodal capabilities.
- Ideal for scenarios where Figma API access is not available.
- Inputs: `/images/compA.png` and `/images/compB.png`
- Output:
  - User stories
  - Spikes
  - Jira-ready Markdown

### 2. JSON-Based Comparison (Structured Mode)
- Compare Figma design structures using exported `.json` files.
- Enables more precise detection of differences in font, color, component structure.
- Inputs: `/docs/compA.json` and `/docs/compB.json`
- Output:
  - Same format as PNG mode

## Supported Difference Types

- **Color** — Button background, text color, theme consistency
- **Layout** — Alignment, padding, spacing, element positioning
- **Typography** — Font size, family, weight, letter spacing
- **Component Typing** — Button vs link, modal vs toast, etc.
- **Visual Artifacts** — Icons, borders, shadows, transparency

## Example Output

### Stories
```
As a user, I want the primary button to use color #0033AA instead of #0055FF,
so that the updated design is consistently applied.

As a user, I want the header font size to be increased from 16px to 18px and made bold,
so that it reflects the hierarchy in comp B.
```

### Spikes
```
Spike: Investigate if the current design system supports converting a footer link into a tertiary button component.
```

## Project Structure
```
ui-design-diff-agent/
├── README.md           # Project overview and usage
├── docs/               # JSON-based design exports for structured comparison
├── images/             # PNG-based design comps for visual comparison
├── src/                # Source code (PNG & JSON diff logic)
├── tests/              # Unit and integration tests
├── .github/workflows/  # CI/CD automation
└── package.json        # Node project metadata
```

## Getting Started

### PNG Compare Mode
1. Place `compA.png` and `compB.png` in `/images`
2. Run PNG comparison script (coming soon)

### JSON Compare Mode
1. Export `.json` files from Figma via API or plugin
2. Place `compA.json` and `compB.json` in `/docs`
3. Run the diff engine:
   ```bash
   npm install
   npm start
   ```

## Future Enhancements

- GPT-4o Vision fine-tuning prompts
- Drag-and-drop CLI interface
- Visual diff rendering overlay
- Jira API integration for automatic story creation

---

This agent helps designers and developers collaborate faster by turning subjective visual differences into concrete, actionable tasks — whether from image-based designs or structured metadata.
