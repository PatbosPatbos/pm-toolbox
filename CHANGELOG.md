# Changelog

All notable changes to PM Toolbox will be documented in this file.

## [2.4.0] - 2026-10-08

> We just passed 13,000 installations. Thank you for all the great feedback!

- New icon.
- Reply to comments from the comments panel.
- Find and replace in kanban boards (`Cmd/Ctrl+H`).
- Sort CSV and TSV files by clicking a column header.
- Paste or drop images to save them to your attachments folder.
- See a warning when a file changes on disk while you have unsaved edits, with options to compare or reload.
- Updated third-party libraries, including the PDF viewer's engine, with the latest security fixes.
- Many bug fixes and performance improvements, including fixes for comments, tables, kanban boards, and AI change review.

## [2.3.0] - 2026-05-12

> We just hit 6,600 installations. Thank you for testing new features and helping sort out bugs!

- AI Diff Mode and comments are on for everyone.

## [2.2.1] - 2026-05-08

- Minor fixes and improvements.

## [2.2.0] - 2026-04-10

> Celebrating 5,000+ installations — thank you for the support and feedback!

- Comments: Select text and click the comment icon to add comments. View, edit, and delete from the dedicated comments panel.
- Export: Click the "Toolbox menu" in the top left corner of the text editor to export as PDF, HTML, or markdown.
- Fixed a bug on callout blocks.

## [2.1.2] - 2026-04-04

- Bug fixes

## [2.1.1] - 2026-04-04

- Bug fixes

## [2.1.0] - 2026-04-03

- RTL (right-to-left) language support for Arabic, Hebrew, and other RTL scripts.
- Auto-detect text direction from document content.
- New "Set text direction" command for quick switching.
- Add multiple kanban-cards by pressing enter to create a new in the same lane.

## [2.0.2] - 2026-04-01

- Small fixes and improvements

## [2.0.1] - 2026-03-24

- Small fixes and improvements

## [2.0.0] - 2026-03-23

> Huge update! Thanks to reaching 3,300+ installations. This is a big 2.0 version, rebuilt from the ground up taking in all learnings and feedback from the community. 

- Review what the AI changed using AI Diff mode. 
- Full screen mermaid diagrams
- Highlight and create links by selecting text
- Improved design and user experience throughout all block types.
- More settings to customize PM Toolbox to fit your preferences.
- Built on CodeMirror 6 (Same as Obsidian)

### Changed

- PM Toolbox 2.0 is built on CodeMirror6 (same as Obsidian) for markdown and kanban editing.


## [1.7.0] - 2026-02-25

- Updated to support mermaid version 10.9.3, enabling mindmap and other modern diagram types.


## [1.6.3] - 2026-02-24

- Small fixes and improvements

## [1.6.2] - 2026-02-21

- Fixed a bug that could occur causing the cursor to end up in the beginning of the row instead of the end

## [1.6.1] - 2026-02-21

- Select text area width in settings — together with text size, customize the editor to fit your preferences

## [1.6.0] - 2026-02-21

### Added

- Search & Replace for the text editor (Cmd/Ctrl+F to find, Cmd/Ctrl+H to replace)
- Search & Replace for Kanban boards
- Word and line counter displayed in the status area
- Text scaling setting to support larger displays (see extension settings)

## [1.5.4] - 2026-02-15

- Fixed a cursor placement issue that could happen at rare occasions

## [1.5.3] - 2026-02-15

- Added command to quickly enable/disable the extension

## [1.5.2] - 2026-02-11

- Small fixes and improvements

## [1.5.1] - 2026-02-10

- Small fixes and improvements

## [1.5.0] - 2026-02-10

> Huge update! Thanks to reaching 1,100+ installations in just 2 weeks, PM Toolbox is completely free to use, with every feature included.

### Added

- Reorder blocks by drag and drop Notion style (was promised from the start but other things came in between)
- Switch between Serif and SansSerif fonts for headings and body separately as well as alignmment.
- Extension now support Wiki-style links as well as markdown links (use links in slash command menu to add a file quickly) or just type "[[" to search.
- Upgraded code blocks now syntax based on code language.
- Kanban cards now support [[ Wiki links to link a card to a .md doc.

### Changed

- Callout blocks with Github standardized types (right click to switch)

### Fixed

- Smaller tweaks to make the experience

## [1.4.3] - 2026-02-09

### Changed

- Small fixes and improvements

## [1.4.1] - 2026-02-06

### Fixed

- Slash menu no longer stays open when typing a space after `/`

## [1.4.0] - 2026-02-05

### Added

- Image support — drag into the editor with Shift held or use `/image` slash command
- Configurable asset folder in extension settings; defaults to the same folder as the `.md` file

## [1.3.4] - 2026-02-03

### Fixed

- Indented checkboxes now have proper line breaks

## [1.3.3] - 2026-02-02

### Fixed

- Cursor no longer jumps when outline panel appears

## [1.3.2] - 2026-02-02

### Fixed

- Cut (Cmd/Ctrl+X) now correctly copies text to clipboard before deleting

## [1.3.1] - 2026-02-02

### Changed

- Small fixes and improvements

## [1.3.0] - 2026-02-02

### Added

- You can now quickly add links to other documents using /links

## [1.2.4] - 2026-01-29

### Changed

- Small improvements and fixes

## [1.2.3] - 2026-01-29

### Changed

- Small fixes and improvements

## [1.2.1] - 2026-01-28

### Changed

- Kanban board cards now show checkmark when marked as done
- Minor fixes and improvements

## [1.1.0] - 2026-01-26

### Added

- Table context menu with right-click support for quick editing
- Insert rows above/below and columns left/right
- Delete rows and columns
- Table size picker in slash menu for creating tables with custom dimensions
- Visual grid selector (up to 10x10) for intuitive table creation

## [1.0.2] - 2026-01-25

### Changed

- Minor improvements

## [1.0.0] - 2026-01-24

### Changed

- Smaller improvements

## [0.9.9] - 2026-01-20

### Added

- Read-only file viewers for PDF, Word (.docx), Excel (.xlsx), and CSV files
- PDF viewer with page navigation and zoom controls
- Word document viewer with formatted preview
- Excel viewer with sheet tabs and cell navigation
- CSV viewer with sortable table display

## [0.9.5] - 2026-01-19

## Changed

- Improved kanban card rendering with tag support
- Bug fixes and stability improvements

## [0.9.4] - 2026-01-15

### Added

- Kanban board editor for `.kanban` files
- Drag-and-drop task management
- Checkbox toggle support in kanban cards

### Changed

- Various bug fixes
