# Folia × LIZI 形态搬运（21 个独立模组）

把 [LIZI / liziair](https://github.com/woshi32s/liziair) 的 21 个可视化形态搬成 Folia 的 Folium 歌词样式。每个形态是一个**独立模组**，可以单独启用、单独卸载。

原版形态的 HTML/JS 原样放在每个模组的 `stage.mjs` 里，`client.mjs` 用 `sandbox="allow-scripts"` 的 iframe 挂载它，再把 Folia 的歌词时钟、逐行歌词、音频频段和低音起拍通过原版的 `init / tick / beat / live` 消息喂进去。

| 形态 | 模组 | 背景 |
| --- | --- | --- |
| 001 粒子歌词 | `lizi-001-particles` | 去黑底（screen 叠加） |
| 002 星际歌词 | `lizi-002-starfield` | 去黑底 |
| 010 余烬 | `lizi-010-embers` | 去黑底 |
| 031 CSS 立方体 | `lizi-031-cube` | 去黑底 |
| 067 电蚀刻痕 | `lizi-067-etch` | 去黑底 |
| 083 霜花结晶 | `lizi-083-frost` | 去黑底 |
| 099 生物荧光 | `lizi-099-bioluma` | 去黑底 |
| 510 积木字墙 | `lizi-510-blockwall` | 去黑底 |
| 542 雷暴云砧 | `lizi-542-thunderhead` | 去黑底（整幅场景） |
| 552 烟雨江南 | `lizi-552-rainpavilion` | 去黑底（整幅场景） |
| 559 落日公路 | `lizi-559-highway` | 保留场景背景 |
| 561 波普网点 | `lizi-561-popart` | 去黑底（整幅场景） |
| 563 体素街机 | `lizi-563-arcade` | 保留场景背景 |
| 582 隧道远光 | `lizi-582-tunnel` | 去黑底（整幅场景） |
| 604 黑色电影 | `lizi-604-noir` | 去黑底（整幅场景） |
| 614 非欧传送门 | `lizi-614-portal` | 去黑底（整幅场景） |
| 617 水底教室 | `lizi-617-underwater` | 去黑底（整幅场景） |
| 621 末日高架 | `lizi-621-overpass` | 去黑底（整幅场景） |
| 628 纸页快闪（优化版） | `lizi-628-paperflash` | 自带纸张背景 |
| 629 运动路径 | `lizi-629-motionpath` | 去黑底 |
| 631 星轨跟拍 | `lizi-631-startrack` | 去黑底 |

预览图都是形态在 LIZI 里实际运行的截图（1280×720），直接取每个目录下的 `preview.jpg`。

## 安装

1. 把整个模组目录（`mod.json` 所在目录）拖进 Folia 的模组面板，或复制到用户模组目录：
   - Windows：`%APPDATA%\Folia\mods\`（或 `%APPDATA%\folia\mods\`）
2. 「设置 → 模组 → 重载」，逐个启用并在确认窗口确认。
3. 播放页 → 歌词样式 / 歌词动画 → 选对应形态名。

每个模组只有两个设置：不透明度、强调色（强调色会重新发一次 `init`）。

## 628 纸页快闪（优化版）

原版内部固定 1440×900、DPR 最高 2，每帧做虚化 / 运动模糊 / 胶片 / 颗粒，实测约 1fps。这个版本：

- DPR 固定 1、关闭虚化/运动模糊/颗粒、页数 5→2；
- 保留原版正文报纸排版，中心词只比正文大约 18%，四周保留正文；
- 背景正文每 1.8 秒随机更换约一半，中心词那一行不动；
- 1280×720 实测约 38fps。

## 许可

桥接代码以 **GNU Affero General Public License v3.0** 发布（各目录 `LICENSE`）。

> **上游授权**：LIZI 作者（woshi32s）已在 QQ 群（1132061192）明确同意：可以把 LIZI 形态做成 Folia 的插件/模组并在 GitHub 公开，**标注来源即可**；但**不要提交到 Folia 官方模组市场**。原版形态代码来自 https://github.com/woshi32s/liziair 。
>
> LIZI 仓库本身没有 LICENSE 文件（`package.json` 写的是 MIT，README 又写仅限个人学习/非营利）。本仓库按作者本次授权公开：每个模组保留来源与作者标注，不上架官方市场；桥接代码仍以 AGPL-3.0 发布。

Copyright (C) 2026 furry-maimai-fork。
