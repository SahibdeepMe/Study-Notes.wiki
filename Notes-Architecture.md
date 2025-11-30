# 🏗️ Notes Architecture

Each chapter in the repository is a standalone HTML file (`chapter-x.html`) designed for maximum portability and fast loading.

## File Structure Principles

1.  **Semantic HTML:** All content uses appropriate HTML5 tags (e.g., `<section>`, `<h2>`, `<aside>`) for screen reader accessibility and easy parsing.
2.  **Minimal Dependencies:** CSS is embedded directly in the `<style>` block of the HTML file to keep notes self-contained, requiring no external links.
3.  **Responsive First:** Notes are designed mobile-first, ensuring readability on any device.

## Key CSS Classes

| Class Name | Purpose | Example Use |
| :--- | :--- | :--- |
| `.concept-card` | Used for defining a major subject heading or an important definition box. | `<div class="concept-card">...</div>` |
| `.code-block` | Standardized styling for multi-line code or formulas. | Used for Python snippets, chemical equations, etc. |
| `.interactive-hint` | Used for content that is revealed on hover or click (simulating the 'animated preview' feel). | Optional text that expands on a concept. |

## Adding a New Chapter

When creating a new chapter, ensure you:
* Name the file clearly (e.g., `quantum-mechanics.html`).
* Update the main `index.html` file to include a new entry card pointing to your new file.
* Validate the HTML using a tool like the W3C Markup Validation Service.