<%*
const Qm = moment(tp.file.title, 'YYYY-[Q]Q');
const qs = Qm.clone().startOf('quarter'), qe = Qm.clone().endOf('quarter');
const Y = Qm.format('YYYY');
const prevQ = qs.clone().subtract(1, 'quarter').format('YYYY-[Q]Q'), nextQ = qs.clone().add(1, 'quarter').format('YYYY-[Q]Q');
const months = [0, 1, 2].map(i => qs.clone().add(i, 'months').format('YYYY-MM'));
const projects = app.vault.getMarkdownFiles().filter(f => /^01-PROJECTS\/[^/]+\/00-[^/]+\.md$/.test(f.path) && !/^01-PROJECTS\/0\d-/.test(f.path)).map(f => `"[[${f.basename}]]"`);
const fy = Math.floor((Number(Y) - 2025) / 5) * 5 + 2025, FIVE = `${fy}-${fy + 4}`;
const R = '06-ROUTINES/';
-%>
---
date: <% qs.format('YYYY-MM-DD') %>
tags:
  - quarterly
  - Routine
  - Todo
related:
  - "[[00-Quarterly]]"
goal-type: quarterly
goal-horizon: 3-months
parent-goals: ["[[<% R %>Yearly/<% Y %>]]"]
child-goals: [<% months.map(m => `"[[${R}Monthly/${m}]]"`).join(', ') %>]
key-projects: [<% projects.join(', ') %>]
completion-status: ""
---
# <% Qm.format('[Q]Q YYYY') %> · <% qs.format('MMM') %> – <% qe.format('MMM') %>

| ⬆️ Year | ◀️ Last quarter | ▶️ Next quarter |
| --- | --- | --- |
| [[<% R %>Yearly/<% Y %>]] | [[<% R %>Quarterly/<% prevQ %>]] | [[<% R %>Quarterly/<% nextQ %>]] |

> [!abstract] Building on
> **<% FIVE %>:** `= [[<% R %>5-Year/<% FIVE %>]].theme` → **<% Y %>:** `= [[<% R %>Yearly/<% Y %>]].theme`

## Theme
theme:: 

## Quarterly Goals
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
*Live from other notes: last quarter's leftovers, then year goals. Checking one off here checks it off where it was written.*
```tasks
preset goal_view
(path includes <% R %>Yearly/<% Y %>.md) OR (path includes <% R %>Quarterly/<% prevQ %>.md) OR ((due after 2026-11-28) AND (due before <% qe.clone().add(1, 'day').format('YYYY-MM-DD') %>))
```

> [!success]- ✅ Done this quarter (everything checked off anywhere)
> ```tasks
> preset done_view
> done in <% Qm.format('YYYY-[Q]Q') %>
> ```

## Months
```dataview
TABLE WITHOUT ID file.link AS "Month", theme AS "Theme",
  length(filter(file.tasks, (t) => t.completed AND t.text != "")) + " / " + length(filter(file.tasks, (t) => t.text != "")) AS "Goals",
  choice(length(filter(file.tasks, (t) => t.text != "")) > 0, round(100 * length(filter(file.tasks, (t) => t.completed AND t.text != "")) / length(filter(file.tasks, (t) => t.text != ""))) + "%", "–") AS "Done"
FROM "06-ROUTINES/Monthly"
WHERE date AND date >= date(<% qs.format('YYYY-MM-DD') %>) AND date <= date(<% qe.format('YYYY-MM-DD') %>)
SORT date ASC
```

## Notes
- 

### Captured this quarter
```dataview
TABLE WITHOUT ID key AS "Folder", length(rows) AS "New notes"
FROM ""
WHERE file.cday >= date(<% qs.format('YYYY-MM-DD') %>) AND file.cday <= date(<% qe.format('YYYY-MM-DD') %>)
  AND !startswith(file.path, "06-ROUTINES") AND !startswith(file.path, "97-ARCHIVES") AND !startswith(file.path, "99-META")
  AND !startswith(file.path, "96-CLAUDE") AND !startswith(file.path, "95-GEMINI") AND file.folder != ""
GROUP BY split(file.folder, "/")[0]
SORT length(rows) DESC
```

## Quarterly Review
### Mind Dump
- 

### Review
*Written with Claude on review day (/review-quarter). Your Mind Dump above stays yours.*
- 
