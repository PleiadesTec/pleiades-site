---
version: alpha
name: Pleiades 官网
description: 杭州昴星科技有限公司官网设计初稿。以深蓝与淡蓝呈现品牌，让访客从首页直接找到业务和联系方式。
colors:
  brand-ink: '#17374E'
  brand-sky: '#86C6EF'
  canvas: '#F6FAFD'
  surface: '#FFFFFF'
  text-muted: '#4E6575'
  action-ink: '#185477'
  primary: '{colors.action-ink}'
  hairline: '#CDDBE5'
  dark-canvas: '#101E2A'
  dark-surface: '#162835'
  dark-text: '#E8F2F8'
  dark-text-muted: '#B1C1CE'
  dark-hairline: '#365061'
typography:
  headline-display:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 3rem
    fontWeight: 600
    lineHeight: 1.18
  headline-display-mobile:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 2rem
    fontWeight: 600
    lineHeight: 1.25
  headline-md:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 1.5rem
    fontWeight: 600
    lineHeight: 1.35
  body-md:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.8
  label-md:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 1rem
    fontWeight: 600
    lineHeight: 1.4
  caption-sm:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.6
rounded:
  control: 8px
  media: 12px
  brand: 24px
spacing:
  space-2: 8px
  space-4: 16px
  space-6: 24px
  space-8: 32px
  space-12: 48px
  space-20: 80px
  page-width: 75rem
  reading-width: 42rem
  target-min: 44px
components:
  page:
    backgroundColor: '{colors.canvas}'
    textColor: '{colors.brand-ink}'
    typography: '{typography.body-md}'
    width: '{spacing.page-width}'
  page-dark:
    backgroundColor: '{colors.dark-canvas}'
    textColor: '{colors.dark-text}'
    typography: '{typography.body-md}'
    width: '{spacing.page-width}'
  reading-content:
    typography: '{typography.body-md}'
    width: '{spacing.reading-width}'
  hero-title:
    typography: '{typography.headline-display}'
  hero-title-mobile:
    typography: '{typography.headline-display-mobile}'
  brand-panel:
    backgroundColor: '{colors.brand-ink}'
    textColor: '{colors.brand-sky}'
    rounded: '{rounded.brand}'
    padding: '{spacing.space-8}'
  button-primary:
    backgroundColor: '{colors.primary}'
    textColor: '{colors.surface}'
    typography: '{typography.label-md}'
    rounded: '{rounded.control}'
    height: '{spacing.target-min}'
    padding: '{spacing.space-4}'
  button-primary-dark:
    backgroundColor: '{colors.brand-sky}'
    textColor: '{colors.dark-canvas}'
    typography: '{typography.label-md}'
    rounded: '{rounded.control}'
    height: '{spacing.target-min}'
    padding: '{spacing.space-4}'
  service-heading:
    typography: '{typography.headline-md}'
  surface-caption:
    backgroundColor: '{colors.surface}'
    textColor: '{colors.text-muted}'
    typography: '{typography.caption-sm}'
  surface-caption-dark:
    backgroundColor: '{colors.dark-surface}'
    textColor: '{colors.dark-text-muted}'
    typography: '{typography.caption-sm}'
  page-divider:
    backgroundColor: '{colors.hairline}'
    height: 1px
  page-divider-dark:
    backgroundColor: '{colors.dark-hairline}'
    height: 1px
  content-media:
    rounded: '{rounded.media}'
---

# 昴星科技官网设计语言

## Overview

**初稿 · 待评审。** 官网面向想了解两项业务、寻找合作入口或查阅公司信息的访客。首页先交代「杭州昴星科技有限公司」是谁，再给出「查看业务与服务」和「联系我们」两个入口。智能导盲眼镜与智慧宫庙在业务区并列展示，读者打开任一条目就能看到对应介绍。

首页唯一的品牌视觉焦点是一块深蓝色展面，淡蓝的正式独立图形居中，留出足够空间让柔和的轮廓和短 `p` 字尾自己成立。品牌资产沿用已确认的主稿及安全留白规则。详见[标志使用规范](design/brand/README.md)。

## Colors

| 核心颜色 | HEX | 用途 |
| --- | --- | --- |
| 雾白 `canvas` | `#F6FAFD` | 浅色页面底，保留正文区的细微蓝调 |
| 品牌深蓝 `brand-ink` | `#17374E` | 浅色正文、首页品牌展面 |
| 品牌淡蓝 `brand-sky` | `#86C6EF` | 正式标志、深色模式主操作 |
| 操作蓝 `action-ink` | `#185477` | 浅色按钮、正文链接、键盘焦点 |
| 夜蓝 `dark-canvas` | `#101E2A` | 深色页面底 |
| 冰白 `dark-text` | `#E8F2F8` | 深色正文 |

