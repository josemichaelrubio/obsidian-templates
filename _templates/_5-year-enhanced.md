<%*
const mm = tp.file.title.match(/(\d{4})-(\d{4})/);
const s = mm ? Number(mm[1]) : moment().year(), e = mm ? Number(mm[2]) : s + 4;
const years = []; for (let y = s; y <= e; y++) years.push(y);
const prev5 = `${s - 5}-${s - 1}`, next5 = `${e + 1}-${e + 5}`;
const R = '06-ROUTINES/';
-%>
---
date: <% s %>-01-01
tags:
  - 5-year
  - long-term
  - planning
related:
  - "[[00-5YEAR]]"
goal-type: strategic
goal-horizon: 5-year
parent-goals: ["[[<% R %>Life/00-Life]]"]
child-goals: [<% years.map(y => `"[[${R}Yearly/${y}]]"`).join(', ') %>]
completion-status: ""
---
# <% s %>–<% e %>

| ⬆️ Life | ◀️ Previous 5 years | ▶️ Next 5 years |
| --- | --- | --- |
| [[<% R %>Life/00-Life]] | [[<% R %>5-Year/<% prev5 %>]] | [[<% R %>5-Year/<% next5 %>]] |

> [!quote]- Definite Statement
> ![[00-DEFINITE STATEMENT#Definite Statement]]

> [!abstract]- Life Goals
> ![[00-Life#Goals]]

## Theme
theme:: 

## 5-Year Goals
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
*Live from other notes: life goals and the last 5-year plan's leftovers. Checking one off here checks it off where it was written.*
```tasks
preset goal_view
(path includes <% R %>Life/) OR (path includes <% R %>5-Year/<% prev5 %>.md)
```

> [!success]- ✅ Done in these 5 years (everything checked off anywhere)
> ```tasks
> preset done_view
> (done after <% s - 1 %>-12-31) AND (done before <% e + 1 %>-01-01)
> ```

## Years
```dataview
TABLE WITHOUT ID file.link AS "Year", theme AS "Theme",
  length(filter(file.tasks, (t) => t.completed AND t.text != "")) + " / " + length(filter(file.tasks, (t) => t.text != "")) AS "Goals",
  choice(length(filter(file.tasks, (t) => t.text != "")) > 0, round(100 * length(filter(file.tasks, (t) => t.completed AND t.text != "")) / length(filter(file.tasks, (t) => t.text != ""))) + "%", "–") AS "Done"
FROM "06-ROUTINES/Yearly"
WHERE date AND date >= date(<% s %>-01-01) AND date <= date(<% e %>-12-31)
SORT date ASC
```

## Notes
- 

## 5-Year Review
### Mind Dump
- 

### Highlights
- 

### Challenges Faced
- 

### Lessons Learned
- 

### Review
*Written with Claude at the end of the period (/review-year covers the 5-year check-in).*
- 
