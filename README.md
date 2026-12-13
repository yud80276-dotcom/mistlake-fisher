# 雾湖渔记 · Mistlake Fisher

![make.fun bounty](https://make.fun/badge/best-fishing-game-20261213-1200.svg)
![rank](https://make.fun/badge/best-fishing-game-20261213-1200/yud80276-dotcom/mistlake-fisher/rank.svg)
![reward](https://make.fun/badge/best-fishing-game-20261213-1200/yud80276-dotcom/mistlake-fisher/reward.svg)

参赛悬赏：[Make the best fishing game on make.fun](https://make.fun/bounty/best-fishing-game-20261213-1200)

一款原创的离线钓鱼游戏：在雾气缭绕的湖边码头上，从清晨钓到星夜。

## 玩法

- 鼠标或方向键瞄准落点，按住空格（或鼠标）蓄力，松开抛竿；抛得越远、水越深，大鱼越多。
- 浮漂轻点是试探，冒出「!」的瞬间立刻按空格提竿，慢了鱼就叼走饵。
- 拉扯阶段按住空格收线；鱼发力时必须松开控制张力——张力爆表鱼线会断，太松又会脱钩。
- 12 种原创鱼、5 个稀有度（普通→传说），夜晚和雨天更容易遇见稀有鱼。
- 渔获日志记录每条鱼的重量与价值；湖边商店卖鱼换金币，升级鱼竿与鱼饵。
- 昼夜流转、天气变化、WebAudio 合成音效，全部单文件离线运行，无任何网络请求。

按键：空格/鼠标 抛竿·提竿·收线，B 日志/商店，M 静音，R 重开一天。

## 运行

直接用桌面浏览器打开 `game/index.html` 即可游玩（离线）。

参赛程序（Node 22.18+）：

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

它把 `game/` 与 `screenshots/` 复制到输出目录并写出 `dossier.json`。

## 结构

- `main.ts` — 参赛程序入口（Node 22）
- `vendor/makefun-game.ts` — make.fun kit 原样复制
- `game/index.html` — 游戏本体（单文件）
- `screenshots/` — 游戏真实渲染截图
- `LICENSE` — MIT

## English

Mistlake Fisher is an original offline fishing game: aim with the mouse, hold Space to charge and release to cast, strike the instant the bobber flashes "!", then reel in while easing off whenever the fish surges so the line tension stays in the green. Twelve original species across five rarities, a catch log that prices the day, a lakeside shop for rods and bait, a full day-night cycle, weather, and synthesized sound — all in one static file with no network requests. Open `game/index.html` in a desktop browser to play.