浅色次文字用 `text-muted`，深色次文字用 `dark-text-muted`。明暗模式跟随系统。深色下用 `dark-surface` 区分浮层，保留 `brand-ink` 展面与淡蓝图形。淡蓝标志在深蓝展面上的对比度约 `6.7:1`。浅色正文及链接各自使用深色文字；结构线只分组，交互边界与键盘焦点另外使用达到 `3:1` 的颜色。建议每组普通文字与实际底色达到 `4.5:1`，正文链接保留下划线。

## Typography

拉丁字母与数字拟用 Atkinson Hyperlegible Next，利用 `I`、`l`、`1` 等字形的区分提升邮箱和联系方式的辨识度。接入时在导出的字体变量后依次补入 Noto Sans CJK SC、PingFang SC、Microsoft YaHei 及系统无衬线字体，为中文提供回退。品牌字标使用正式 SVG。

在默认字号下，首屏主标题为 `48px / 1.18`，窄屏为 `32px / 1.25`。段落标题为 `24px / 1.35`，正文 `16px / 1.8`，日期及次要说明可用 `14px / 1.6`。标题与操作用 600，正文用 400。中文自然换行，正文左对齐，阅读宽度约 36–40 个汉字。

## Layout

桌面使用 `1200px` 内容上限，首屏约 `7:5` 分栏，文案、入口与下方业务区共用左对齐线。`1024px` 以下首屏改为单栏，让标题和入口先于图形；窄屏可省略独立展面。窄屏页边距从 `16px` 起，桌面约 `32–48px`。区段间距为手机 `48px`、桌面 `80px`，组内间距随内容采用 `8–24px`。

```text
桌面
[字标]                                   [导航]
┌────────────────────────┬────────────────────┐
│ 杭州昴星科技有限公司    │                    │
│ 简短公司介绍            │   正式淡蓝图形      │
│ [查看业务与服务] 联系我们│   深蓝展面          │
└────────────────────────┴────────────────────┘
 业务与服务
 智能导盲眼镜              摘要（有则显示）
 智慧宫庙                  摘要（有则显示）

手机
[字标]                 [菜单]
杭州昴星科技有限公司
简短公司介绍
[查看业务与服务] 联系我们
业务与服务
智能导盲眼镜
智慧宫庙
```

首页顺序为公司介绍、业务与服务、关于我们、文章动态、联系信息。业务列表使用平铺索引：桌面上标题与摘要分列，手机按各条目的标题、摘要顺排。业务详情与文章正文共用 `42rem` 阅读列；联系页直接展示可用联系方式。真实封面出现在相关条目内，缺图时保留标题和现有摘要。

## Elevation & Depth

深蓝展面与雾白页面构成首页主要层次，其余内容依靠间距和 1px 分隔线分组。服务条目与文章列表保持平面，手机菜单浮层用实底和边界定位。静态品牌构图在关闭脚本和减少动态的环境下也应完整可读。如后续评审保留粒子实验，限定在品牌展面内，提供暂停控制，并以静态图形作为默认降级画面。

## Shapes

按钮与菜单项用 `8px` 小圆角，真实内容图片用 `12px`。首页深蓝展面单独使用 `24px` 的大圆角，呼应字标圆润的轮廓。列表项通过间距与分隔线区分，可点击边界随标题或对应链接显示。

## Components

- **页头与导航**｜复用正式字标及 CMS 导航。当前页通过下划线、字重和 `aria-current` 表示。手机菜单保留无 JavaScript 时可用的入口，打开后支持 Escape 和焦点返回。
- **主要与次要操作**｜首屏实心「查看业务与服务」链接至业务列表，「联系我们」用带下划线的文字链接。操作目标至少 `44px`，菜单与正文链接均提供可见焦点。悬停可调整明度或下划线，即使静止也保持状态可辨。
- **首页业务索引**｜两项业务均直接可见。链接使用业务名称，摘要有内容时再显示。已有 Banner 字段可继续供单独的宣传内容使用；是否在新版首页保留 Banner 展位，等初稿评审确认。
- **文章与联系信息**｜日期、摘要缺失时省略对应行。正文链接用下划线。邮箱或电话在有效时直接可用，注册地址按实际用途标注。

## Do's and Don'ts

- 设计评审先看首屏按钮和两项业务能否被快速找到，再看色板、品牌图形比例与圆角。
- 保持正式标志形状、比例、颜色和留白。淡蓝只在浅底上作品牌识别用，操作和说明使用深色。
- 现有业务介绍仍需补充，样稿只使用已确认的名称和路径。功能、状态、客户案例和数字随实际资料补入。
- 业务入口同时可见，图形和 CMS Banner 不承担唯一导航。跟随 `prefers-reduced-motion`，并用键盘、窄屏及 200% 缩放确认阅读顺序与操作入口。
- 评审期间在本文件调整令牌和规则，随后重新校验并导出；现行站点仍由 `src/styles.css` 提供主题样式。
