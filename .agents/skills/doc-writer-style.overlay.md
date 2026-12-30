---
overlay-for: doc-writer-style
purpose: 登记 yangjing-site（Hugo + FixIt，2026-12 由 Hexo 迁移）对 doc-writer-style skill 的站点取值：frontmatter 格式、文件名、分类词表
ssot: 本文件只登记站点侧取值与指针；通用写作规则留在 skill 正文与 references/，MUST NOT 在此复制
---

# yangjing-site — doc-writer-style 站点 overlay

## 1. 站点事实

- 博客系统：Hugo + FixIt 主题，配置见 `hugo.yaml`；[references/hexo-frontmatter.md](doc-writer-style/references/hexo-frontmatter.md) 只适用于迁移前的 Hexo 时期
- 文章目录：`content/blog/`；URL 由 frontmatter 的 `date` 与文件名生成为 `/年/月/日/<文件名>/`
- 风格语料：`content/blog/` 下 150+ 篇已发布文章（2010-2026）

## 2. frontmatter（明确要求：新文章沿用存量格式）

用 `---` 完整包裹（Hugo 不接受省略开头 `---` 的旧 Hexo 写法），字段顺序固定 title → date → categories → tags：

```yaml
---
title: Milvus 向量数据库实践入门
date: 2025-07-23 09:31:35
categories: [ai]
tags: [milvus, postgresql, qwen3, embedding]
---
```

- categories 用列表，从已有分类中选（迁移后分类为单层，不再有 `data/postgresql` 这类层级）：scala、java、rust、data、ai、essay、work、programming、akka、pulsar；历史另有 spark、elasticsearch、cassandra、postgresql、unix/linux，确有需要可新增
- tags 用小写英文；随笔可留空（`categories:`、`tags:` 后不填或省略）
- 草稿在 frontmatter 加 `draft: true`，不再使用 `_drafts/` 目录

## 3. 文件名

`content/blog/标题.md`，文件名不带日期前缀，标题保留中文原词、词间用 `-` 连接（如 `AI-协作编程-SOP：架构师驱动-结对编程模式.md`，对应 URL `/2025/08/22/AI-协作编程-SOP：架构师驱动-结对编程模式/`）；翻译文的"译-"前缀同样进文件名。
