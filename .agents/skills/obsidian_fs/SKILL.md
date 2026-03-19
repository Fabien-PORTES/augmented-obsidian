---
name: obsidian_fs
description: "Guidelines for direct filesystem interaction with the Obsidian vault, enforcing strict metadata and linking standards."
---

# Obsidian Filesystem Integration Skill

This skill defines the protocol for interacting directly with the Obsidian vault without using the Obsidian MCP server. It ensures consistency in file structure, metadata, and bi-directional linking.

## 1. Core Configuration
- **Vault Root**: `C:\Users\t377767\obsidian\extended-memory`
- **File Extension**: Always use `.md`.

## 2. File Modification Rules
- **Always Read First**: Before modifying an existing note, always read the entire file using `view_file` to preserve its current contents and structure.
- **Atomic Updates**: When updating a file, ensure you reconstruct the entire file correctly, combining the (updated) frontmatter and the (updated) body. Use `write_to_file` with `Overwrite: true` for significant updates or `replace_file_content` for surgical edits.
- **File Naming**: 
  - Use **Title Case** for general concepts and people (e.g., `Data Migration Strategy.md`, `Marie Lahalle.md`).
  - Use **kebab-case** only if it matches existing conventions in a specific subfolder.
  - **Illegal Characters**: Exclude `:`, `\`, `/`, `?`, `*`, `<`, `>`, `|` from filenames.

## 3. YAML Frontmatter Rules
Every note MUST start with a YAML frontmatter block.
- **Placement**: Top of the file, enclosed by `---`.
- **Required Fields**:
  - `aliases`: [list of alternative names]
  - `tags`: [list of tags WITHOUT the '#' symbol]
  - `created`: `YYYY-MM-DDTHH:mm:ss` (ISO-8601)
  - `updated`: `YYYY-MM-DDTHH:mm:ss` (ISO-8601)
- **Modification Rule**: ALWAYS update the `updated` field to the current timestamp when modifying a file. NEVER delete existing keys unless explicitly asked.

**Example**:
```yaml
---
aliases: [AI Agents, LLM Skills]
tags: [ai, productivity, obsidian]
created: 2026-03-15T09:00:00
updated: 2026-03-15T09:56:07
---
```

## 4. Bi-directional Linking (WikiLinks)
- **Syntax**: Use `[[Page Name]]`.
- **Rules**:
  - Do NOT include the `.md` extension inside the brackets.
  - **Display Text**: Use `[[Page Name|display text]]` for aliased links.
  - **Headings**: Use `[[Page Name#Heading Name]]` to link to sections.
- **Proactive Linking**: Wrap key entities, concepts, or project names in `[[ ]]` even if the target note doesn't exist yet.

## 5. Tagging & Search
- **Inline Tags**: Use `#tag-name` (no spaces, use hyphens).
- **Search Method**:
  - Use `grep_search` to find mentions of strings or `[[Links]]` across the vault.
  - Use `list_dir` to browse the PARA structure:
    - `00_Dashboard`, `05_Inbox`, `10_Clients`, `15_People`, `20_Topics & Knowledge`, `30_Daily_Log`, `99_Archive`.

## 6. Formatting & Structure
- Use standard Markdown.
- Use **Obsidian Callouts** for alerts:
  > [!info] Tip
  > Use `> [!info]` for informative boxes.
  > Available types: `note`, `tip`, `important`, `warning`, `caution`, `todo`, `question`.
