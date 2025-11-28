---
tags: [project, data-science, formation]
status: Active
start: 2025-12-01
deadline: 2026-10-27
progress: 30
---


# 🎯 Data Scientist Formation

> [!info] Project Info
> - **Duration**: 280h formation + 120h projet
> - **Validation**: 18/22 certifications + Projet validé
> - **Status**: `=this.status`

---

## 📊 Progress Overview

> [!summary] Current Sprint
> [[Sprints/Sprint 4 - ML 1|Sprint 4 - Machine Learning 1/3]]
  

```dataviewjs
const progress = dv.current().progress;
const filled = Math.round(progress / 5);
const empty = 20 - filled;
dv.paragraph(`\`[${"█".repeat(filled)}${"░".repeat(empty)}] ${progress}%\``);
```


| Phase | Sprints | Status |
|-------|---------|--------|
| 🐍 Fondamentaux | 1-3 | ✅ |
| 🤖 Machine Learning | 4-6 | 🔄 |
| 🧠 Deep Learning | 7-8 | ⬜ |
| 🔧 Engineering | 9-10 | ⬜ |


---

## 📅 Key Milestones


```mermaid
timeline
    title Livrables
    2026-05-10 : 📄 Rendu 1
    2026-08-09 : 📄 Rendu 2
    2026-09-20 : 📄 Rendu Final
    2026-10-12 : 🎤 Soutenance
```


---


## 📚 All Sprints


```dataview
TABLE WITHOUT ID
  link(file.link, sprint) as Sprint,
  dateformat(start, "dd/MM") + " → " + dateformat(end, "dd/MM") as Dates,
  status as Status,
  progress + "%" as Progress
FROM "1-Projects/DS-Formation/Sprints"
SORT start ASC
```

---


## 🎓 Certifications

### Obligatoires (need 18/22)

```dataview
TASK
FROM "1-Projects/DS-Formation/Sprints"
WHERE contains(tags, "certification") AND contains(tags, "obligatoire")
```

---

## 📝 Recent Notes

```dataview
LIST
FROM "1-Projects/DS-Formation"
SORT file.mtime DESC
LIMIT 5
```

---

## 🔗 Navigation

| | |
|---|---|
| [[Sprint Tracker]] | [[Projet/_Index\|Projet Final]] |
| [[Masterclass/_Index\|Masterclass]] | [[../../2-Areas/Data-Science/_Index\|Knowledge Base]] |