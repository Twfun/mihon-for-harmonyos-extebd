# Honya 图源规则仓库

[Honya](https://github.com/Twfun/Honya) 是基于 [Mihon](https://github.com/mihonapp/mihon) 二次开发的鸿蒙原生漫画阅读器。这里维护可独立更新的图源规则，覆盖多语言、中文、简体中文和繁体中文等入口。

## 订阅

在 Honya 的 **浏览 → 规则仓库 → 仓库 → 添加规则仓库** 中粘贴以下地址。

```text
https://raw.githubusercontent.com/Twfun/mihon-for-harmonyos-extebd/main/index.json
```

已订阅的用户点击「立即同步」，再到「待更新」中更新已安装的图源。无需移除原订阅或卸载图源。新图源可在「未安装」中按名称和语言查找。

## 图源与兼容性

[完整索引](index.json) 含 196 条规则，同一站点的不同语种或独立内容入口分开维护。客户端按内容分级和解析能力展示，实际可用范围还受站点权限与网络环境影响。

- 云虫（原画）和雲蟲（原畫）分别提供中文和繁体目录。Honya 0.1.6 只显示插画，完整配文可在作品详情打开 WebView 查看。
- ZealPlane 按单篇展示公开作品。Internet Archive 按卷展示早期漫画扫描件。
- Renta! 亂搭支持新刊浏览和搜索。1.0.2 优先请求 WebP 或 JPEG 试阅图片。原版 0.1.6 只打开默认卷，默认卷没有试阅时可能无法阅读。补丁版只列出官网明确标注的普通级试阅卷。
- 顶漫画、IndianManga、Project Suki、MangaDraft、国漫吧及迁移至新域名的 Manga Ball 需要新增的客户端解析支持。原版 0.1.6 不能仅靠同步订阅启用这些规则。国漫吧目录可加载，但图片服务器间歇返回 403 或 520。
- 需要专用解析器的图源会标注兼容性要求。若提示不支持，请先检查客户端版本。部分站点只提供公开章节或试读。
- Say Comics 的部分入口已跳转到无关域名，暂不建议使用，待确认有效地址后更新。

## 仓库内容

- [index.json](index.json) 和 [index.min.json](index.min.json) 是同一份订阅清单，包含图源 ID、语言、版本、分级、格式要求及规则摘要。
- [rules/](rules/) 存放单源 JSON 规则。[icons/](icons/) 存放图标，同站点的多语言规则可以共用图标。
- 更新已有规则时保留 ID、递增版本号，并将两个索引中的 SHA-256 同步到对应规则文件。相对链接从当前订阅地址解析。本轮新增及更新的文件使用带版本的文件名，例如 `rules/renta.zh-hant.v1.0.2.json`。后续更新请一并更改文件名和索引中的相对路径，避免旧缓存影响安装。若摘要校验失败，请重新同步仓库后再试。

图源信息和图标参考 [Keiyoushi 扩展目录](https://keiyoushi.github.io/extensions/) 及[上游项目](https://github.com/keiyoushi/extensions-source)。仓库不分发漫画文件、账号或会话凭据。
