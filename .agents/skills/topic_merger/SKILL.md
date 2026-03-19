---
name: topic_merger
description: "Consolidates multiple similar topic notes into a single note and updates all existing links across the vault to point to the new note."
---

# Topic Merger & Link Updating Skill

This skill allows you to clean up your Obsidian vault by merging redundant or similar topic notes. It ensures knowledge density and maintains semantic integrity by automatically updating all backlinks.

## Workflow: Merge & Re-link

When tasking with merging topics, follow this strict procedure:

### 1. Preparation & Synthesis
- **Identify Targets**: Gather the names of the source notes (old topics) and the target note name (new topic).
- **Search Content**: Read the content of all source notes.
- **Draft Consolidated Note**:
    - Use the **`.agents/templates/topic.md`** template as a lightweight structure.
    - Intelligently synthesize the content from the old notes. Group information naturally under the "Details" section using appropriate sub-headings. Do not force information into rigid categories if it doesn't fit the context.
    - Ensure all related entities (projects, people) are preserved in the "Related" section.
    - Populate the **"Merged From"** item in the Sources section with links to the old notes.
- **Write New Note**: Create the new note in `20_Topics & Knowledge/`.

### 2. Backlink Migration (The "Magic" Part)
For **each** old topic note:
1.  **Search for Backlinks**: Use `grep_search` with the query `[[Old Topic Name]]`.
2.  **Iterate and Update**:
    - For every note found in the search results:
    - Use `replace_file_content` to replace all occurrences of `[[Old Topic Name]]` with `[[New Topic Name]]`.
    - **CRITICAL**: Match the exact text including brackets. If the link uses an alias (e.g., `[[Old Topic Name|Display Text]]`), update it to `[[New Topic Name|Display Text]]`.

### 3. Cleanup & Archive
- **Tag Old Notes**: Update the source notes with `#status/archived` and include a link to the new target note: `Merged into [[New Topic Name]] on [[YYYY-MM-DD]]`.
- **Relocate**: Move the old source files to the `99_Archive/` folder using `run_command` (e.g. `mv`) to remove them from active directories.

## Guidelines
- **Atomicity**: Ensure the new note remains atomic and high-density. Remove redundant verbiage during synthesis.
- **Case Sensitivity**: Remember that Obsidian links on Linux are case-sensitive. Always verify the exact target note name.
- **Verification**: After updating links, perform one final search for the old topic name to ensure no mentions remain outside the archive.
