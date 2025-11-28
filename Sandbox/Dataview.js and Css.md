---
progress: 65
---

```dataviewjs
dv.header(3, "PARA Classification");
dv.list([
  "📂 **Resources** > Energy > Nuclear > SMR ✅",
  "⚡ **Projects**: ☐ [specific project if applicable]",
  "🔄 **Areas**: ☐ [ongoing responsibility]",
  "📦 **Archives**: ☐ [when outdated]"
]);
```

```dataviewjs
dv.header(3, "Related SMR Notes");
dv.list(
  dv.pages('#SMR')
    .sort(p => p.file.ctime, 'desc')
    .limit(5)
    .map(p => p.file.link)
);
```

```dataviewjs
dv.header(3, "Note Info");
dv.list([
  `📅 Created: ${dv.current().file.ctime.toFormat("yyyy-MM-dd")}`,
  `📁 Folder: ${dv.current().file.folder}`,
  `🏷️ Tags: ${dv.current().tags?.join(", ") || "none"}`
]);
```

```dataviewjs
// Get PARA class from YAML frontmatter
const paraClass = dv.current().paraclass || "Unknown";

// Define PARA status (customize these paths)
const paraStatus = {
  "Resources/Energy/Nuclear/SMR": "✅ Active",
  "Projects/SMR-Investment": "⚡ In Progress", 
  "Areas/Investment-Research": "🔄 Monitoring",
  "Archives": "📦 Archived"
};

// Create dynamic list
dv.header(3, "🎪 PARA Status");
const items = [
  `📂 **Resources** > ${paraClass.split("/").slice(-2).join(" > ")} ${paraStatus[paraClass] || "⚪"}`,
  `⚡ **Projects**: ☐`,
  `🔄 **Areas**: ☐`, 
  `📦 **Archives**: ☐`
];

dv.list(items);
```


<span style="color: red; font-weight: bold;">红色加粗文字</span>

<div style="background-color: #f0f0f0; padding: 10px; border-radius: 5px;">
这是一个灰色背景的盒子
</div>

<p style="font-size: 20px; text-align: center;">居中的大文字</p>


<div style="background-color: #e0e0e0; border-radius: 10px; height: 20px;">
  <div style="background-color: #4caf50; width: 50%; height: 100%; border-radius: 10px;"></div>
</div>


## 实用示例

### 1. 彩色标签

<span style="background-color: #ff6b6b; color: white; padding: 2px 8px; border-radius: 4px; font-size: 12px;">🔴 Urgent</span>

<span style="background-color: #4ecdc4; color: white; padding: 2px 8px; border-radius: 4px; font-size: 12px;">🟢 Done</span>

<span style="background-color: #ffe66d; color: black; padding: 2px 8px; border-radius: 4px; font-size: 12px;">🟡 In Progress</span>

  

### 2. 信息卡片

<div style="border: 2px solid #3498db; border-radius: 10px; padding: 15px; margin: 10px 0; background-color: #ecf6fd;">
  <h3 style="margin: 0 0 10px 0; color: #3498db;">📌 Sprint 4 Info</h3>
  <p style="margin: 0;"><strong>Status:</strong> Active</p>
  <p style="margin: 0;"><strong>Progress:</strong> 50%</p>
  <p style="margin: 0;"><strong>Deadline:</strong> 2026-04-12</p>
</div>



### 3. 进度条（带百分比）

<progress value="65" max="100" style="width: 100%; height: 20px;"></progress>

<div style="background-color:#e0e0e0; border-radius:10px; height:24px; position:relative;">
<div style="background-color:#4caf50; width:65%; height:100%; border-radius:10px;"></div>
<span style="position:absolute; top:50%; left:50%; transform:translate(-50%,-50%); font-weight:bold; font-size:12px;">65%</span>
</div>

<div style="display:flex; align-items:center; gap:10px;"> <div style="flex:1; background-color:#e0e0e0; border-radius:10px; height:20px;"> <div style="background-color:#4caf50; width:65%; height:100%; border-radius:10px;"></div> </div> <strong>65%</strong> </div>

`[██████████████░░░░░░] 65%`


```dataviewjs
const p = dv.current().progress;
const filled = Math.round(p / 5);
const empty = 20 - filled;
dv.paragraph(`\`[${"█".repeat(filled)}${"░".repeat(empty)}] ${p}%\``);
```

  
### 4. 两列布局

<div style="display: flex; gap: 20px;">
  <div style="flex: 1; background: #f5f5f5; padding: 15px; border-radius: 8px;">
    <h4>📚 To Learn</h4>
    <ul>
      <li>Classification</li>
      <li>Régression</li>
    </ul>
  </div>
  <div style="flex: 1; background: #e8f5e9; padding: 15px; border-radius: 8px;">
    <h4>✅ Completed</h4>
    <ul>
      <li>Python basics</li>
      <li>DataViz</li>
    </ul>
  </div>
</div>
  

### 5. 警告/提示框
  
<div style="border-left: 4px solid #ff9800; background-color: #fff3e0; padding: 10px 15px; margin: 10px 0;">
  ⚠️ <strong>Warning:</strong> Rendu 1 deadline is approaching!
</div>

<div style="border-left: 4px solid #4caf50; background-color: #e8f5e9; padding: 10px 15px; margin: 10px 0;">
  ✅ <strong>Success:</strong> Sprint 3 completed!
</div>
 

---

  

## 完整 Dashboard 示例

  
# 🏠 Home Dashboard

<div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px; margin: 20px 0;">

  <div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; padding: 20px; border-radius: 12px; text-align: center;">
    <div style="font-size: 32px;">📊</div>
    <div style="font-size: 24px; font-weight: bold;">Sprint 4</div>
    <div>Machine Learning</div>
  </div>

  <div style="background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%); color: white; padding: 20px; border-radius: 12px; text-align: center;">
    <div style="font-size: 32px;">📈</div>
    <div style="font-size: 24px; font-weight: bold;">50%</div>
    <div>Progress</div>
  </div>

  <div style="background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%); color: white; padding: 20px; border-radius: 12px; text-align: center;">
    <div style="font-size: 32px;">📅</div>
    <div style="font-size: 24px; font-weight: bold;">42</div>
    <div>Days Left</div>
  </div>

</div>

## 📈 Overall Progress

<div style="background-color: #e0e0e0; border-radius: 10px; height: 30px; margin: 10px 0; overflow: hidden;">
  <div style="background: linear-gradient(90deg, #4caf50, #8bc34a); width: 30%; height: 100%; display: flex; align-items: center; justify-content: center; color: white; font-weight: bold;">
    30%
  </div>
</div>

## 🔗 Quick Links

<div style="display: flex; gap: 10px; flex-wrap: wrap;">
  <a href="[[Sprint 4]]" style="background: #3498db; color: white; padding: 8px 16px; border-radius: 20px; text-decoration: none;">📚 Current Sprint</a>
  <a href="[[Projet]]" style="background: #e74c3c; color: white; padding: 8px 16px; border-radius: 20px; text-decoration: none;">🎯 Projet</a>
  <a href="[[Certifications]]" style="background: #2ecc71; color: white; padding: 8px 16px; border-radius: 20px; text-decoration: none;">🎓 Certifications</a>
</div>