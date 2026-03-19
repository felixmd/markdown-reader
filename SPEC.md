# Markdown Reader - Specification

## Project Overview
- **Project Name**: Markdown Reader
- **Type**: Web-based single-page application
- **Core Functionality**: A dual-pane markdown editor/previewer with diagram support, export capabilities, and modern light theme
- **Target Users**: Developers, writers, and anyone who works with markdown

---

## Visual & UI Specification

### Design System
Clean, modern light theme with crisp whites, subtle shadows, and indigo accents.

### Layout Structure
- **Split-pane layout**: 50/50 horizontal split with 16px padding (responsive to stack vertically on mobile)
- **Left pane**: Markdown input editor with "Edit" badge
- **Right pane**: Rendered HTML output with "Rendered" badge
- **Header bar**: Logo + title, action buttons (Copy, PDF)
- **Resizer**: Thin bar between panes with hover indicator

### Color Palette
- **Background Base**: `#f8fafc` (cool off-white)
- **Background Elevated**: `#ffffff` (pure white cards)
- **Background Subtle**: `#f1f5f9` (light gray for contrast areas)
- **Border**: `#e2e8f0` (light gray)
- **Border Strong**: `#cbd5e1` (medium gray for emphasis)
- **Text Primary**: `#0f172a` (near black)
- **Text Secondary**: `#475569` (medium gray)
- **Text Muted**: `#94a3b8` (light gray)
- **Accent**: `#6366f1` (indigo)
- **Accent Light**: `#818cf8` (light indigo)
- **Accent Background**: `#eef2ff` (very light indigo)
- **Success**: `#10b981` (green)
- **Success Background**: `#d1fae5` (light green)

### Typography
- **Font (UI)**: "Plus Jakarta Sans" (Google Fonts) - modern, clean
- **Font (Editor)**: "JetBrains Mono" (Google Fonts) - monospace
- **Font (Preview)**: "DM Sans" (Google Fonts) - readable body text

### Visual Effects
- **Cards**: White backgrounds with subtle shadows
- **Buttons**: Pill-shaped with gradient primary, outlined secondary
- **Logo**: Indigo gradient square with document icon
- **Pane badges**: Small "Edit" and "Rendered" tags in accent colors
- **Resizer**: Subtle bar that highlights indigo on hover
- **Code blocks**: Dark slate background (#1e293b) for contrast
- **Scrollbars**: Light gray, matching theme

---

## Component Specification

### Header Bar
- Height: 64px
- White background with bottom border
- Logo: 34px gradient indigo square with document icon
- Title: Bold dark text
- Action buttons: Copy (clipboard icon), PDF (file icon)

### Left Pane - Markdown Editor
- **Textarea** with JetBrains Mono font, 0.875rem
- **Convert button**: Full-width gradient primary button
- **Placeholder**: Helpful example markdown

### Right Pane - Preview
- **Rendered HTML** with DM Sans prose styling
- **Empty state**: Centered icon + message
- **Scrollable** independently

### Action Buttons
- **Convert Button**: Gradient indigo-to-purple, white text
- **Copy Button**: White with border, darkens on hover
- **PDF Button**: White with border, darkens on hover

---

## Functionality Specification

### Core Features

1. **Markdown Parsing**
   - Use `marked.js` for markdown-to-HTML conversion
   - Support: headings, paragraphs, bold/italic, links, images, lists, code blocks, tables, blockquotes, horizontal rules

2. **Diagram Support**
   - Use `mermaid.js` for rendering diagrams from ```mermaid blocks
   - Support: flowcharts, sequence diagrams, class diagrams, state diagrams

3. **Code Syntax Highlighting**
   - Use `highlight.js` for code blocks
   - Theme: github-dark (dark code blocks for contrast)

4. **Export to PDF**
   - Use html2canvas + jsPDF for multi-page PDF generation
   - Inline code styled with accent color

5. **Copy to Clipboard**
   - Copy rendered HTML content
   - Visual feedback: button turns green with "Copied!" text for 2 seconds

### User Interactions
1. User pastes/types markdown in left pane
2. User clicks "Convert Markdown" button
3. Markdown is parsed and rendered in right pane with diagrams
4. User can export as PDF or copy to clipboard

---

## Technical Specification

### Libraries (CDN)
- `marked.min.js` - Markdown parsing
- `mermaid.min.js` - Diagram rendering
- `highlight.min.js` - Code syntax highlighting
- `html2canvas` + `jspdf` - PDF export

### File Structure
Single `index.html` with embedded CSS and JavaScript.

---

## Acceptance Criteria

1. ✅ Two-pane layout with editor on left, preview on right
2. ✅ Modern light theme with crisp whites and indigo accents
3. ✅ Markdown input with working convert button
4. ✅ Rendered output supports: headings, bold, italic, links, lists, code blocks, tables, blockquotes
5. ✅ Mermaid diagrams render correctly from ```mermaid blocks
6. ✅ Code blocks have syntax highlighting with dark theme
7. ✅ Export PDF button generates multi-page PDF
8. ✅ Copy button copies HTML and shows confirmation
9. ✅ Responsive layout (stacks on mobile)
10. ✅ Smooth transitions and hover states on all interactive elements
