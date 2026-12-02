# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/).

## 2026-12-02

### Added

- 新增本地视频短代码，浏览器不支持 HTML5 播放时显示提示文字。
- 新增 Bilibili 播放器短代码，窄屏下降低播放器高度。
- 新增 Moments 时间线，按时间倒序展示短动态，示例站点可从主导航进入。

### Changed

- 主题元数据改为 `theme.yaml`。
- 访问统计、Twitter 卡片和 Open Graph 改为使用主题自己的模板。
- 中文阅读时间文案改为「预计阅读」。
- 最低 Hugo 版本提高到 0.169.0。
- 示例站点关闭分类和标签页。
- 页面模板改到 Hugo 新的布局路径，局部模板移到 `_partials`。
- 评论改为除首页以外的页面都显示。

### Fixed

- 修正 CodePen 短代码的 `id` 参数。

Full Changelog: [0a005be...b4bb792](https://github.com/fantasticmao/momo/compare/0a005be...b4bb792)

## 2026-11-12

### Changed

- 正文栏宽另计左右内边距，内容宽度仍为 800px。
- 图片、视频、画布和嵌入内容限制在栏宽内。
- 过宽的数学公式在栏内横向滚动。
- 行内代码字号与周围文字一致，代码块制表符按 4 个空格显示。
- 上下标、缩写和分隔线使用统一排版。
- 回到顶部按钮按内容栏定位。
- 移动端不再自动放大文字，链接按下时去掉系统点击高亮。

Full Changelog: [7d013f3~...7d013f3](https://github.com/fantasticmao/momo/compare/7d013f3~...7d013f3)

## 2026-11-11

### Added

- 新增 UI 设计稿 `momo.pen`，对齐正文页、列表页、窄屏页和 404 页面。

### Changed

- 站点标题支持回到首页。
- 当前导航栏支持链接加粗。
- 窄屏下拉菜单支持绝对定位。
- 文章发表日期和阅读时间替换成更淡的文字颜色。
- 正文链接替换成蓝色 `#1565c0` 和深蓝色 `#0d47a1`。
- 页脚内容支持行内展示。

Full Changelog: [833ef2b~3...833ef2b](https://github.com/fantasticmao/momo/compare/833ef2b~3...833ef2b)
