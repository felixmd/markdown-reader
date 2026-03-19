# Markdown Reader

A modern, sleek web-based markdown editor and previewer with diagram support and export capabilities.

## Features

- **Dual-pane layout** — Edit markdown on the left, see live preview on the right
- **Diagram support** — Render Mermaid diagrams from code blocks
- **Syntax highlighting** — Code blocks are beautifully highlighted
- **Export to PDF** — Generate multi-page PDF documents
- **Copy to clipboard** — Copy rendered HTML with one click
- **Responsive design** — Works on desktop and mobile

## Usage

Simply open `index.html` in your browser. No server or build step required.

### Editing Markdown

1. Paste or type your markdown in the left pane
2. Click "Convert Markdown" to render
3. Use the header buttons to copy or export

### Mermaid Diagrams

Create diagrams using fenced code blocks with the `mermaid` language:

````markdown
```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Action 1]
    B -->|No| D[Action 2]
```
````

### Export

- **PDF** — Downloads a multi-page PDF of your rendered markdown
- **Copy** — Copies the HTML to your clipboard for pasting elsewhere

## Tech Stack

- [marked.js](https://marked.js.org/) — Markdown parsing
- [mermaid](https://mermaid.js.org/) — Diagram rendering
- [highlight.js](https://highlightjs.org/) — Syntax highlighting
- [html2canvas](https://html2canvas.hertzen.com/) + [jsPDF](https://github.com/parallax/jsPDF) — PDF export

## License

MIT
