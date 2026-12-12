# M&B Five Dinesties Ten Kingdoms enhanced project

Mount & Blade: Warband — 五代十国增强项目 / Five Dynasties and Ten Kingdoms enhancement patch.

**Current version: V0.51**

本项目为现有五代十国模组的非独立增强补丁，需要先安装原模组。仅包含补丁使用的编译 TXT 文件、汉化 CSV 和说明，不包含完整游戏或完整原模组资源，也不包含 Module System Python 源码。

## Features / 功能

- 14 国君主开局及角色创建修复。
- 城市、城堡、村庄改名：玩家直属领地或玩家作为君主时的本国领地。
- 禁用军事同盟、防御协定及盟友自动参战；保留每日外交判定。
- 移除领地交换的核心领地与繁荣度限制。
- 修复吴国 16 个兵种的阵营归属。
- 宫殿内尝试将玩家部署到内阁大臣附近。
- 调整五个村庄的开局行政隶属，使其未分封。
- 润色君主开局汉化。

| 村庄 | 所属城池 | 初始领主 |
| --- | --- | --- |
| 浮梁 | 洪州 | 无 |
| 合肥 | 金陵府 | 无 |
| 狼山 | 江都府 | 无 |
| 寿春（原汝阴） | 金陵府 | 无 |
| 盱眙（原宿迁） | 江都府 | 无 |

## Installation / 安装

1. 退出游戏，备份原模组及存档。
2. 将 `patch/` 中的游戏 TXT 与 `languages/` 目录覆盖到五代十国模组根目录，保留目录结构。
3. 重新开档，以应用开局领地设定。

详见 [安装说明](patch/安装说明.txt) 和 [静态验证记录](patch/static_validation.json)。此前的静态检查已通过；尚未进行游戏内完整测试。覆盖前请保留自行修改的文件。

## Version history / 版本记录

见 [CHANGELOG.md](CHANGELOG.md)。

## Credits and distribution / 致谢与分发

基于原五代十国模组，部分功能参考 The Rise and Fall of Empires。原模组及其素材的权利归相应权利人所有。尚未核实第三方文件的公开再分发许可；公开发布前请确认授权。本仓库未对第三方内容附加新的许可。
