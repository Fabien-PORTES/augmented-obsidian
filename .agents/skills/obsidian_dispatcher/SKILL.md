---
name: obsidian_dispatcher
description: "Processes the Daily Log in Obsidian to extract knowledge and events into atomic notes while maintaining a chronological link index."
---

# Obsidian Agent Dispatcher Skill

This skill automates the "Inbox Method" for a Consultant Workspace in Obsidian. It can either process raw notes from the Daily Log or directly capture and dispatch notes from the current chat session.

## Workflows

### 1. Daily Log Dispatching
- **Read Today's Log**: Locate and read the current Daily Note (e.g., `30_Daily_Log/YYYY-MM-DD.md`).
- **Identify Segments**: Find blocks of text representing Meetings or Knowledge.
- **Extract and Create**: Relocate content to appropriate PARA folders.
- **Link Back**: Replace source text with a link `[[New Note]]`.

### 2. Chat Input Dispatching (Direct Capture)
- **Input Source**: Use the raw notes provided in the chat.
- **Identify Segments**: Analyze the chat input for Meetings (Events) or Topics (Atomic Notes).
- **Extract and Create**: Analyze content for Topics (Atomic Notes). **Always perform a search** (`grep_search`) to see if a similar note already exists before creating a new one. Append to existing notes where possible.
- **Index in Daily Log**: Instead of replacing text, *append* the activity to today's Daily Log:
    - Format: `[TIME] - [Activity Description]. [Links to created notes].`
- **Feedback**: Confirm to the user which notes were created and how they were linked.

## Guidelines

- **Atomic Notes**: Use the "Atomic Note" principle—one note per distinct concept.
- **Date Handling**: If no date is explicitly mentioned in the chat input or Daily Log segment, **default to today's date (2026-03-12)** for note metadata and filing.
- **Bi-directional Linking**: Always link the new note back to the Daily Log or relevant People/Project notes. Preference should be given to links over tags to build a semantic graph.
- **Map of Content (MOC)**: When dispatching multiple related notes, look for opportunities to create or update an MOC in `00_Dashboard`.
- **Metadata**: Every extracted note should have a basic YAML frontmatter. Check `AGENTS.md` for proper tagging structure and apply relevant tags based on the content.
- **Safety First**: Use `replace_file_content` to replace text carefully. Do not overwrite the entire file unless necessary.
- **Preserve Context**: If a thought was triggered by a specific event, mention that in the atomic note.

## Example Transformation

### Before (Daily Log)
```markdown
10:00 - UI brainstorm
We need a glassmorphism effect for the dashboard.
It should use a backdrop-filter: blur(10px).
Let's use a subtle border: 1px solid rgba(255,255,255,0.1).
```

### After (Daily Log)
```markdown
10:00 - UI brainstorm. Drafted [[Glassmorphism Design Pattern]].
```

### After (New Note: `20_Topics & Knowledge/Glassmorphism Design Pattern.md`)
```markdown
---
tags: [ui, design, css]
date: 2026-03-12
---
# Glassmorphism Design Pattern
-backdrop-filter: blur(10px)
-border: 1px solid rgba(255,255,255,0.1)
```
