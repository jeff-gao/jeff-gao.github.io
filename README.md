# 页面总目录（GitHub Pages）

站点根目录：https://jeff-gao.github.io/

## 目录结构

```
.
├── index.html                    # 页面总目录（门户）
├── sanxia-2026/                  # 中国汽车后市场新能源高压三电维修现状和未来发展趋势
│   ├── index.html
│   └── market_dashboard_slides.pdf
└── tesla-aftermarket-deck/       # 中国特斯拉第三方售后维修经营状况调查
    ├── index.html
    └── market_dashboard_slides.pdf
```

## 如何挂载新页面

1. 新建子目录，把页面放进去：`<project-name>/index.html`（单文件 HTML 最佳）。
2. 编辑根目录 `index.html`，在 `PROJECTS` 数组顶部新增一条：
   ```js
   {
     title: "项目标题",
     desc: "一句话描述",
     date: "2026-12-19",
     path: "./project-name/",
     badge: "8 页 · HTML",
     metrics: "N 条记录 · M 项指标",
     tags: ["主题A", "主题B"],
     accent: "teal" // 或 "amber"
   }
   ```
3. 提交并推送到 `main` 分支，GitHub Pages 会自动发布到 `https://jeff-gao.github.io/<project-name>/`。
