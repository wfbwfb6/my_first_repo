# 小食光 · 菜谱展示页

一个纯 HTML + CSS 的菜谱展示网页，无后端、无依赖，双击即可在浏览器中打开。
配色柔和清爽（奶油底色 + 鼠尾草绿），包含菜品图片、菜名、食材清单与制作步骤。

## 目录结构

```
recipe-site/
├── index.html          # 页面结构（菜名、食材、步骤）
├── styles.css          # 全部样式
├── images/
│   └── tomato-basil-pasta.jpg   # 菜品图片（可替换）
└── README.md
```

## 本地预览

直接双击 `index.html`，或用任意静态服务器：

```bash
# Python 3
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 如何修改

- 换菜品图片：把新图片放进 `images/`，修改 `index.html` 中的 `<img src="...">` 与 `alt` 文本。
- 改菜名/文案：编辑 `index.html` 中对应区块（有中文注释标出）。
- 调配色：修改 `styles.css` 顶部 `:root` 中的颜色变量即可整体换色。
- 加更多菜谱：复制 `index.html` 为 `recipe-2.html` 等，或把 `<main>` 内容重复使用。

## 用 Git 管理

```bash
cd recipe-site
git init
git add .
git commit -m "feat: 初始化菜谱展示页"
# 关联远程仓库后推送
git remote add origin <你的仓库地址>
git push -u origin main
```

## 说明

- 页面仅使用 HTML + CSS，食材前的勾选为纯 CSS 交互，不需要 JavaScript。
- 示例菜品图片为 AI 生成，使用时请替换为实拍图。
