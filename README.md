# cxz-wp-theme

CoolXuzhi 个人网站的 WordPress 自定义主题。

## 主题结构

```
cxz-wp-theme/
├── style.css           # 主题声明文件（WordPress 必需）
├── functions.php       # 主题功能定义（加载资源、移除干扰样式等）
├── index.php           # 默认模板（WP 必需）
├── header.php          # 通用页头模板
├── footer.php          # 通用页脚模板
├── front-page.php      # 首页模板（独立设计，不使用 header/footer）
└── assets/
    ├── image-17.jpg    # 首页 Hero 背景图
    ├── Profile.jpg     # 个人头像
    ├── css/            # 样式文件
    └── js/             # 脚本文件
```

## 首页模板说明

`front-page.php` 是一个**独立设计的首页模板**：

- **不调用** `get_header()` / `get_footer()`，避免主题默认导航/容器影响首页布局
- 包含完整的 HTML 结构、内联 CSS/JS
- 引用 Chennative.ai 的远程样式和脚本资源
- 本地图片使用 `get_stylesheet_directory_uri()` 引用

## 外部资源依赖

当前主题依赖以下远程资源（后续可本地化）：

- `https://Chennative.ai/styles.css` - 主样式表
- `https://Chennative.ai/assets/script.js` - 主脚本
- `https://Chennative.ai/assets/flashload.js` - 页面加载优化
- `https://Chennative.ai/media/*` - 部分图片资源

## functions.php 功能

- **主题基础配置**：自动 Feed 链接、标题标签、缩略图、HTML5 支持
- **远程资源加载**：通过 `wp_enqueue_style/script` 加载 Chennative.ai 资源
- **首页干扰样式移除**：在首页移除 WordPress 核心样式和 Astra 主题样式
- **body 类过滤**：移除 Astra 相关的 body class
- **Emoji 脚本移除**：减少不必要的脚本加载

---

## 部署（Hostinger 自动部署）

每次 push 到 `main`，Hostinger 会通过它的 GitHub 连接自动部署到 coolxuzhi.com，通常十几秒内生效。不需要 GitHub Webhook。

hPanel 中的正确设置：

- **Repository**：`Xuzhizero/cxz-wp-theme`
- **Branch**：`main`
- **Directory / Root directory**：`wp-content/themes/cxz-wp-theme`

> **警告：目录绝不能留空，也不能填 `public_html`。** 部署会替换目标目录里的全部内容。
> 2026-12-07 曾部署到 `public_html` 根目录，WordPress 文件全部丢失，网站宕机。

因为部署会替换整个主题目录，不要直接在服务器上修改主题文件，所有改动都通过本仓库提交。
