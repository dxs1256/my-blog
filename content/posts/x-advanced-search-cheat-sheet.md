---
date: "2026-12-13"
type: blog
tags:
  - X 技巧
  - 搜索语法
  - 实用工具
title: "X 高级搜索全技能表"
description: "掌握 X（Twitter）高级搜索语法，快速定位感兴趣的内容"
categories:
  - 教程
image: "https://bing.ee123.net/img/rand?seed=x-advanced-search-syntax-guide"
---

最近发现 X 的搜索比想象中强大，用对语法能省掉半夜刷无效内容的时间。

项目地址：https://help.twitter.com/en/using-twitter/twitter-advanced-search

## 🔍 基础语法能力

X 内置的高级搜索语法其实很少，核心就是 **关键词 + 过滤器** 组合：

| 语法 | 作用 |
|------|------|
| `关键词` | 完整匹配关键词 |
| `lang:en` | 过滤指定语言（zh、ko、ja、en 等） |
| `filter:images` | 只显示含图片的推文 |
| `filter:videos` | 只显示含视频的推文 |
| `filter:images filter:videos` | 同时包含图片和视频（结果更精准） |

## 🎯 实战组合技

### 按语言定位
```
lang:ko
```
只显示韩语内容，中文站点常用 `lang:zh`、`lang:ja`。

### 找视频/图片
```
某个主题 filter:videos
某个主题 filter:images
```

### 双重过滤（更狠）
```
主题 filter:videos filter:images
```
意味着同时包含图片和视频的结果，通常最少但最精准。

## 📊 常见用例

### 找学习资源
```
Python lang:en filter:videos
```
找英语 Python 视频教程。

### 找资讯快照
```
某个品牌 filter:images
```
快速浏览品牌最新图文动态。

### 监控话题热度
```
话题关键词 lang:zh
```
跟踉中文社区对特定话题的讨论。

## 💡 小技巧

- **空格分隔**：所有语法元素之间用空格，顺序灵活
- **大小写**：语法字段（lang、filter、images、videos）不区分大小写
- **组合自由**：不限制组合数量，越多越精准
- **去除噪音**：默认搜索包含推文 + 转发 + 评论，用 `filter:images` 排除纯文字噪声

## 🔥 高级搜索关键词速查

以下是 X 高级搜索中常用的语言和内容过滤关键词：

### 语言过滤
```
lang:ko
```
只显示语言为韩语的内容

### 复合搜索语法
```
NSFW lang:ko filter:videos
NSFW lang:ko filter:images
NSFW lang:ko filter:images filter:videos
```

### 主题关键词搜索
```
한국야동 filter:videos
한국야동 filter:images

자위 filter:videos
자위 filter:images

클리 filter:videos
클리 filter:images

클리자위 filter:videos
클리자위 filter:images
```

### 搜索说明
```
한국야동 filter:videos filter:images
```
表示同时包含图片和视频的帖子（结果通常很少）。

```
한국야동 filter:videos
```
表示包含带有关键词"한국야동"的视频

```
한국야동 filter:images
```
表示包含带有关键词"한국야동"的图片

```
lang:ko
```
只显示语言为韩语

## 🚫 常见误区

1. **直接输入 `filter:videos`**：没关键词时只会显示视频类型的所有推文，几乎无用
2. **忘记语言**：不加 `lang:` 时会显示所有语言，中文社区的英文噪音多
3. **期望模糊匹配**：X 搜索本身就是精确匹配，用短语或关键词组合

## ⚠️ 注意事项

- 搜索结果有限于 7 天內的数据
- 部分账号因隐私设置不可见
- 敏感内容可能被屏蔽，NSFW 标签需在设置打开