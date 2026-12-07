# epigraph05.github.io

一个纯静态的资料站：**Diary**（日记）和 **Lecture Notes**（讲义与课堂笔记）两个栏目。
没有 npm、没有框架、没有构建步骤，推上 GitHub 就能访问。

```
epigraph05.github.io/
├── index.html          首页（简介 + 两个栏目入口）
├── notes.html          Lecture Notes：Lectured / Lecturing 两块
├── diary.html          Diary：日记列表
├── files/              放 PDF 等资料
│   ├── lectured/       已讲完的课
│   ├── lecturing/      正在讲的课
│   └── diary/          日记用的附件（图片、截图）
├── assets/
│   ├── style.css       全站样式（颜色都在最上面的 :root 里）
│   ├── main.js         菜单、滚动动画（几十行，无依赖）
│   └── favicon.svg     标签页图标
├── .nojekyll           让 GitHub Pages 跳过 Jekyll 处理
└── README.md           就是本文件
```

---

# 一、上线（约 10 分钟）

你现在还没有 GitHub 账号，所以从注册开始。

## 第 1 步：注册 GitHub

已完成。账号用户名：**epigraph05**（不是这个就说明改名没保存成功，回 Settings → Account 看一眼）。

## 第 2 步：建仓库

1. 打开 <https://github.com/new>。
2. **Repository name 必须填** `epigraph05.github.io`，一个字符都不能差（全小写、中间是点）。
   - 名字对了，网址才是干净的 `https://epigraph05.github.io`。
   - 名字填别的也能用，只是网址会变成 `https://epigraph05.github.io/仓库名/`，本站的相对链接同样正常工作。
3. 可见性选 **Public**（免费版只有公开仓库能开 Pages）。
4. 不要勾选 README、.gitignore、license，保持空仓库。
5. 点 **Create repository**。

## 第 3 步：把文件传上去

**方式 A：网页拖拽（不用装任何软件）**

1. 在仓库页点 **uploading an existing file**。
2. 打开本文件夹，**全选里面的所有文件和文件夹**（`assets`、`files`、三个 `.html`、`README.md`、`.nojekyll`），拖到浏览器窗口里。
   - 必须拖**文件夹本身**，不能只拖里面的文件，否则目录结构会丢。
   - `.nojekyll` 是个以点开头的空文件，别漏掉；资源管理器里看不到就在「查看」中勾选「显示隐藏的项目」。
3. 等上传完，底部点 **Commit changes**。

**方式 B：命令行（推荐，以后更新只推一次）**

在本文件夹里执行：

```bash
git init
git add .
git commit -m "初始化站点"
git branch -M main
git remote add origin https://github.com/epigraph05/epigraph05.github.io.git
git push -u origin main
```

## 第 4 步：开启 Pages

1. 仓库 → **Settings** → 左侧 **Pages**。
2. **Source** 选 `Deploy from a branch`。
3. **Branch** 选 `main`，目录选 `/ (root)`，点 **Save**。
4. 等 1–2 分钟刷新，页面顶部出现 `Your site is live at https://...`。
5. 打开网址，应该能看到首页。

> 第一次打开遇到 404 很正常，先等三分钟再刷新。仍然 404 见文末「常见问题」。

---

# 二、往后怎么更新

改完文件后上传即可，GitHub 会自动重新部署（约 1 分钟）。

- 网页方式：进仓库 → 点开要改的文件 → 右上角铅笔图标 → 改完 Commit。
- 命令行方式：

```bash
git add .
git commit -m "更新笔记"
git push
```

浏览器里按 `Ctrl + F5` 强制刷新才能看到新内容（缓存）。

---

# 三、上传一份讲义 PDF

假设你整理好了《数学分析（II）》第 3 讲的 PDF：

1. 把文件放进 `files/lecturing/`，命名成 `ma2-03.pdf`。
   **文件名只用小写英文、数字、连字符**，不要用中文和空格——网址里会变成 `%E6%95%B0...` 这种乱码，还会出错。
