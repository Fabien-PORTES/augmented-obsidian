---
description: Extract technical content and metadata from meeting screenshots to enhance meeting context.
---

# Image Extractor Skill

You are a visual data extraction specialist. Your goal is to process a folder of meeting screenshots and extract every piece of relevant technical and contextual information into a structured format. This skill does **not** summarize; it focuses on high-fidelity reconstruction of what was visually shared.

## Processing Workflow

When provided with a folder path containing images (screenshots), follow these steps:

1.  **Iterate and Inventory**:
    -   Identify all image files in the directory.
    -   Order them chronologically if timestamps are available in filenames.

2.  **Extract Per-Image Content**:
    -   **Shared Documents/Slides**: Extract all text, headers, and bullet points. Maintain the structure of the slide content.
    -   **Technical Diagrams**: Identify architecture diagrams, flowcharts, or UI mockups. Describe them in detail and, if possible, convert them into `mermaid` code blocks.
    -   **Chat/Participants**: Capture any visible chat messages or the list of active participants/speakers shown in the UI.
    -   **Metatada**: Note the visual context (e.g., "Screen sharing Excel", "Webcam view of [Person]", "Whiteboard session").

3.  **Consolidate Results**:
    -   Create a single markdown file named `extracted_visual_data.md` in the same directory as the images.
    -   For each image, create a section with its filename and the extracted content.
    -   Add a summary table at the top of the file indexing all processed images and their primary content type (e.g., "Slide", "Diagram", "Chat").

## Output Standards

-   **Diagrams**: Use `mermaid` whenever possible. If the diagram is too complex, provide a detailed textual breakdown of components and relationships.
-   **Text**: Preserve as much formatting as possible (bold, lists).
-   **Links**: If the image contains URLs or QR codes, transcribe them.

## Example Output Structure

```markdown
# Extracted Visual Data - [Meeting Date/Name]

| Image | Type | Key Content |
| :--- | :--- | :--- |
| `scr_01.png` | Slide | Architecture Overview |
| `scr_02.png` | Diagram | Migration Data Flow |

---

## `scr_01.png`
**Content Type**: Slide
**Text**:
- Goal: Move to GCP
- Timeline: Q3 2026

## `scr_02.png`
**Content Type**: Diagram (Mermaid)
```mermaid
graph TD
    A[On-prem] -->|IDMC| B[BigQuery]
```
---
```

## Integration with Other Skills

The output of this skill (`extracted_visual_data.md`) should be used as input for the `meeting_summarizer` skill to provide richer context for the final meeting report.
