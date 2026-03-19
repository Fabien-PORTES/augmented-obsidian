# AGENTS.md - Obsidian Integration Guide

This document defines the instructions for LLMs and AI Agents to process repository data into the Obsidian Consultant Workspace. It ensures consistency in folder structure, linking, and tagging strategies.

## Obsidian Architecture (PARA)

The vault follows a modified PARA structure. When creating notes, place them in the appropriate directory and ensure bi-directional linking.

- **00_Dashboard**: Maps of Content (MOCs) and central indices.
- **05_Inbox**: Temporary landing for un-categorized notes.
- **10_Clients**: Client-specific projects and meetings (e.g., AirFrance).
- **15_People**: Individual notes for contacts (`[[Firstname Lastname]]`).
- **20_Topics & Knowledge**: Methodologies, frameworks, and reusable IP.
- **25_Internal**: Internal business operations and recruitment.
- **30_Daily_Log**: Chronological daily notes (`[[YYYY-MM-DD]]`).
- **35_Management**: Dedicated notes for direct reports.
- **40_Templates**: Reusable note structures.
- **50_Attachments**: Images, PDFs, and other binary files.
- **99_Archive**: Decommissioned or completed projects.

### Bi-directional Linking (WikiLinks)
Obsidian relies on internal WikiLinks to connect concepts. Proactive linking is mandatory.
- **Link Syntax**: Use `[[Page Name]]`. Do NOT include the `.md` extension.
- **Display Text**: Use `[[Page Name|display text]]` for different grammar.
- **Headings**: Use `[[Page Name#Heading Name]]` for deep links.
- **Proactive Linking**: Wrap key entities, concepts, or project names in `[[ ]]` even if the target page doesn't exist yet.

### Direct Filesystem Interaction (obsidian_fs Skill)
We do NOT use the Obsidian MCP server. Use the `obsidian_fs` skill guidelines:
- **Vault Root**: `C:\Users\t377767\obsidian\extended-memory`.
- **Atomic Operations**: Always read the file first, then perform atomic updates (frontmatter + body).
- **Metadata**: Every note MUST have YAML frontmatter with `aliases`, `tags`, `created`, and `updated`. Update `updated` on every modification.
- **Search**: Use `grep_search` and `list_dir` for navigation and discovery.

## Tagging Strategy

Use tags for broad thematic categorization that crosses folder boundaries.

### 1. Status & Actionability
- `#status/blocked`: Applied to issues hindering progress (e.g., IDMC, MFT, Spotfire).
- `#status/urgent`: Applied to high-priority program notes or critical challenges.
- `#status/in-progress`: Applied to active workstreams or tasks currently being executed.

### 2. Move Groups (MG) & Domains
- `#mg/3`, `#mg/5`, `#mg/9`: Tracks waves/syncs for specific migration groups.
- `#mg/cargo`: Applied to all Cargo-related meeting notes and personnel (e.g., Marine Lahalle).
- `#domain/cargo`: General domain marker for Cargo.

### 3. Technology & Methodology
- `#tech/idmc`: Links Informatica Data Management Cloud knowledge.
- `#tech/dvt`: Marks Data Validation Tool related syncs and notes.
- `#tech/copilot`: Tracks notes related to GitHub Copilot training.
- `#tech/teradata`: Flags legacy architecture and migration topics.
- `#tech/bq`: BigQuery related infrastructure and topics.
- `#tech/gcp`: General Google Cloud Platform capabilities.
- `#tech/dataproc`: Dataproc optimization and operations.
- `#tech/gcs`: Google Cloud Storage patterns.
- `#tech/cicd`: CI/CD processes, actions, and integrations.
- `#tech/mft`: Managed File Transfer.
- `#tech/bits`: Legacy TCS row testing tool.

### 4. Meeting & Interaction Types
- `#type/meeting`: Standard tag for all daily/project syncs.
- `#type/poc`: Indicates experimental workflows (e.g., DVT, Shift-Left Testing).
- `#type/training`: Applied to educational sessions.
- `#type/daily`: Applied to all Daily Log entries.

### 5. Organizational & Personnel Roles
- `#org/airfrance`, `#org/tcs`, `#org/utb`, `#org/internal`: Marks the company/organization affiliation.
- `#role/pm`, `#role/relay`, `#role/developer`, `#role/test`, `#role/architect`, `#role/po`: Denotes primary project role.

### 6. Thematic Tags
- `#migration`: Tracks core migration workstreams and specific program initiatives.
- `#team/[name]`: Applied to product teams (e.g., `#team/cargo`). Applied to Team MOCs and all event notes relating to that team.
