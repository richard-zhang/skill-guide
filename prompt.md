# PDF to Canonical Markdown Conversion Task

**Objective:** Extract content from a multi-column PDF document and convert it into a single, high-quality, "canonical" `README.md` file. The output must be semantically structured, human-readable, and free of PDF artifacts.

**Input:** A PDF file (e.g., `The-Complete-Guide-to-Building-Skill-for-Claude.pdf`).
**Output:** A single `README.md` file.

## Detailed Instructions

### 1. Layout Analysis & Extraction
*   **Column Handling:** The source PDF likely uses a **multi-column layout** (e.g., 2 columns). Do not simply extract text linearly if it results in interleaved sentences. You must analyze the layout (using Python scripts or advanced reading tools) to serialize the text in logical reading order (Column 1 -> Column 2 per page).
*   **Artifact Removal:** Detect and remove recurring page artifacts:
    *   Page numbers (e.g., "4", "Page 28").
    *   Running headers/footers (e.g., "Chapter 1", "Fundamentals 4").
    *   Redundant title repetitions at page breaks.

### 2. Semantic Markdown Formatting
*   **Headers:** Map visual hierarchy to Markdown headers.
    *   Chapter titles -> `# Chapter X`
    *   Section titles -> `## Title`
    *   Subsections -> `### Title`
*   **Lists:** Convert all bullet characters (•, –, *, etc.) to standard Markdown list syntax (`-` or `*`). Ensure nested lists are indented correctly (2 or 4 spaces).
*   **Table of Contents:**
    *   **Do not** keep page numbers.
    *   **Do** generate a functional Markdown TOC with anchor links (e.g., `- [Introduction](#introduction)`).
*   **Tables:** Detect tabular data (rows/columns) and format them as valid Markdown tables (`| Header | Header |` followed by `|---|---|`).

### 3. Technical Content Handling (Critical)
*   **Code Blocks:** Detect code snippets, YAML frontmatter, or scripts.
    *   Wrap them in triple backticks with the correct language identifier (e.g., ` ```yaml `, ` ```python `).
    *   **Dedentation:** Ensure the code *inside* the block is dedented so it starts at column 0 relative to the fence. Do not leave 3-4 spaces of indentation inside the block.
    *   **Fence Placement:** Ensure opening and closing fences are on their own lines.
*   **File Trees:** Specifically detect directory structures (lines containing `├──`, `└──`, `│`) and wrap them in ` ```text ` blocks to preserve alignment.

### 4. Refinement & Cleanup
*   **Whitespace:**
    *   Collapse multiple consecutive blank lines to a single blank line.
    *   Collapse multiple internal spaces in prose (e.g., `text     text` -> `text text`) *unless* it is a table or code block.
*   **Validation:**
    *   Compare the generated Markdown against the source text to ensure **no content was lost**. Pay special attention to "sidebar" content, "Checklists" (often indented), and "Reference" sections at the end of the document.
    *   Ensure no sections are truncated.

### 5. Execution Strategy
*   **Scripting:** Write robust Python scripts to handle the text processing rather than relying on simple regex replacement one-by-one.
*   **Verification:** Read the generated file periodically to check for common issues (broken tables, split headers, missing fences) and fix them immediately.

**Success Criteria:**
The resulting `README.md` should look like it was natively written in Markdown, not like a raw PDF dump. It should be navigable, stylistically consistent, and complete.
