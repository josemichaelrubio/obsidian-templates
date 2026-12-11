<%*
const Mo = moment(tp.file.title, 'YYYY-MM');
const ms = Mo.clone().startOf('month'), me = Mo.clone().endOf('month');
const Q = Mo.format('YYYY-[Q]Q'), Y = Mo.format('YYYY');
const prevM = Mo.clone().subtract(1, 'month').format('YYYY-MM'), nextM = Mo.clone().add(1, 'month').format('YYYY-MM');
const weeks = []; for (let w = ms.clone().startOf('week'); w.isSameOrBefore(me); w.add(1, 'week')) weeks.push(w.format('gggg-[W]ww'));
const projects = app.vault.getMarkdownFiles().filter(f => /^01-PROJECTS\/[^/]+\/00-[^/]+\.md$/.test(f.path) && !/^01-PROJECTS\/0\d-/.test(f.path)).map(f => `"[[${f.basename}]]"`);
const R = '06-ROUTINES/';
-%>
---
date: <% ms.format('YYYY-MM-DD') %>
tags:
  - monthly
  - Routine
  - Todo
related:
  - "[[00-Monthly]]"
goal-type: monthly
goal-horizon: 1-month
parent-goals: ["[[<% R %>Quarterly/<% Q %>]]"]
child-goals: [<% weeks.map(w => `"[[${R}Weekly/${w}]]"`).join(', ') %>]
key-projects: [<% projects.join(', ') %>]
completion-status: ""
---
# <% Mo.format('MMMM YYYY') %>

| ⬆️ Quarter | ◀️ Last month | ▶️ Next month |
| --- | --- | --- |
| [[<% R %>Quarterly/<% Q %>]] | [[<% R %>Monthly/<% prevM %>]] | [[<% R %>Monthly/<% nextM %>]] |

> [!abstract] Building on
> **<% Y %>:** `= [[<% R %>Yearly/<% Y %>]].theme` → **<% Q %>:** `= [[<% R %>Quarterly/<% Q %>]].theme`

## Theme
theme:: 

## Monthly Goals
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
*Live from other notes: last month's leftovers, then quarter & year goals. Checking one off here checks it off where it was written.*
```tasks
preset goal_view
(path includes <% R %>Quarterly/<% Q %>.md) OR (path includes <% R %>Yearly/<% Y %>.md) OR (path includes <% R %>Monthly/<% prevM %>.md) OR ((due after 2026-11-28) AND (due before <% me.clone().add(1, 'day').format('YYYY-MM-DD') %>))
```

> [!success]- ✅ Done this month (everything checked off anywhere)
> ```tasks
> preset done_view
> done in <% Mo.format('YYYY-MM') %>
> ```

## Weeks
```dataview
TABLE WITHOUT ID file.link AS "Week", theme AS "Theme",
  length(filter(file.tasks, (t) => t.completed AND t.text != "")) + " / " + length(filter(file.tasks, (t) => t.text != "")) AS "Goals",
  choice(length(filter(file.tasks, (t) => t.text != "")) > 0, round(100 * length(filter(file.tasks, (t) => t.completed AND t.text != "")) / length(filter(file.tasks, (t) => t.text != ""))) + "%", "–") AS "Done"
FROM "06-ROUTINES/Weekly"
WHERE date AND date >= date(<% ms.clone().startOf('week').format('YYYY-MM-DD') %>) AND date <= date(<% me.format('YYYY-MM-DD') %>)
SORT date ASC
```

## Notes
- 

### Captured this month
```dataview
TABLE WITHOUT ID file.link AS "Note", file.folder AS "Where", file.cday AS "Created"
FROM ""
WHERE file.cday >= date(<% ms.format('YYYY-MM-DD') %>) AND file.cday <= date(<% me.format('YYYY-MM-DD') %>)
  AND !startswith(file.path, "06-ROUTINES") AND !startswith(file.path, "97-ARCHIVES") AND !startswith(file.path, "99-META")
  AND !startswith(file.path, "96-CLAUDE") AND !startswith(file.path, "95-GEMINI") AND file.folder != ""
SORT file.ctime ASC
```

## Monthly Review
### Mind Dump
- 

### Review
*Written with Claude on review day (/review-month). Your Mind Dump above stays yours.*
- 
