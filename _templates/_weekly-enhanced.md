<%*
const W = moment(tp.file.title, 'gggg-[W]ww');
const ws = W.clone().startOf('week'), we = W.clone().endOf('week'), mid = ws.clone().add(3, 'days');
const months = [...new Set([ws.format('YYYY-MM'), we.format('YYYY-MM')])];
const quarters = [...new Set([ws.format('YYYY-[Q]Q'), we.format('YYYY-[Q]Q')])];
const M = mid.format('YYYY-MM'), Q = mid.format('YYYY-[Q]Q'), Y = mid.format('YYYY');
const prevW = ws.clone().subtract(1, 'week').format('gggg-[W]ww');
const nextW = ws.clone().add(1, 'week').format('gggg-[W]ww');
const D = (i) => ws.clone().add(i, 'days');
const R = '06-ROUTINES/';
-%>
---
date: <% ws.format('YYYY-MM-DD') %>
tags:
  - weekly
  - Routine
  - Todo
related:
  - "[[00-Weekly]]"
goal-type: weekly
goal-horizon: 1-week
parent-goals: [<% months.map(m => `"[[${R}Monthly/${m}]]"`).join(', ') %>]
child-goals: [<% [0,1,2,3,4,5,6].map(i => `"[[${R}Daily/${D(i).format('YYYY-MM-DD')}]]"`).join(', ') %>]
completion-status: ""
---
# Week <% W.format('ww, gggg') %> · <% ws.format('MMM D') %> – <% we.format('MMM D') %>

| ⬆️ Month | ◀️ Last week | ▶️ Next week |
| --- | --- | --- |
| [[<% R %>Monthly/<% M %>]] | [[<% R %>Weekly/<% prevW %>]] | [[<% R %>Weekly/<% nextW %>]] |

> [!abstract] Building on
> **<% Y %>:** `= [[<% R %>Yearly/<% Y %>]].theme` → **<% Q %>:** `= [[<% R %>Quarterly/<% Q %>]].theme` → **<% mid.format('MMMM') %>:** `= [[<% R %>Monthly/<% M %>]].theme`

## Theme
theme:: 

## Weekly Goals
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
*Live from other notes: last week's leftovers, then month & quarter goals. Checking one off here checks it off where it was written.*
```tasks
preset goal_view
<% months.map(m => `(path includes ${R}Monthly/${m}.md)`).concat(quarters.map(q => `(path includes ${R}Quarterly/${q}.md)`)).concat([`(path includes ${R}Weekly/${prevW}.md)`, `((due after 2026-11-28) AND (due before ${we.clone().add(1, 'day').format('YYYY-MM-DD')}))`]).join(' OR ') %>
```

> [!success]- ✅ Done this week (everything checked off anywhere)
> ```tasks
> preset done_view
> (done after <% ws.clone().subtract(1, 'day').format('YYYY-MM-DD') %>) AND (done before <% we.clone().add(1, 'day').format('YYYY-MM-DD') %>)
> ```

## Days
| Day | Note |
| :-- | :--- |
<% [0,1,2,3,4,5,6].map(i => `| **${D(i).format('dddd')}** | [[${R}Daily/${D(i).format('YYYY-MM-DD')}]] |`).join('\n') %>

### Last 6 weeks
```dataview
TABLE WITHOUT ID file.link AS "Week", theme AS "Theme",
  length(filter(file.tasks, (t) => t.completed AND t.text != "")) + " / " + length(filter(file.tasks, (t) => t.text != "")) AS "Goals",
  choice(length(filter(file.tasks, (t) => t.text != "")) > 0, round(100 * length(filter(file.tasks, (t) => t.completed AND t.text != "")) / length(filter(file.tasks, (t) => t.text != ""))) + "%", "–") AS "Done"
FROM "06-ROUTINES/Weekly"
WHERE date AND date <= date(<% ws.format('YYYY-MM-DD') %>) AND date > date(<% ws.clone().subtract(6, 'weeks').format('YYYY-MM-DD') %>)
SORT date DESC
```

## Notes
- 

### Captured this week
```dataview
TABLE WITHOUT ID file.link AS "Note", file.folder AS "Where", file.cday AS "Created"
FROM ""
WHERE file.cday >= date(<% ws.format('YYYY-MM-DD') %>) AND file.cday <= date(<% we.format('YYYY-MM-DD') %>)
  AND !startswith(file.path, "06-ROUTINES") AND !startswith(file.path, "97-ARCHIVES") AND !startswith(file.path, "99-META")
  AND !startswith(file.path, "96-CLAUDE") AND !startswith(file.path, "95-GEMINI") AND file.folder != ""
SORT file.ctime ASC
```

## Weekly Review
### Mind Dump
- 

### Review
*Written with Claude on review day (/review-week). Your Mind Dump above stays yours.*
- 
