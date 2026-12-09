# 杭州昴星科技有限公司官网

Astro 纯静态站点，使用 Keystatic 在本地编辑内容。整站采用 Tailwind CSS v4、按需 shadcn/ui 和系统明暗主题；首页使用可暂停的 React Bits Particles 品牌首屏，业务 Banner 独立展示在首屏下方。

## 本地运行

工具版本由 [`mise.toml`](mise.toml) 固定。在仓库根目录运行：

```sh
mise install
mise exec -- pnpm install --frozen-lockfile
mise exec -- pnpm dev
```

首页：<http://127.0.0.1:4321/>；本地编辑器：<http://127.0.0.1:4321/keystatic>。Keystatic 在开发环境写入本地文件，保存后刷新页面即可查看内容变化。

## 内容管理

| 编辑器入口 | 内容文件 | 用途 |
| --- | --- | --- |
| 站点设置 | `src/content/site/index.yaml` | 公司名称、描述、Logo、导航、联系方式、注册地址、页脚 |
| 首页 | `src/content/home/index.yaml` | 首页介绍、联系引导、Banner 列表 |
| 业务与服务 | `src/content/services/*.mdoc` | 业务列表和详情 |
| 单页 | `src/content/pages/*.mdoc` | `about` 关于我们、`contact` 联系页面 |
| 文章 | `src/content/posts/*.mdoc` | 文章列表和详情 |

文档正文采用 Markdoc；摘要、日期和图片等由编辑器字段管理。条目的 Slug 对应文件名与详情 URL，修改现有 Slug 会改变 URL。`about`、`contact` 两个固定页面条目和两个单例文件必须保留；缺少时构建会明确报错。

Banner 内容由首页单例管理，按列表顺序展示，可启用/停用，图片可留空。0 项不显示，1 项无切换按钮，多项提供上一项/下一项循环切换，不自动播放。禁用 JavaScript 后，全部启用项仍可阅读。

文章按发布日期降序排列，未填写日期的排在有日期的文章之后，同日或都未填写日期时按 Slug 升序。旧文章无需补日期；页面统一显示 `YYYY-MM-DD`。

上传图片写入 `public/images/site`、`banners`、`services`、`pages`、`posts` 对应目录，内容引用 `/images/...`，生产构建原样发布。图片与内容文件一起纳入版本控制。站点设置中的地址明确表示注册地址；域名和备案号未填写时，页脚分别显示“域名待购买”和“备案尚未办理”，不生成占位外链。

## 品牌资源

共享页头使用 `public/images/site/pleiades-wordmark.svg`，桌面宽 250px、手机宽 240px，保持原始比例；仍可在 Keystatic「站点设置」中更换 Logo，替代文字沿用中文公司名称。

站点图标使用 `public/favicon.svg`、`public/favicon.ico` 和 `public/apple-touch-icon.png`；`public/site.webmanifest` 引用应用图标 `public/icon-192.png`、`public/icon-512.png`、`public/maskable-512.png`。浏览器页面主题色随系统为白色 `#FFFFFF` 或深色 `#07121A`，manifest 安装主题保留深蓝 `#17374E`，没有 PWA 安装脚本。正式 Logo 主稿、导出资源及使用规范位于 `design/brand/`。

## 视觉与交互维护

[`DESIGN.md`](DESIGN.md) 是待评审的设计初稿，记录明暗色板、字号、间距与组件用法。修改初稿后重新校验和导出：

```sh
mise run design:lint
mise run tokens:export
```

导出任务将 Tailwind CSS v4 的 `@theme` 令牌输出到终端。评审确认后，接入时由 `src/styles.css` 将导出值映射到站点的语义颜色变量。

- `src/styles.css` 是现行主题入口：语义颜色、字体、容器、正文和粒子舞台样式集中于此。明暗仅通过 `prefers-color-scheme` 切换，无手动开关或持久化主题状态。Tailwind 显式扫描 `src/`，组件配置及路径别名见 `components.json`、`tsconfig.json`。
- `src/components/ui/` 只引入 Button、Sheet；静态页面复用 `buttonVariants`，不为普通链接水合。`ServiceCard.astro`、`PostCard.astro` 共用于首页和列表页，无封面时不生成空媒体框。
- `HeroParticles.tsx` 管理系统偏好、手机简化、DPR 上限与当前页暂停；原始引擎位于 `src/components/react-bits/Particles.tsx`，文件顶部保留 React Bits 来源。只在首页加载，离屏和后台停止调度；减少动态时显示静态画面，WebGL2 或 JavaScript 不可用时保留可读文字和真实入口。
- 手机导航由 `MobileMenu.tsx` 渐进增强：原生 details 提供无 JS/慢 JS 导航，水合后使用 Radix Sheet，支持 Escape、焦点约束和返回；桌面导航为普通链接。
- 首屏公司名与介绍沿用站点设置及首页 `intro`；不随 Banner 改变。图片继续使用已有编辑器字段，卡片/Banner/详情封面预留 16:10，正文图片保持自身比例。

## 构建与发布

```sh
pnpm build
pnpm preview
```

构建阶段由 Astro Content Collections 读取和渲染文档，由 Keystatic Reader 读取结构化单例；浏览器无需运行 CMS。生产构建输出 `dist/index.html` 和各页面静态文件，不包含 Keystatic 后台或 API，也不需要 Node 部署适配器。

部署平台使用安装命令 `pnpm install`、构建命令 `pnpm run build`、输出目录 `dist`；Node 24 可用。生产构建不要设置 `NODE_ENV=development`。编辑完成后提交内容、图片和代码，再由平台重新构建；线上 `/keystatic` 返回 404 属于预期。

## 版本管理

提交 `pnpm-lock.yaml`、源代码、内容和图片；忽略 `node_modules/`、`dist/`、`.astro/`、真实 `.env` 文件及调试日志。`.env.example` 和 `.env.*.example` 可提交，但不得包含真实密钥。

