# AGENTS.md — 羊八井花园

杨景的个人技术博客（Hugo + FixIt 主题的静态站点，发布到 GitHub Pages yangjing.github.io）。站点配置见 `hugo.yaml`（唯一的配置文件），主题是 `themes/FixIt` 子模块（固定在 `v1.0.0-rc.5` 标签）；本文档只写代码与配置无法表达的约束。

## 写文章

- 新文章放 `content/blog/<标题>.md`，文件名不带日期前缀，标题保留中文原词、词间用 `-` 连接；URL 自动生成为 `/年/月/日/<文件名>/`。frontmatter 惯例参照近期文章与 `.agents/skills/doc-writer-style.overlay.md`。
- frontmatter 必须用 `---` 完整包裹（Hugo 不接受省略开头 `---` 的旧 Hexo 写法）；字段顺序 title → date → categories → tags。草稿在 frontmatter 写 `draft: true`。
- 迁移来的旧文章（`content/blog/` 下文件名带日期前缀的）带有 `url:` 字段以保留 Hexo 时期的外链，不要改动或删除。`params.author_archive` 因主题对中文署名的 bug 保持关闭，升级主题后可重试。
- 用词与排版遵循 `docs/specs/glossary.md`（术语表），动笔前查表。
- 已发布旧文章不按词汇表回溯改写；作者点名修改时只改点名内容，不顺手重排其它。
- 文章完成后先 `hugo server` 本地预览，确认渲染、链接、代码块无误再提交。

## 仓库约束

- `weeks/`、`gliffy/`、`project/`、`examples/` 是历史资料，与博客构建无关，不要修改。
- `themes/FixIt/` 是子模块，不在其内改动；需要覆盖主题行为时放在 `layouts/`。`hugo.yaml` 影响全站渲染，改动前需作者确认；主题默认值见 `themes/FixIt/hugo.toml`。
- 构建依赖：标准版 Hugo（`brew install hugo`）与 Dart Sass（`brew install dart-sass`）。不要切到 FixIt 0.4.x 稳定版——它的样式与新版 Dart Sass 不兼容。
- 图片与附件仍放 `source/img/`、`source/files/`，通过 `hugo.yaml` 的 mounts 挂载，文章里用 `/img/...` 根路径引用。
- `source/` 只剩 `img/`、`files/` 两个静态资源目录，不要再往 `source/` 写文章。
- 个人仓库：直接在 main 分支提交，无 PR 流程。

## Git 与发布

- commit 规范见 `.agents/skills/committing/SKILL.md`（可用 `/committing`）；message 描述用中文。
- 发布由 `.github/workflows/pages.yaml` 完成：**GitHub 上的 `yangjing/yangjing-site` 仓库**推送到 `main` 时，Actions 构建站点并强制推送到 `yangjing/yangjing.github.io` 仓库（需 `DEPLOY_KEY` secret，见工作流文件头部说明）。注意本仓库 `origin` 是 gitee，推 gitee 不会触发发布；向 GitHub 推送 `main` 等于对外发布，仅在作者明确要求时执行。
