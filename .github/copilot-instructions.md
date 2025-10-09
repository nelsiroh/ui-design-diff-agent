# Copilot Instructions for `ui-design-diff-agent`

## Project Overview
- This agent compares two UI design comps (A and B) to extract visual and structural differences, outputting actionable requirements for engineering and design teams.
- Supports both PNG-based (vision mode) and JSON-based (structured mode) comparisons.
- Outputs are user stories, spikes, and Jira-ready Markdown.

## Key Architectural Concepts
- **Vision Mode**: Compares `/images/compA.png` and `/images/compB.png` using multimodal AI (e.g., GPT-4o Vision). No Figma API required.
- **Structured Mode**: Compares `/docs/compA.json` and `/docs/compB.json` (Figma exports) for precise diffing of fonts, colors, and components.
- **Output Format**: Always generate user stories and spikes in clear, Jira-ready Markdown.

## Developer Workflows
- Place PNGs in `/images` or JSONs in `/docs` as appropriate.
- To run JSON diff: `npm install && npm start` (see README for details).
- PNG diff script is planned but not yet implemented.

## Project Conventions
- **Difference Types**: Color, layout, typography, component typing, and visual artifacts.
- **Output Examples**: See README for user story and spike templates.
- **Directory Structure**: 
  - `/src` — Source code for diff logic
  - `/docs` — JSON design exports
  - `/images` — PNG comps
  - `/tests` — Tests

## Integration Points
- Figma JSON exports (for structured mode)
- Jira (output is Jira-ready, future API integration planned)
- GPT-4o Vision (for PNG mode)

## Patterns & Practices
- Always express differences as user stories or spikes, not raw diffs.
- Use the README as the canonical source for workflow and output format.
- If adding new diff types or output formats, update the README and this file.

## References
- See `README.md` for detailed usage, output examples, and project purpose.
- Key files/directories: `/src`, `/docs`, `/images`, `/tests`, `README.md`
