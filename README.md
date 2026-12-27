# DepraviA-SARIEL-2.5B-CT
Cheat Engine table for DepraviA-SARIEL 2.5B (CT): HP lock, double attack, hit counter freeze, stamp/equipment cap unlock. | 适用于 DepraviA-SARIEL 2.5B 的 CE 修改表：锁血、双倍攻击、锁定被击数、解锁印章装备上限。
# DepraviA-SARIEL 2.5B CT

Cheat Engine table for **DepraviA-SARIEL 2.5B**.  
适用于 **DepraviA-SARIEL 2.5B** 的 Cheat Engine 修改表。

## Features / 功能

- **HP & Score Lock** / HP 锁定与分数锁定
- **Current HP (HP=1)**&#8203; / HP 当前值（HP=1）
- **Current Attack Power** / 当前攻击力
- **Permanent Double Attack** (Hook `DepraviA-SARIEL.exe+4A5D`) / 常驻双倍攻击力（Hook `DepraviA-SARIEL.exe+4A5D`）
- **Permanent HP=1 State** (Disguise HP=1 check, Hook `+421AC`) / 常驻 HP=1 状态（伪装 HP=1 判断，Hook `+421AC`）
- **Freeze Hit Counter** / 锁定被击数
- **Unlock Stamp Equipment Cap** (Default: 8) / 解锁印章装备上限（默认 8）
- **Per-Stage Hit Counters** / 各关卡被击数：2F Right (二层右)、2F Left Side (二层左侧)、Upper-Left Cooking Factory (左上烹饪工厂)、Lower-Right Ice Pit (右下冰培)、Lower Left (左下)、Upper-Right Control Factory (右上控制工厂)、2F Central Punishment Factory (二层中惩罚工厂)

## Usage / 使用方法

1. Launch **DepraviA-SARIEL 2.5B** first.  
   先启动游戏 **DepraviA-SARIEL 2.5B**。
2. Open Cheat Engine and attach it to `DepraviA-SARIEL.exe`.  
   打开 Cheat Engine，附加到进程 `DepraviA-SARIEL.exe`。
3. Load the `.CT` file from this repository and tick the scripts you need.  
   载入本仓库中的 `.CT` 文件，勾选需要的脚本。

## Notes / 注意事项

- Only works with version **2.5B**; Hook offsets (`+4A5D`, `+421AC`) will break on other versions.  
  仅适用于 **2.5B** 版本，Hook 偏移（`+4A5D`、`+421AC`）在其他版本会失效。
- Intended for offline single-player use only. Back up your save files first.  
  仅建议离线单机、个人存档使用，使用前请备份存档。
- Scripts require Cheat Engine to allow Lua / Auto Assembler execution.  
  脚本功能需要 Cheat Engine 允许运行 Lua / Auto Assembler 脚本。
