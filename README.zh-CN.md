# Steam 喜加一清除器 (Steam Free License Cleaner)

[English](README.md) | [简体中文](README.zh-CN.md)

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-blue.svg)](LICENSE)

一个纯静态 HTML 工具，用于可视化配置并生成清除 Steam 免费游戏许可（喜加一）的浏览器脚本与一键书签。

## 功能特性

- 可视化配置请求间隔、429 限流退避时间、最大重试次数、数量上限
- 支持关键词包含/排除过滤（如仅清除 `Demo` / `Playtest`）
- 支持预览模式（`dryRun`），仅打印待移除列表而不执行删除
- 支持生成一键书签（Bookmarklet）与控制台脚本
- 脚本在 Steam 许可页运行时可显示右下角悬浮进度面板，支持暂停、继续、停止
- 自动解析 `PackageID` 并去重，成功移除的行会自动变淡

## 使用方法

1. 打开 `index.html`（或部署到 GitHub Pages）按需调整参数
2. 打开已登录的 [Steam 许可页面](https://store.steampowered.com/account/licenses/)
3. 任选其一运行：
   - 将页面上的 **拖到书签栏：清除喜加一** 拖入浏览器书签栏，在 Steam 许可页点击即可运行
   - 或复制脚本，按 `F12` 切换到 **Console** 粘贴回车运行

## 说明

由于浏览器的同源策略（CORS）与 Cookie 安全限制，独立网页无法直接代替用户向 `store.steampowered.com` 发送移除请求，因此本工具生成仅在 Steam 官方页面本地执行的脚本，不经过任何第三方服务器，也不收集任何账号信息。

## 开源协议

本项目采用 [**MITNC-1.0**（`LicenseRef-MITNC-1.0`，MIT + NO CLAUDE）](LICENSE) 协议，可自由使用、修改与分发（须遵守第 2 条 NO CLAUDE 排除条款）。
