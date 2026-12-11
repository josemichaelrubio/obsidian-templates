<%*
const Ym = moment(tp.file.title, 'YYYY');
const ys = Ym.clone().startOf('year'), ye = Ym.clone().endOf('year'), Y = Ym.format('YYYY');
const prevY = ys.clone().subtract(1, 'year').format('YYYY'), nextY = ys.clone().add(1, 'year').format('YYYY');
const fy = Math.floor((Number(Y) - 2025) / 5) * 5 + 2025, FIVE = `${fy}-${fy + 4}`;
const projects = app.vault.getMarkdownFiles().filter(f => /^01-PROJECTS\/[^/]+\/00-[^/]+\.md$/.test(f.path) && !/^01-PROJECTS\/0\d-/.test(f.path)).map(f => `"[[${f.basename}]]"`);
const R = '06-ROUTINES/';
-%>
---
date: <% ys.format('YYYY-MM-DD') %>
tags:
  - yearly
  - Routine
  - Todo
related:
  - "[[00-Yearly]]"
goal-type: annual
goal-horizon: 1-year
parent-goals: ["[[<% R %>5-Year/<% FIVE %>]]"]
child-goals: [<% [1, 2, 3, 4].map(q => `"[[${R}Quarterly/${Y}-Q${q}]]"`).join(', ') %>]
key-projects: [<% projects.join(', ') %>]
completion-status: ""
---
# <% Y %>

| ⬆️ 5-Year | ◀️ Last year | ▶️ Next year |
| --- | --- | --- |
| [[<% R %>5-Year/<% FIVE %>]] | [[<% R %>Yearly/<% prevY %>]] | [[<% R %>Yearly/<% nextY %>]] |

> [!abstract] Building on
> **<% FIVE %>:** `= [[<% R %>5-Year/<% FIVE %>]].theme`

> [!quote]- Definite Statement
> ![[00-DEFINITE STATEMENT#Definite Statement]]

## Theme
theme:: 

## Yearly Goals
#### 🕴️ [[00-FirstHarbor]]
- [ ] 
- Development:
	- [ ] 
- Funding:
	- [ ] 
#### 🎯 Career & Professional
- [ ] 
- [[00-MCCS]]:
	- [ ] 
#### 💪 [[00-MEDICAL]] & [[00-FITNESS]]
- [ ] 
- [[04-Current Training Program]] / [[02-USAPL NATIONALS]]:
	- [ ] 
#### 💍 Relationships & Personal: [[00-Social]]
- [ ] 
- [[Victoria Owens Rubio]]:
	- [ ] 
- Family:
	- [ ] 
- Friends:
	- [ ] 
#### 🧠 Learning & Growth
- [ ] 
- [[00-MSAI]]:
	- [ ] 
#### 💰 Financial & Security
- [ ] 
#### 🎨 Creative & Passion Projects
- [ ] 
- [[00-UBUNTU]]:
	- [ ] 
#### Other
- [ ] 

## Goals in Play
*Live from other notes: last year's leftovers, then 5-year goals. Checking one off here checks it off where it was written.*
```tasks
preset goal_view
(path includes <% R %>5-Year/<% FIVE %>.md) OR (path includes <% R %>Yearly/<% prevY %>.md) OR ((due after 2026-11-28) AND (due before <% ye.clone().add(1, 'day').format('YYYY-MM-DD') %>))
```

> [!success]- ✅ Done this year (everything checked off anywhere)
> ```tasks
> preset done_view
> done in <% Y %>
> ```

## Quarters
```dataview
TABLE WITHOUT ID file.link AS "Quarter", theme AS "Theme",
  length(filter(file.tasks, (t) => t.completed AND t.text != "")) + " / " + length(filter(file.tasks, (t) => t.text != "")) AS "Goals",
  choice(length(filter(file.tasks, (t) => t.text != "")) > 0, round(100 * length(filter(file.tasks, (t) => t.completed AND t.text != "")) / length(filter(file.tasks, (t) => t.text != ""))) + "%", "–") AS "Done"
FROM "06-ROUTINES/Quarterly"
WHERE date AND date >= date(<% ys.format('YYYY-MM-DD') %>) AND date <= date(<% ye.format('YYYY-MM-DD') %>)
SORT date ASC
```

## Notes
- 

### Captured this year
```dataview
TABLE WITHOUT ID key AS "Folder", length(rows) AS "New notes"
FROM ""
WHERE file.cday >= date(<% ys.format('YYYY-MM-DD') %>) AND file.cday <= date(<% ye.format('YYYY-MM-DD') %>)
  AND !startswith(file.path, "06-ROUTINES") AND !startswith(file.path, "97-ARCHIVES") AND !startswith(file.path, "99-META")
  AND !startswith(file.path, "96-CLAUDE") AND !startswith(file.path, "95-GEMINI") AND file.folder != ""
GROUP BY split(file.folder, "/")[0]
SORT length(rows) DESC
```

## Yearly Review
### Mind Dump
- 

### Highlights
- 

### Challenges Faced
- 

### Lessons Learned
- 

### Review
*Written with Claude on review day (/review-year). Your Mind Dump above stays yours.*
- 
