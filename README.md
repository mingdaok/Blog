# 🌸 My-blog (Mizuki Keystatic CMS 增强版)

基于出色的 [Mizuki](https://github.com/LyraVoid/Mizuki) 静态博客模板深度定制，保留了原版华丽的前端设计与动画，**革命性地引入了 [Keystatic CMS](https://keystatic.com/) 可视化后台管理系统**。从此告别繁琐的命令行和手动修改 Markdown/JSON 的烦恼，享受开箱即用的现代化博客管理体验！

[![Astro](https://img.shields.io/badge/Astro-6.3.8-orange)](https://astro.build/)
[![Keystatic](https://img.shields.io/badge/Keystatic-CMS-blue)](https://keystatic.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9.3-blue)](https://www.typescriptlang.org/)

## 🌟 核心差异与亮点（对比原版 Mizuki）

原版 Mizuki 是一个纯静态的 Astro 模板，需要通过命令行 `pnpm new-post` 创建文章，并通过代码编辑器手动修改 JSON 数据来维护特殊页面（如追番、相册、友链等）。

**本项目（修改版）的核心升级：**

1. **🎨 接入全功能可视化后台 (Keystatic)**
   - 访问 `/keystatic` 即可进入优美的可视化后台。
   - 提供类似 Notion 的富文本/Markdown 编辑体验，完全无需打开代码编辑器即可完成所有内容的创作与管理。
   
2. **📊 全模块数据接管**
   - 不仅仅是文章！后端的 Schema 深度定制，完美接管了 Mizuki 的**所有特殊页面**：
     - 📝 **文章 (Posts)**：支持可视化编辑封面、标签、分类、置顶等所有元数据。
     - 📺 **追番 (Anime)**：直接在后台添加番剧、封面和打分。
     - 📖 **日记 (Diary)**：类似朋友圈的短动态管理。
     - 🖼️ **相册 (Albums)**：直接上传照片库。
     - 💻 **项目 (Projects)** & 🛠️ **技能 (Skills)**：轻松维护个人作品集。
     - ⏳ **履历 (Timeline)**：可视化添加教育与工作经历。
     - 🤝 **友链 (Friends)**：傻瓜式添加朋友的站点信息。

3. **🖼️ 优雅的图片资源管理**
   - 完美修复并打通了本地静态图片与后端编辑器的链路。在后台写文章时，只需**直接点击工具栏上传图片**或粘贴外链，图片会自动保存到 `public/images/` 目录下，部署后绝不报错。

---

## 📸 预览 (Screenshots)

### 前端效果演示 (Frontend)
*(此处展示博客前台首页的优美设计)*
![Frontend Preview](./docs/image/frontend-preview.png)

### Keystatic 可视化后台 (CMS Backend)
*(此处展示丰富的内容管理侧边栏与数据集合)*
![CMS Dashboard](./docs/image/cms-dashboard.png)

### 沉浸式文章编辑 (Editor)
*(此处展示带富文本与元数据填写的编辑界面)*
![Editor Preview](./docs/image/cms-editor.png)

---

## 🚀 快速开始

### 1. 安装与运行

克隆项目并安装依赖：

```bash
git clone https://github.com/YourName/YourRepo.git
cd YourRepo
pnpm install
```

启动本地开发服务器：

```bash
pnpm dev
```

### 2. 进入后台管理

在开发环境启动后，只需在浏览器中访问：
👉 **`http://localhost:4321/keystatic`** 

即可进入本地化运行的 Keystatic 管理面板，开始您的创作！

### 3. 部署到 Vercel

本项目强烈推荐部署到 [Vercel](https://vercel.com/)：
1. 将代码推送到 GitHub。
2. 在 Vercel 中导入该仓库，框架预设选择 `Astro`。
3. 部署完成后，您即可通过 `您的域名/keystatic` 访问线上后台（线上环境会自动连接 GitHub 仓库，您的任何修改都会自动转化为一次 Commit 并触发重新部署）。

### 4. 如何把这个博客搬回自己家（Fork 后必看）

如果您克隆（Fork）了本仓库想要自己使用，**为了让后台正常工作，您必须修改一个配置：**

1. 打开代码中的 `keystatic.config.ts` 文件。
2. 找到第 7 行左右的 `repo` 配置：
   ```typescript
   repo: 'YourName/YourRepo'
   ```
3. 将其修改为您自己的 GitHub 仓库名，例如 `zhangsan/my-blog`。
   
**为什么要这样改？**
因为后台在保存数据时，需要知道要把文章提交到哪个 GitHub 仓库。只有改成您的仓库名，后台才能正确保存到您的账号下。不用担心，在您修改配置前，即便别人克隆了仓库，没有您的 GitHub 账号授权，他们也**绝对无法**修改您的博客内容。

---

## 鸣谢

- 感谢原作者 [LyraVoid](https://github.com/LyraVoid) 提供的极具美感的 [Mizuki](https://github.com/LyraVoid/Mizuki) 博客模板。
- 感谢 [Keystatic](https://keystatic.com/) 提供的优雅的内容管理解决方案。
