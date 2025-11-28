---
cssclass: dashboard
---

  

# 🏠 Home


## 🔥 Active Project

```dataview
TABLE status, progress, deadline
FROM "1-Projects"
WHERE status = "Active"
SORT deadline ASC
```

  

## 📅 Upcoming Events

```dataview
TABLE date, type
FROM "1-Projects/DS-Formation"
WHERE date >= date(today) AND date <= date(today) + dur(14 days)
SORT date ASC
LIMIT 5
```

  

## 🔗 Quick Access

- [[1-Projects/DS-Formation/_Index|📊 DS Formation]]
- [[2-Areas/Data-Science/_Index|🧠 Data Science Knowledge]]
- [[Daily Notes]]

  

## ✅ Today's Tasks

```tasks
due today
not done
```