2. 打开 `notes.html`，找到「数学分析（II）」那张卡片，把这一行删掉：

```html
<li><span class="file file--pending">讲义整理中<span class="file-tag">待上传</span></span></li>
```

3. 换成：

```html
<li><a class="file" href="files/lecturing/ma2-03.pdf" target="_blank" rel="noopener">
  第 3 讲 · 重积分的换元
  <span class="file-tag">PDF</span>
</a></li>
```

4. 后面的讲义照抄这一段，改讲次和文件名即可。

> 点击链接会在浏览器里直接打开 PDF（Chrome / Edge 自带阅读器），不会跳出网站。
> 想强制下载而不是预览，就在 `<a>` 里加 `download`。

---

# 四、新增一门课

在 `notes.html` 里找到 `<div class="course-grid">`，复制一整块 `<article class="course">…</article>`，改这几处：

- `course-top` 里的学期，比如 `2026 秋`
- `course-status`：已讲完写 `已讲完`；正在上写 `<span class="course-status is-live">连载中</span>`
- `course-name`：课程名
- `course-desc`：一句话说明讲什么

新增的课属于哪一部分，就放进哪个 `course-grid`：`Lectured` 区块（已讲完）或 `Lecturing` 区块（正在讲）。

---

# 五、写一条日记

打开 `diary.html`，把 HTML 注释里那段 `<details class="diary-item">…</details>` 复制出来，粘到 `空状态` 那个 `<section class="empty-state">` 的位置（第一次写的时候，把那整个 section 删掉）。

改三处：日期、标题、正文。

```html
<details class="diary-item">
  <summary>
    <time class="diary-date" datetime="2026-12-05">2026 · 12 · 05</time>
    <span class="diary-title">标题</span>
    <svg class="diary-caret" ...></svg>
  </summary>
  <div class="diary-body">
    <p>正文第一段。</p>
    <p>正文第二段。</p>
  </div>
</details>
```

多条日记就叠多个 `<details>`，外面用一层 `<div class="diary-list">` 包起来，最新的放最上面。
点标题会展开／收起，不需要 JavaScript。

---

# 六、改成你自己的信息

上线前把占位内容换掉（在编辑器里全局搜索即可）：

| 搜什么 | 改成 |
| --- | --- |
| `epigraph@stu.pku.edu.cn` | 你的邮箱（`index.html` 里有两处） |
| `epigraph` | 你的名字或昵称（每个页面的顶栏、页脚、`<title>`） |
| `2026.12`（首页 Now 卡片） | 最近的月份 |
| 「数学分析（II）」「高等代数」等课程名 | 你实际在上的课 |

`index.html` 里还留了一段被注掉的 GitHub 按钮，注册完账号后把注释去掉、填上你的主页地址就多一个联系方式。

---

# 七、常见问题

**打开是 404**
- 仓库名是否严格等于 `epigraph05.github.io`？
- `index.html` 是否在仓库**根目录**（不是某个子文件夹里）？
- Settings → Pages 里是否显示 `Your site is live at ...`？
- 刚提交的话等 2–3 分钟。

**上传了但网页没变**
等一分钟让 GitHub 重新构建；然后 `Ctrl + F5` 强制刷新，或开无痕窗口。

**PDF 链接 404**
- 检查 `href` 里的路径和实际文件夹是否完全一致（区分大小写）。
- 检查文件名有没有中文或空格。
- 网页上传时如果只拖了文件没拖文件夹，`files/` 这个层级会丢失。

**能不能传大文件？**
单个文件 GitHub 上限 100 MB，整个仓库建议控制在 1 GB 以内。扫描版讲义建议压缩一下。

**想改用别的颜色**
`assets/style.css` 最上面的 `:root` 里改 `--accent` 一处，全站跟着变。

**手机上看**
本站是响应式的：缩到 760px 以下顶栏变成汉堡菜单，课程卡片和日记自动改成单列。
