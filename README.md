# hugo-theme-dream2.0-plus

**在线演示（Demo）：<https://www.wsjj.top>**

![screenshot](https://raw.githubusercontent.com/wsjj-official/hugo-theme-dream2.0-plus/main/images/screenshot.png)

> **这是 [halo-theme-dream2.0-plus](https://github.com/hcjike/halo-theme-dream2.0-plus) 的 Hugo 移植版（非官方）。**
> 原主题是为 Halo 2.x 写的，本仓库把它完整搬到了 Hugo：保留原主题的 CSS / JS / 图标 / 光标 / 特效脚本，重写了模板层（Thymeleaf → Go Template），并把 Halo 专有功能换成了 Hugo 生态里的等价实现。

<p align="center">
  <a href="https://gohugo.io"><img alt="Hugo" src="https://img.shields.io/badge/hugo-0.120%2B-brightgreen?style=flat-square" /></a>
  <a href="./LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" /></a>
  <img alt="status" src="https://img.shields.io/badge/status-移植完成%20%2F%20持续打磨-success?style=flat-square" />
</p>

---

## 声明

| 项 | 说明 |
|---|---|
| 原主题 | [hcjike/halo-theme-dream2.0-plus](https://github.com/hcjike/halo-theme-dream2.0-plus)（Halo 2.x） |
| 本仓库 | Hugo 移植版，**非原作者发布**，与原作者无隶属关系 |
| 授权 | 沿用原主题的 MIT 协议，版权声明见 [LICENSE](./LICENSE) |
| 设计版权 | 视觉设计、交互、图标与特效脚本归原主题作者所有 |
| 适用 | Hugo 0.120+（主题内部按 0.146 开发验证，站点在 Hugo 0.170 上跑通） |

如果你要在 Halo 上用这个主题，请去原仓库；本仓库只服务 Hugo 用户。

---

## 特性

- **三栏布局**：左侧个人卡 + 分类 + 随机文章 + 标签，中间正文，右侧公告 + 音乐 + 微信 + 纪念日 + 最新文章 + 最新评论
- **首页**：Swiper 轮播、公告条、文章卡片流、窗口式分页（`1 2 3 … 22`）
- **文章页**：封面头图 + 分类胶囊、悬浮目录（点击跳转 + 滚动高亮）、正文排版、版权卡、分享条（微博/QQ/QQ空间/微信/豆瓣/复制）、上下篇
- **夜间模式**：`dark` / `light` / `system` 三态，跟随系统或强制指定，用户选择记在 `localStorage`
- **代码高亮**：Chroma 双主题（浅色页面用 xcode-dark 黑底白字，深色页面用 xcode 白底黑字），右上角一键复制
- **Live2D 看板娘**：自托管模型（fghrsh 格式），可拖动、换装、截图、关闭
- **音乐播放器**：APlayer + Meting，直接读网易云歌单
- **Twikoo 评论**：按 `完整 URL` 分组，多站点共用同一 Twikoo 也不会串评论
- **站内搜索**：构建时生成 `/index.json`，纯前端检索，`/` 或 `Ctrl+K` 唤起
- **归档 / 分类 / 标签 / 日志 / 图库 / 友链 / 404** 全部按原主题风格重做
- **过场动画**：轨道式 loading，背景跟随主题（浅色白底 / 深色黑底）
- **页脚**：四行信息（版权 / 备案 / 建站时间 + 访问量 / 云服务商）+ 自定义徽章位

---

## 安装

### 方式一：git submodule（推荐）

```bash
cd your-hugo-site
git submodule add https://github.com/wsjj-official/hugo-theme-dream2.0-plus.git themes/dream2-plus
```

### 方式二：直接拷贝

把本仓库整个目录放到你站点的 `themes/dream2-plus/` 下。

### 方式三：Hugo Modules

```bash
hugo mod init github.com/you/your-site
```

```toml
# hugo.toml
[module]
  [[module.imports]]
    path = "github.com/wsjj-official/hugo-theme-dream2.0-plus"
```

### 启用

```toml
# hugo.toml
theme = 'dream2-plus'
```

---

## 最小配置

**1. 站点基本参数**（`hugo.toml`）

```toml
baseURL = 'https://example.com/'
title   = '我的博客'
theme   = 'dream2-plus'

[params]
  author      = '你的名字'
  description = '站点描述'
  avatar      = 'images/avatar.png'      # 放在 static/images/ 或 assets/images/
  logo        = '/images/logo.png'       # 亮色模式 logo
  stats       = true                     # 页脚访问统计（busuanzi）

  # 页脚右侧徽章（任意 HTML，留空则不显示）
  footer_badges = '<a href="https://example.com" target="_blank"><img src="/images/badge.svg" alt="badge" style="height:15px"></a>'

[params.live2d]
  enable          = true
  cdnPath         = '/live2d/models/'    # 注意前导斜杠，否则子页面会 404
  modelId         = 0
  modelTexturesId = 0
  tools           = ['asteroids', 'switch-model', 'switch-texture', 'photo', 'info', 'quit']
  drag            = true
  mobile          = false

[params.twikoo]
  enable           = true
  envId            = 'https://twikoo.example.com'
  jsUrl            = 'https://cdn.jsdelivr.net/npm/twikoo@1.6.44/dist/twikoo.all.min.js'
  pathOrigin       = ''   # 留空用当前域名；本地预览线上评论时填站点域名
  showStaticComments = false
```

**2. 主题配置** `data/dream2plus.yaml`

这份文件是从 Halo 主题配置里抽出来的，包含 `basic_info` / `basic_style` / `post` / `sidebar` / `enhance` / `custom` 等分组，控制：

- 站点名、页脚备案号、建站时间、公告文案、浏览器标题切走时的文字
- 主题色 `#50bfff` / 夜间色 `#5d93db`、默认主题、横幅图、背景图、字体
- 侧栏组件顺序（`sidebar_show` 数组，含 `type` / `position` / `hide`）
- 音乐歌单 ID、微信小程序二维码、纪念日日期、自定义社交链接

> 想改侧栏顺序，改 `sidebar_show` 里各条目的 `position`（`left` / `right`）顺序即可。

**3. 内容**

```
content/
├── _index.md
├── archives/            # 文章（也可以换成 posts/，同步改 hugo.toml 的 mainSections）
├── about.md
├── moments.md           # layout: moments
├── links.md             # layout: links
├── photos.md            # layout: photos
└── search.md            # layout: search
```

---

## 目录结构

```
.
├── theme.toml
├── data/
│   └── dream2plus.yaml          # 主题配置（从 Halo 抽取）
├── layouts/
│   ├── _default/
│   │   ├── baseof.html
│   │   ├── single.html          # 文章页
│   │   ├── list.html            # 归档 / 普通列表
│   │   ├── terms.html           # 分类·标签索引
│   │   ├── taxonomy.html        # 单个分类/标签页
│   │   ├── links.html / moments.html / photos.html / search.html
│   │   └── rss.xml
│   ├── partials/
│   │   ├── head.html navbar.html banner.html sidebar.html footer.html
│   │   ├── post-card.html pagination.html comments.html live2d.html
│   │   ├── theme-config.html actions.html scripts.html favicon.html
│   ├── index.html               # 首页（轮播 + 列表 + 分页）
│   ├── index.json               # 站内搜索索引
│   └── 404.html
└── static/
    ├── assets/                  # 主题原生资源 163 个文件（CSS/JS/字体/光标/特效）
    ├── css/                     # 移植补充样式 + Chroma 双主题
    └── js/                      # 主题运行时（dream2.js / search.js / searchpage.js）
```

---

## 与原主题（Halo 版）的差异

Halo 有些能力是平台提供的，Hugo 里没有，做了等价替代：

| 原主题（Halo） | 本移植版 | 说明 |
|---|---|---|
| Halo 评论组件 | **Twikoo** | 自建 Twikoo，按完整 URL 分组；历史评论可由 Halo 导出后导入 |
| Halo 搜索插件（服务端） | `/index.json` + 前端检索 | 构建时生成索引，支持 `Ctrl+K` / 分词语义 |
| `common.js` 的 pjax（swup） | 轨道过场动画 + 整页跳转 | 避免与 Twikoo / 搜索 / Live2D 初始化冲突 |
| 服务端 Shiki 高亮 | Hugo Chroma | 双主题配色，可自定义 |
| Halo 文章点赞 / 阅读数 | 未实现 | 需要额外的计数后端，页脚访问量仍用 busuanzi |
| Halo 控制台入口 | 移除 | Hugo 无后台 |
| 樱花 / 雪花 / 雨 / 灯笼等 canvas 特效 | 脚本已随主题提供 | 原站配置里是 `none`，默认不启用；打开 `DreamConfig.effects_*` 即可 |
| Live2D 插件 | live2d-widgets + 自托管模型 | 观感一致，模型放 `static/live2d/models/` |

---

## 已知限制

1. **搜索需要 `index.json`**：`hugo.toml` 里要保留 `[outputs] home = ['HTML', 'RSS', 'JSON']`；
2. **Live2D 模型不自带**：体积较大（约 46MB），请自行放置到 `static/live2d/models/`，或用 CDN；
3. **TOC 跳转依赖 `scroll-padding-top`**：固定导航高度变了要同步调整（默认 78px）；
4. **音乐播放器依赖公开 Meting API**：接口失效时播放器会隐藏；
5. 主题自带的 `assets/js/common.min.js` 是 Halo 版编译产物，只用到其中主题无关的部分（主题模式、侧栏、TOC、复制等），如遇异常可只用 `js/dream2.js`。

---

## 致谢

- 原主题作者：[hcjike](https://github.com/hcjike)、mjsoftking、Nineya 及所有贡献者
- Live2D：[stevenjoezhang/live2d-widget](https://github.com/stevenjoezhang/live2d-widget)、模型来自 fghrsh 的 live2d_api
- 播放器：[MoePlayer/APlayer](https://github.com/MoePlayer/APlayer)、[metowolf/MetingJS](https://github.com/metowolf/MetingJS)
- 图标：[Remix Icon](https://remixicon.com/)
- 评论：[imaegoo/twikoo](https://github.com/imaegoo/twikoo)
- 访问统计：[busuanzi](https://busuanzi.ibruce.info/)

## License

[MIT](./LICENSE) — 版权归原作者所有，移植部分同样以 MIT 发布。


---

## English

**hugo-theme-dream2.0-plus** is an unofficial **Hugo port** of the Halo theme
[halo-theme-dream2.0-plus](https://github.com/hcjike/halo-theme-dream2.0-plus) by hcjike.
All visual design, CSS, icon fonts, cursor styles and effect scripts come from the original
theme (MIT). Only the template layer was rewritten: Thymeleaf → Go templates, and
Halo platform features were replaced with Hugo-native equivalents (Twikoo comments,
JSON index search, Chroma highlighting, orbit page transition).

**Live demo:** <https://www.wsjj.top>

![thumbnail](https://raw.githubusercontent.com/wsjj-official/hugo-theme-dream2.0-plus/main/images/tn.png)

### Install

```bash
git submodule add https://github.com/wsjj-official/hugo-theme-dream2.0-plus.git themes/dream2-plus
```

```toml
# hugo.toml
theme = 'dream2-plus'
```

### Why it should be listed as a separate theme

- It is a **cross-platform port** (Halo → Hugo), not a Hugo fork: the original theme is not
  available for Hugo users at all, so this port does not duplicate any existing Hugo theme.
- The template layer (14 layouts + 12 partials), search index, comment integration,
  TOC jumping, dual-theme code highlighting and mobile drawer were written from scratch.
- Licensed MIT, with original copyright notices preserved in `LICENSE`.

### Features

Three-column layout · carousel · article cards · floating TOC with scroll-spy ·
light/dark/system color scheme · Chroma dual-theme code blocks with copy button ·
Twikoo comments · client-side search (`/index.json`) · APlayer + Meting music widget ·
Live2D widget · archives/categories/tags/moments/gallery/friends/404 pages ·
orbit page transition · footer with ICP slots and configurable badges.
