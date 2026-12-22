# 小食光菜谱大全

一个纯 HTML + CSS 的菜谱展示站：1 个总首页 + 5 道菜谱详情页。
无后端、无依赖、无构建步骤，直接打开或部署到任意静态托管即可。

## 页面一览

| 页面 | 文件 |
| --- | --- |
| 总首页 | `index.html` |
| 番茄罗勒意面 | `recipes/tomato-basil-pasta.html` |
| 奶油南瓜浓汤 | `recipes/pumpkin-soup.html` |
| 柠檬香草烤鸡 | `recipes/lemon-herb-chicken.html` |
| 鲜虾牛油果沙拉 | `recipes/shrimp-avocado-salad.html` |
| 抹茶巴斯克芝士蛋糕 | `recipes/matcha-basque-cheesecake.html` |

每道菜谱均包含：菜品图片、菜名、简介、用时/难度/份量、食材清单（可勾选）、制作步骤与小贴士。

## 目录结构

```
recipe-site/
├── index.html                      # 总首页：菜谱卡片入口
├── styles.css                      # 全站共享样式
├── recipes/                        # 五个菜谱详情页
│   ├── tomato-basil-pasta.html
│   ├── pumpkin-soup.html
│   ├── lemon-herb-chicken.html
│   ├── shrimp-avocado-salad.html
│   └── matcha-basque-cheesecake.html
├── images/                         # 菜品图片（均可替换）
│   ├── tomato-basil-pasta.jpg
│   ├── pumpkin-soup.jpg
│   ├── lemon-herb-chicken.jpg
│   ├── shrimp-avocado-salad.jpg
│   └── matcha-basque-cheesecake.jpg
├── README.md
└── .gitignore
```

## 本地预览

直接双击根目录的 `index.html` 即可浏览首页，再点击卡片进入各菜谱。

也可以启动任意静态服务器：

```bash
# 在项目根目录执行
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 如何修改

- 换菜品图片：把新图片放进 `images/`，修改对应菜谱页的 `<img src>` 与 `alt` 文本。
- 改菜名 / 文案：直接编辑对应菜谱页中的中文内容（区块有注释标出）。
- 调配色：修改 `styles.css` 顶部 `:root` 中的颜色变量即可全站换色。
- 新增菜谱：复制任一 `recipes/` 下的页面并改名，替换图片与内容；再在 `index.html` 的 `.recipe-grid` 中复制一张卡片，更新链接与文案。

## 用 Git 管理

```bash
cd recipe-site
git init
git add .
git commit -m "feat: 小食光菜谱大全（首页 + 5 道菜谱）"
# 关联远程仓库后推送
git remote add origin <你的仓库地址>
git push -u origin main
```

## 说明

- 全站仅使用 HTML + CSS；食材勾选为纯 CSS 交互，不需要 JavaScript。
- 菜品示例图片为 AI 生成，正式使用时请替换为实拍图。
本项目采用 MIT 开源许可证发布
