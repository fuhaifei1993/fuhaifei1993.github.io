---
title: 你好，世界
published: 2026-12-23
description: 博客搭好了，顺便记一下怎么写新文章。
tags: [博客]
category: 随笔
draft: false
---

博客搭好了，这是第一篇文章。

## 怎么写新文章

在 `src/content/posts/` 下新建一个 `.md` 文件，开头写上文章信息：

```yaml
---
title: 文章标题
published: 2026-12-23
description: 一句话简介
tags: [标签]
category: 分类
draft: false
---
```

下面用 Markdown 写正文。提交并推送到 `main` 分支后，网站会自动更新。

把 `draft` 设为 `true`，文章就不会发布。
