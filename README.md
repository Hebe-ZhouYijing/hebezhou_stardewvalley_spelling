# Stardew Valley Spelling Practice · 星露谷物语单词拼写练习

A clean, keyboard-driven **spelling practice web app** built on the complete Stardew Valley Wiki vocabulary — 396 words across 9 topics, with Chinese translations, official wiki item icons, auto-generated pronunciation, and a pixel-art title.

一个以「星露谷物语」维基词库为核心的**打字拼写练习网页**：9 大主题、396 个单词，中英对照、维基官方图标、自动朗读发音，像素风标题。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![No Build](https://img.shields.io/badge/build-none-brightgreen)](#)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#)

## Features / 功能特性

- **9 themed word packs / 9 大主题词库** — Crops 作物 (40) · Trees 树木 (8) · Fish 鱼类 (68) · Minerals & Gems 矿物与宝石 (53) · Forage 采集物 (24) · Cooking 烹饪料理 (81) · Villagers 村民 (38) · Monsters 怪物 (42) · Artifacts 古物 (42)
- **Ghost-word typing / 阴影单词拼写** — the word sits in the center as a light shadow; each correct keystroke solidifies a letter. A wrong key shakes the card and never advances. 单词以浅色阴影居中显示，敲对字母才逐字变实；拼错抖动提示、不前进。
- **Auto pronunciation / 自动朗读** — when a word is completed, the app jumps to the next word and speaks it automatically (Web Speech API, `en-US`). A speaker button lets you replay it anytime. 拼对后自动进入下一词并朗读英文；喇叭按钮可反复重听。
- **Wiki item icons / 维基图标** — each word shows its official Stardew Valley Wiki icon alongside a Chinese hint. 每个单词配维基官方像素图标与中文提示。
- **Congratulations animation / 通关庆祝** — finishing a whole topic triggers a bouncy "Congratulations!" overlay with confetti, plus time and error stats. 完成一个主题弹出「Congratulations!」弹跳动画与彩带，附用时和错误次数。
- **Local progress / 本地进度** — completion is saved in `localStorage` and shown on each topic card. 进度存于浏览器本地，卡片显示完成度。
- **Zero dependencies / 零依赖** — a single `index.html`. Open it in any modern browser and play. 纯单文件静态页面，无需构建、无需服务器。

## Play online / 在线试玩

> 部署后填写你的 GitHub Pages 地址：
> **https://hebezhou.surge.sh** （已上线）
> GitHub Pages（部署后启用）：**https://hebe-zhouyijing.github.io/stardew-spelling/**

## Screenshots / 截图

| 主菜单 Menu | 拼写练习 Typing |
| --- | --- |
| ![Menu](docs/shot_menu.png) | ![Typing](docs/shot_typing.png) |

## Run locally / 本地运行

```bash
git clone https://github.com/Hebe-ZhouYijing/stardew-spelling.git
cd stardew-spelling
# 直接双击 index.html，或：
python3 -m http.server 8080   # 然后打开 http://localhost:8080
```

> 发音依赖浏览器的 Web Speech API，推荐使用 Chrome / Edge / Safari。

## Deploy to GitHub Pages / 部署到自己的 GitHub Pages

1. Fork 或本仓库导入到你的账号；
2. **Settings → Pages → Source** 选择 `main` 分支 / 根目录；
3. 稍等片刻即可通过 `https://<你的用户名>.github.io/<仓库名>/` 访问。

## Project structure / 项目结构

```
stardew-spelling/
├── index.html        # 完整应用（HTML + CSS + JS + 内嵌词库，单文件）
├── docs/             # 截图
│   ├── shot_menu.png
│   └── shot_typing.png
├── LICENSE           # MIT License
└── README.md
```

## Data source / 数据来源

- 单词与分类结构来自 [Stardew Valley Wiki](https://stardewvalleywiki.com)（英文站）；
- 中文名称取自该维基的官方中文语言链接（zh.stardewvalleywiki.com）；
- 物品图标为 [Stardew Valley Wiki](https://stardewvalleywiki.com) 的像素素材，版权归 [ConcernedApe](https://twitter.com/ConcernedApe) 所有，本项目仅作学习交流用途。
- 发音由浏览器 Web Speech API 自动生成。

Stardew Valley is a trademark of ConcernedApe. This project is an unofficial fan-made educational tool and is not affiliated with or endorsed by ConcernedApe.

## License / 许可证

[MIT](LICENSE) © 2025 Hebe_Zhou · 有任何建议可联系：Hebe_Zhou03@163.com · [GitHub：Hebe-ZhouYijing](https://github.com/Hebe-ZhouYijing)
