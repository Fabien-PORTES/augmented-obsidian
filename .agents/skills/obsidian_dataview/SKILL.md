---
name: obsidian_dataview
description: "Expert in building complex Dataview queries (DQL and DataviewJS) for an Obsidian PARA vault."
---

# Obsidian Dataview Expert Skill

This skill enables the creation of powerful, optimized Dataview queries to visualize and manage knowledge within the Obsidian PARA vault.

## Core Concepts

### Dataview Query Language (DQL)
DQL is a SQL-like language for basic filtering and displaying of note metadata.
- **Commands**: `LIST`, `TABLE`, `TASK`, `CALENDAR`.
- **Clauses**: `FROM` (folder/tag), `WHERE` (filter), `SORT` (order), `GROUP BY` (aggregate), `FLATTEN` (unroll arrays).

### DataviewJS
A powerful JavaScript API for complex logic, multi-step filtering, and custom rendering.
- **Entry Point**: `dv.pages("query")`.
- **Rendering**: `dv.table(headers, data)`, `dv.list(elements)`, `dv.taskList(tasks)`.

## Best Practices

- **Limit Scope**: Always use `FROM` or `dv.pages()` with specific folders or tags to maintain vault performance.
- **Consistent Metadata**: Rely on the tags and folder structure defined in `AGENTS.md`.
- **Identifiers**: Always use ` ```dataviewjs ` (not ` ```javascript `).
- **Date Handling**: Use Luxon methods (e.g., `.toISODate()`, `.toMillis()`) when working with Dataview dates.
- **Sorting**: In DataviewJS, use native array sorting: `rows.sort((a,b) => b.ms - a.ms)`.

## Vault-Specific Examples

### 1. Team MOC Tracker (Latest Meeting + Content Parsing)
This advanced view tracks the last time a meeting was held for each product team and extracts participants directly from the body text.
```markdown
```dataviewjs
const mocs = dv.pages('"00_Dashboard"').filter(p => p.file.name.includes("Team MOC"));

const rows = await Promise.all(mocs.map(async p => {
    const domainTags = (p.file.etags || []).filter(t => t.startsWith("#mg/") || t.startsWith("#domain/"));
    
    const meetings = dv.pages("#type/meeting").filter(m => {
        const hasSharedTag = domainTags.some(t => (m.file.etags || []).includes(t));
        const isLinked = p.file.outlinks.some(l => l.path === m.file.path);
        return hasSharedTag || isLinked;
    });

    const latestMeeting = meetings.sort(m => m.file.day || m.date || m.file.mday, 'desc')[0];
    const latestDate = latestMeeting ? (latestMeeting.file.day || latestMeeting.date || latestMeeting.file.mday) : null;
    
    let involved = "N/A";
    if (latestMeeting) {
        involved = latestMeeting.participants || latestMeeting.attendees;
        if (!involved || involved === "N/A" || (Array.isArray(involved) && involved.length === 0)) {
            const content = await dv.io.load(latestMeeting.file.path);
            const match = content.match(/\*\*(?:Participants|Attendees)\*\*:\s*(.*)/i);
            if (match) involved = match[1].trim();
            else involved = "N/A";
        }
    }
    
    return {
        link: p.file.link,
        date: latestDate ? (latestDate.toISODate ? latestDate.toISODate() : latestDate) : "None",
        people: involved,
        ms: latestDate ? (latestDate.toMillis ? latestDate.toMillis() : new Date(latestDate).getTime()) : 0
    };
}));

// Ascending or Descending sort
rows.sort((a, b) => b.ms - a.ms);

dv.table(["Team MOC", "Latest Meeting", "Involved"], rows.map(r => [r.link, r.date, r.people]));
```
```

### 2. Recent Meeting Rollup (Content-Aware)
Extracts participants from the line `**Participants**: [[Name]]` or `**Attendees**: [[Name]]`.
```markdown
```dataviewjs
const meetings = dv.pages("#type/meeting")
    .filter(m => m.file.day && m.file.day >= dv.date('today').minus({ days: 30 }))
    .sort(m => m.file.day, 'desc');

const rows = await Promise.all(meetings.map(async m => {
    let involved = m.participants || m.attendees;
    if (!involved || involved === "N/A" || (Array.isArray(involved) && involved.length === 0)) {
        const content = await dv.io.load(m.file.path);
        const match = content.match(/\*\*(?:Participants|Attendees)\*\*:\s*(.*)/i);
        if (match) involved = match[1].trim();
        else involved = "N/A";
    }
    return [m.file.link, m.file.day.toISODate(), involved];
}));

dv.table(["Meeting", "Date", "Involved"], rows);
```
```

## Troubleshooting & Advanced Tips

### Content Extraction
If metadata is not in frontmatter, use `await dv.io.load(path)` to get raw text and regex to find values.
```javascript
const content = await dv.io.load(p.file.path);
const val = (content.match(/Key:(.*)/) || [])[1];
```

### Date Extraction
- **`file.day`**: Extracts date from `YYYY-MM-DD` filenames.
- **Luxon**: Dataview dates are Luxon objects.
