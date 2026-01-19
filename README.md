# PM Toolbox

A better markdown editing and kanban board experience for product builders.

**[Install from VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=MakeBetterProducts.pm-toolbox)**

## Overview

PM Toolbox transforms your markdown files into a beautiful visual editing experience while keeping everything in standard markdown format. No proprietary formats, no lock-in.

## Features

### WYSIWYG markdown editor

- Real-time rendering as you type
- Full markdown syntax support
- Automatic dark/light theme matching

### Slash command menu

Type `/` to open a Notion-style command palette:

- **Text blocks:** Headings (H1-H3), paragraphs, quotes
- **Lists:** Bullet, numbered, checkbox
- **Media:** Code blocks, tables, dividers
- **Diagrams:** Mermaid flowcharts
- **Templates:** Your custom templates (if configured)

### Kanban boards

Visual task management from markdown:

- H2 headings (`## Column`) become columns
- Checkbox items (`- [ ] Task`) become cards
- Drag and drop between columns
- Toggle task completion with checkboxes

### Mermaid diagrams

- Insert via slash menu or write manually
- Interactive zoom and pan controls
- Theme-aware rendering

### Custom templates

Create reusable content blocks:

- Load from a configured folder
- YAML frontmatter for metadata
- Template variables: `{{date}}`, `{{time}}`, `{{author}}`, etc.

## Getting started

1. Open any `.md` file
2. Right-click and select "Open With..." then "PM Toolbox"
3. Start typing or use `/` to insert blocks

For kanban boards:

- `.kanban` files open automatically as boards (just rename a `.md` file)
- Or right-click any `.md` file and select "Kanban Board"

## Configuration

| Setting                                | Description                                    | Default |
| -------------------------------------- | ---------------------------------------------- | ------- |
| `pmtoolbox.templateFolder`             | Path to folder containing template `.md` files | (empty) |
| `pmtoolbox.kanban.displayCardCheckbox` | Show checkboxes on kanban cards                | `true`  |

## Licensing

PM Toolbox includes a **30-day free trial**. After the trial expires, the editor enters read-only mode until a license is purchased.

- **Trial period:** 30 days of full functionality
- **After trial:** View files in read-only mode
- **License:** One-time purchase at [makebetterproducts.gumroad.com](https://makebetterproducts.gumroad.com/l/notebook-md)

## Support

- **Issues:** [GitHub Issues](https://github.com/PatbosPatbos/pm-toolbox/issues)
- **Email:** [support@makebetterproducts.com](mailto:support@makebetterproducts.com)

## Requirements

- VS Code 1.85.0 or later
