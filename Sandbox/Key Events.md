---
deadline: 2026-04-12

event_name: Sprint 4 截止
---

## 方案一：Dataview（推荐）

### 简单倒计时

```dataviewjs
const target = dv.date("2026-04-12");
const today = dv.date("today");
const days = Math.ceil((target - today) / (1000 * 60 * 60 * 24));
dv.paragraph(`📅 距离 **Sprint 4 截止** 还有 **${days}** 天`);
```

### 多个倒计时列表


```dataviewjs

const events = [

  {name: "🎯 Sprint 4 截止", date: "2026-04-12"},

  {name: "📝 Rendu 1", date: "2026-01-15"},

  {name: "🎄 圣诞节", date: "2025-12-25"},

  {name: "🎆 新年", date: "2026-01-01"}

];

  

const today = new Date();

today.setHours(0,0,0,0);

  

for (let e of events) {

  const target = new Date(e.date);

  const days = Math.ceil((target - today) / (1000 * 60 * 60 * 24));

  if (days > 0) {

    dv.paragraph(`${e.name}：**${days}** 天`);

  } else if (days === 0) {

    dv.paragraph(`${e.name}：🎉 **今天！**`);

  } else {

    dv.paragraph(`${e.name}：已过 ${Math.abs(days)} 天`);

  }

}

```

  

### 带进度条的倒计时


```dataviewjs

const start = new Date("2025-11-01");

const end = new Date("2026-04-12");

const today = new Date();

  

const total = Math.ceil((end - start) / (1000 * 60 * 60 * 24));

const passed = Math.ceil((today - start) / (1000 * 60 * 60 * 24));

const remaining = total - passed;

const percent = Math.round((passed / total) * 100);

  

dv.paragraph(`## 🎯 Sprint 4 进度`);

dv.paragraph(`剩余 **${remaining}** 天 / 共 ${total} 天`);

dv.paragraph(`<div style="background:#e0e0e0; border-radius:10px; height:24px; overflow:hidden;"><div style="background:linear-gradient(90deg, #4caf50, #8bc34a); width:${percent}%; height:100%; display:flex; align-items:center; justify-content:flex-end; padding-right:10px; color:white; font-weight:bold;">${percent}%</div></div>`);

```

----

## 方案二：从 Frontmatter 读取日期

### 笔记中设置

```markdown
---
deadline: 2026-04-12
event_name: Sprint 4 截止
---
````

### Dataview 读取


```dataviewjs

const page = dv.current();

const target = new Date(page.deadline);

const today = new Date();

today.setHours(0,0,0,0);

const days = Math.ceil((target - today) / (1000 * 60 * 60 * 24));

  

dv.paragraph(`📅 距离 **${page.event_name}** 还有 **${days}** 天`);

```


  
---

## 方案三：汇总所有带 deadline 的笔记


```dataviewjs

const pages = dv.pages().where(p => p.deadline);
const today = new Date();
today.setHours(0,0,0,0);

let events = pages.map(p => {
  const target = new Date(p.deadline);
  const days = Math.ceil((target - today) / (1000 * 60 * 60 * 24));
  return {
    name: p.file.name,
    link: p.file.link,
    days: days,
    date: p.deadline
  };
}).sort(e => e.days);

dv.table(
  ["事件", "日期", "倒计时"],
  events.map(e => [
    e.link,
    e.date,
    e.days > 0 ? `${e.days} 天` : (e.days === 0 ? "🎉 今天" : `已过 ${Math.abs(e.days)} 天`)
  ])
);

```


---

## 方案四：卡片式倒计时 Dashboard


```dataviewjs

const events = [
  {name: "Sprint 4", date: "2026-04-12", icon: "🎯", color: "#4caf50"},
  {name: "Rendu 1", date: "2026-01-15", icon: "📝", color: "#2196f3"},
  {name: "圣诞节", date: "2025-12-25", icon: "🎄", color: "#f44336"},
];

const today = new Date();
today.setHours(0,0,0,0);

let html = `<div style="display:grid; grid-template-columns:repeat(3, 1fr); gap:0px;">`;

for (let e of events) {
  const target = new Date(e.date);
  const days = Math.ceil((target - today) / (1000 * 60 * 60 * 24));
  html += `
    <div style="background:linear-gradient(135deg, ${e.color}, ${e.color}aa); color:white; padding:10px; border-radius:12px; text-align:center;">
      <div style="font-size:32px;">${e.icon}</div>
      <div style="font-size:14px; opacity:0.9;">${e.name}</div>
      <div style="font-size:36px; font-weight:bold;">${days}</div>
      <div style="font-size:12px; opacity:0.8;">天</div>
    </div>
  `;
}

html += `</div>`;
dv.el("div", html);

```


---

## 方案五：使用插件

### Countdown 插件
  

1. 安装：`Settings → Community Plugins → 搜索 "Countdown"`
2. 使用语法：

````markdown

```countdown

name: Sprint 4 截止

date: 2026-04-12

```

````
  

### Tasks 插件 + Due Date
  

```markdown

- [ ] 完成 Sprint 4 📅 2026-04-12

```


---

  

## 完整 Dashboard 示例


````markdown
---
cssclass: dashboard
---
````
  

# 🏠 Dashboard

  

## ⏰ 重要倒计时

  

```dataviewjs

const events = [

  {name: "🎯 Sprint 4", date: "2026-04-12", bg: "#e8f5e9", border: "#4caf50"},

  {name: "📝 Rendu 1", date: "2026-01-15", bg: "#e3f2fd", border: "#2196f3"},

  {name: "🎄 圣诞节", date: "2025-12-25", bg: "#ffebee", border: "#f44336"},

];

  

const today = new Date();

today.setHours(0,0,0,0);

  

let html = `<div style="display:grid; grid-template-columns:repeat(auto-fit, minmax(150px, 1fr)); gap:10px;">`;


for (let e of events) {
  const target = new Date(e.date);
  const days = Math.ceil((target - today) / (1000 * 60 * 60 * 24));
  html += `
    <div style="background:${e.bg}; border-left:4px solid ${e.border}; padding:15px; border-radius:8px; text-align:center;">
      <div style="font-size:14px;">${e.name}</div>
      <div style="font-size:32px; font-weight:bold; color:${e.border};">${days}</div>
      <div style="font-size:12px; color:#666;">天</div>
    </div>
  `;
}

html += `</div>`;
dv.el("div", html);

```


---

## 推荐方案
  
| 需求 | 推荐方案 |
|------|----------|
| 最简单 | Countdown 插件 |
| 最灵活 | Dataviewjs |
| 自动汇总 | Frontmatter + Dataview |
| Dashboard | 卡片式方案四 |