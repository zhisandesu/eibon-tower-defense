<div align="center">
  <img src="docs/images/game-icon.png" width="144" alt="异象大战伊波恩游戏图标" />
  <h1>异象大战伊波恩</h1>
  <p><strong>v7.4 · 今天，也要守住这条街。</strong></p>
  <p>《异环》非官方同人塔防游戏</p>
  <p><a href="#下载与安装">下载与安装</a> · <a href="#游戏截图">游戏截图</a> · <a href="CHANGELOG.md">更新记录</a></p>
</div>

挑十位同事，守住伊波恩门前的五条路。同一格能叠三层火力，可一旦断票钳盯上了前排，盾再厚也挡不住。趁它还没合钳，撤人，或者让白藏打断它。

**25 位角色 · 34 个主线关卡 · 14 位主线首领 + 残虹独立挑战 · 离线游玩**

## 下载与安装

| 平台 | 下载 | 使用方式 |
| --- | --- | --- |
| Windows 64 位 | [安装版 EXE · 7.4](https://github.com/zhisandesu/eibon-tower-defense/releases/download/v7.4.0/Eibon-Tower-Defense-7.4.0-Windows-Setup.exe) | 按向导安装，可能升级已有程序 |
| Windows 64 位 | [免安装 ZIP · 7.4](https://github.com/zhisandesu/eibon-tower-defense/releases/download/v7.4.0/Eibon-Tower-Defense-7.4.0-Windows-x64.zip) | 完整解压到新目录，运行「异象大战伊波恩.exe」 |
| Android 9 及以上 | [安卓 APK · 3.0.1 安装修复版](https://github.com/zhisandesu/eibon-tower-defense/releases/download/v3.0.0/Eibon-Tower-Defense-3.0.1-Android.apk) | 安装后横屏游玩，支持触屏拖放 |
| Wallpaper Engine | [壁纸项目 ZIP](https://github.com/zhisandesu/eibon-tower-defense/releases/download/v3.0.0/Eibon-Tower-Defense-3.0.0-WallpaperEngine.zip) | 完整解压，在壁纸编辑器导入 index.html，开启鼠标交互 |

[7.4 发布说明](https://github.com/zhisandesu/eibon-tower-defense/releases/tag/v7.4.0) · [SHA-256 校验值](https://github.com/zhisandesu/eibon-tower-defense/releases/download/v7.4.0/SHA256SUMS.txt) · [3.0 旧版下载](https://github.com/zhisandesu/eibon-tower-defense/releases/tag/v3.0.0)。本次更新 Windows 版，安卓和壁纸版的游戏内容仍为 3.0。

离线包内置画面、音乐和动画。Windows 版未签名。想保留旧版程序，建议把免安装版解压到不同文件夹。新版本会尝试沿用本机旧版记录，进度单独保存。主线重排后，通关数可能变化。各平台之间不自动同步存档。

安卓 3.0.1 修复了旧 APK 在 Android 11 及以上的安装问题。需要 Android 9 及以上，系统 WebView 内核须为 Chromium 80 或更新版本。已在 Android 11 模拟器测试，尚未做真机测试。

## 可以怎么玩

- **主线冒险**　边守街边招募队员。「推荐编队」会按本关敌人选人。
- **无尽加班**　越往后越难，碰上两位首领一起出手，记得给前排留点补位的钱。
- **随机传送**　看这一轮送来谁，临场调整阵容。
- **自由试验**　全员可选。想练抢拍，选「音霸魔王 · 直接交锋」。想练躲刀，选「残虹 · 直接交锋」。

拖动角色卡上场，或先点卡、再点格子。数字 1 至 0 选卡，方向键选格，回车确认。C 收方斯，R 切换撤回，空格暂停，Windows 下按 F11 切换全屏。

## 7.4 这次更新

- 重做了六只精英的动作。巨柜落锤时双爪握紧锤柄，断票钳的两片钳刃绕着铆钉合拢。按 L 打开「招式演示」，选「异象」就能逐只看。
- 13 位首领的 16 招范围攻击换了演出。看地上的预警就知道哪些格子要挨打，命中时每格都有反馈。
- 部分负面状态延长了 10%，单次最多增加 0.4 秒。处决倒计时仍是 3.4 秒，撤走被点名的队员，或在他前面同一路补一个人就能救下他。
- Windows 包里附了「精英动作台.html」。用浏览器打开，能单独查看动作、骨骼和分件。

## 游戏截图

**主菜单**

![7.4 主菜单，主线冒险、无尽加班、随机传送和自由试验](docs/images/v74/menu.jpg)

**战前编队与角色说明**

![自由试验，选择残虹直接交锋，查看安魂曲的技能与本次编队](docs/images/v74/roster.jpg)

**音霸魔王 · 双声道**

![音霸魔王在街道右侧放出双声道音浪](docs/images/v74/stereo.png)

## 壁纸版说明

[Steam 创意工坊作品](https://steamcommunity.com/sharedfiles/filedetails/?id=3811312531) 已同步更新到 3.0，可直接订阅或更新已有订阅。GitHub 的 ZIP 是完整、可导入的 3.0 壁纸项目。更新自己已有的工坊作品时，请保留原项目的工坊编号，在 Wallpaper Engine 编辑器中提交更新。GitHub 发布和 Steam 工坊发布各自独立。

## 开发与构建

公开仓库中的 [BUILD.md](BUILD.md) 和 runtime-manifest.json 对应 3.0 系列。

## 作品说明

本作是非官方、非商业同人创作，与《异环》官方无关联。角色与原作相关素材的权利属于相应权利人。部分视觉素材使用 AI 辅助制作。字体及运行框架的许可随文件保留，详见 [NOTICE.md](NOTICE.md)。
