# June Cao 个人学术主页

本站用 [HugoBlox Academic CV](https://github.com/HugoBlox/hugo-theme-academic-cv) 模板搭建，托管在 GitHub Pages。每次在 GitHub 上改动文件并提交（Commit），网站会在 2–3 分钟后自动更新。

## 常改的文件

| 想改什么 | 文件 |
|---|---|
| 姓名、职位、简介、研究兴趣、社交链接、奖项 | `data/authors/me.yaml` |
| 头像 | 替换 `assets/media/authors/me.png`（文件名保持不变，最好是正方形照片） |
| 首页各栏目文字（Research、Service、Teaching、PhD、Contact） | `content/_index.md` |
| 顶部菜单 | `config/_default/menus.yaml` |
| 网站标题、配色 | `config/_default/params.yaml` |

## 添加一篇新论文

1. 进入 `content/publications/`，点 **Add file → Create new file**。
2. 文件名写成 `2027-short-title/index.md`（用年份加几个英文单词，中间用连字符）。
3. 复制下面的模板并修改，然后点 **Commit changes**：

```yaml
---
title: "Paper title"
authors:
  - "Co-author One"
  - me
date: "2027-01-01T00:00:00Z"
publishDate: "2027-01-01T00:00:00Z"
publication_types: ["article-journal"]
publication: "*Journal Name*, 12(3), 100-120"
peer_reviewed: true
featured: false
hugoblox:
  ids:
    doi: "10.xxxx/xxxxx"
---
```

- `me` 代表她本人，在作者列表里会显示为 June Cao。
- `featured: true` 的论文会出现在首页的 “Selected Publications” 里。

## 说明

- `layouts/_partials/functions/build_links.html` 修正了模板自带的一个错误，请不要删除这个文件。
- 头像目前是一个带 “JC” 字样的占位图，请换成真实照片。
