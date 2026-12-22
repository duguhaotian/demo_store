# AI Agent 每日热点博客 Top 10

从 X（Twitter）News 聚类抓取、按 **独立 `post_id` 数** 去重后的 AI Agent / 智能体相关原创博客日榜。

**最新一期：** [2026-12-22](./2026-12-22.md)

本目录由定时自动化每天 UTC 01:00 更新。每期一份 Markdown 可读稿 + 一份 JSON 机器可读稿。

## 排名规则

有互动指标时（likes / bookmarks / reposts / quotes / impressions）：

`score = likes + 2*bookmarks + 3*reposts + 2*quotes + impressions/1000`

本仓库近期多次遇到 X API credits 耗尽（`total_balance = 0`），拿不到帖子级互动。此时退化为：

1. 同一 News 聚类里的 **独立 `post_id` 数**（不是列表长度）
2. `news.updated_at` 新近优先
3. 有官方 / 作者原创博客的条目优先于纯转发

新原文（含前 1–2 天漏收的折叠）先占座位；昨日已上榜且 unique 未到约 1.3× 的 leftover 只填剩余席。

## 入选 / 剔除

- **入选：** AI agent、agentic、智能体、coding agent、multi-agent、swarm。
- **剔除：** 邀请码 / waitlist 刷屏、NFT mint、纯大模型发布（没有 agent 产品）、昨日已上榜且原文未变的 leftover（unique 未到约 1.3× 不续榜）。
- **一条事件一行：** 同一产品的多条新闻并入一条。
- **漏收回补：** 前 1–2 天有原创、当时未进 Top 10 的，可按 unique 折进本日。

## 历史

| 日期 | 文件 |
| --- | --- |
| 2026-12-22 | [2026-12-22.md](./2026-12-22.md) · [2026-12-22.json](./2026-12-22.json) |
