---
date: <% moment(tp.file.title, "YYYY-MM-DD").format("YYYY-MM-DD") %>
tags:
  - daily
  - Routine
  - Todo
related:
  - "[[00-Daily]]"
goal-type: daily
goal-horizon: 1-day
parent-goals: ["[[06-ROUTINES/Weekly/<% moment(tp.file.title, "YYYY-MM-DD").format("gggg-[W]ww") %>]]"]
---
# Daily Notes - <% moment(tp.file.title, "YYYY-MM-DD").format("dddd, MMMM D, YYYY") %>

---

| Direction    | Date | Link |
| ------------ | ---- | ---- |
| 📅 This Week | <% moment(tp.file.title, "YYYY-MM-DD").format("gggg-[W]ww") %> | [[06-ROUTINES/Weekly/<% moment(tp.file.title, "YYYY-MM-DD").format("gggg-[W]ww") %>]] |
| ◀️ Yesterday | <% moment(tp.file.title, "YYYY-MM-DD").subtract(1, 'days').format("YYYY-MM-DD") %> | [[06-ROUTINES/Daily/<% moment(tp.file.title, "YYYY-MM-DD").subtract(1, 'days').format("YYYY-MM-DD") %>]] |
| ▶️ Tomorrow  | <% moment(tp.file.title, "YYYY-MM-DD").add(1, 'days').format("YYYY-MM-DD") %> | [[06-ROUTINES/Daily/<% moment(tp.file.title, "YYYY-MM-DD").add(1, 'days').format("YYYY-MM-DD") %>]] |

> [!abstract] Building on
> **<% moment(tp.file.title, "YYYY-MM-DD").format("gggg-[W]ww") %>:** `= [[06-ROUTINES/Weekly/<% moment(tp.file.title, "YYYY-MM-DD").format("gggg-[W]ww") %>]].theme` → **<% moment(tp.file.title, "YYYY-MM-DD").format("MMMM") %>:** `= [[06-ROUTINES/Monthly/<% moment(tp.file.title, "YYYY-MM-DD").format("YYYY-MM") %>]].theme`

---
## Notes:
- 

---
## Today:

> [!todo] Todoist — today & overdue
> ```todoist
> name: ""
> filter: "today | overdue"
> groupBy: project
> ```

> [!target]- Goals in play (this week + carried over)
> ```tasks
> preset goal_view
> (path includes 06-ROUTINES/Weekly/<% moment(tp.file.title, 'YYYY-MM-DD').format('gggg-[W]ww') %>.md) OR (path includes 06-ROUTINES/Weekly/<% moment(tp.file.title, 'YYYY-MM-DD').subtract(1, 'week').format('gggg-[W]ww') %>.md) OR ((due after 2026-11-28) AND (due before <% moment(tp.file.title, 'YYYY-MM-DD').add(1, 'day').format('YYYY-MM-DD') %>))
> ```

---
## Affirmations:
> [!tip]- Definite Statement
> *Read aloud with emotion and belief*
> ![[00-DEFINITE STATEMENT#Definite Statement]]

---
## Projects:
> [!abstract]- Recent Project Activity
> ```dataview
> TABLE 
>   choice(file.mtime > date(today) - dur(7 days), "🔥 This Week", 
>     choice(file.mtime > date(today) - dur(30 days), "📅 This Month", "💤 Older")) as "Activity",
>   file.mtime as "Last Updated"
> FROM "01-PROJECTS"
> WHERE !contains(file.folder, "COMPLETED") AND !contains(file.folder, "ARCHIVE")
> WHERE file.name != "00-PROJECTS"
> SORT file.mtime DESC
> LIMIT 10
> ```

---
## End of Day Review:
> [!success]- Completed today (vault)
> ```tasks
> preset done_view
> done on <% moment(tp.file.title, 'YYYY-MM-DD').format('YYYY-MM-DD') %>
> ```
