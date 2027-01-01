# 猎人图鉴一键补齐 · HunterJournalFill v1.3.1

给《空洞骑士》用的 Modding API 插件：**解开存档后自动把猎人图鉴补齐**，不用再一只一只去找、去杀。
适合「不想为了全收集到处翻图鉴」的玩家。装好、读档、进游戏，就完事了。

---

## 一、它会做什么

| 项目 | 效果 |
| --- | --- |
| 图鉴条目 | 图鉴里的 **163** 个条目全部置为已发现，`kills*` 归零（显示为「已发现」而不是被打过 N 次）。存档里另外 8 个跟图鉴无关的 `killed*` 标记（测试假人、神居封印/面具/虚空雕像、猎人印记）**不会被碰** |
| 图鉴完成度 | 重算 `journalEntriesCompleted / journalEntriesTotal / journalNotesCompleted` |
| 图鉴页可见性 | 置 `fillJournal = true`，即使某些条目数据缺失也会显示 |
| 猎人日志道具 | 置 `hasJournal = true`，没有猎人日志的档也能打开图鉴页 |
| 自动存盘 | 补齐后立刻写盘，不需要手动存 |

默认模式 `full`（真补齐，会重算完成度）；可切 `cosmetic`（只解锁界面，完成度与成就都不动）。

## 二、安装前必须有的东西

1. **正版《空洞骑士》1.5.x**（本 Mod 在 **1.5.78.11833** 上开发与实测；1.4 及更早不支持）。
2. **Hollow Knight Modding API** —— 这是所有 HK Mod 的运行基础，没装它本 Mod 不会加载。
   - 下载：<https://github.com/hk-modding/api/releases> 选与你游戏版本一致的 `ModdingApi` 压缩包；
   - 装法见其发布页说明（把 `Assembly-CSharp.dll` 等文件装进 `hollow_knight_Data\Managed\`），装完启动一次游戏应能看到 Mod 列表。
   - 判断装没装：`hollow_knight_Data\Managed\Mods\` 目录存在，且游戏里按 F1（DebugMod 之类的 Mod 才有）或看 `ModLog.txt` 里有 API 版本行。

> 本 Mod **不会**修改游戏本体任何文件，只往 `Mods` 目录里加一个文件夹，卸载即恢复原样。

## 三、安装（两种方式，选一种）

### 方式 A：手动拖（推荐，最直观）

1. 找到游戏目录下的 Mods 文件夹：
   `Steam\steamapps\common\Hollow Knight\hollow_knight_Data\Managed\Mods\`
2. 把本压缩包里的 **`HunterJournalFill` 整个文件夹**拖进上面这个 `Mods` 目录。
3. 最终结构必须是：
   ```
   Managed\Mods\HunterJournalFill\HunterJournalFill.dll
   ```
   （不要变成 `Mods\HunterJournalFill\HunterJournalFill\...`，多套一层就读不到）
4. 启动游戏。

### 方式 B：双击脚本

- 双击 `install.cmd`（自动找 Steam 安装位置；找不到就按提示用命令行传游戏路径）。
- 卸载：双击 `uninstall.cmd`。

## 四、验证装上了

读档进游戏后看日志 `%USERPROFILE%\AppData\LocalLow\Team Cherry\Hollow Knight\ModLog.txt`，应有：

```
[API] - HunterJournalFill : 1.3.1
[HunterJournalFill] - v1.3.1 ready: 163 journal entries found in PlayerData; ApplyKey=F8 RestoreKey=F9 Mode=full FillOnLoad=True
[HunterJournalFill] - FillOnLoad is on, will apply full fill to save slot 1 once gameplay starts
[HunterJournalFill] - Journal fill applied: mode=full entriesTouched=163 completed=164/164 notes=164 hasJournal=True
[HunterJournalFill] - Save game requested after fill
```

打开背包（默认 Z）→ 按 `]` 翻到「日志」页，右下角计数应满。

## 五、它什么时候动你的存档

- **第一次**读入某个存档 → 自动补齐并立刻存盘（`FillOnLoad = true` 默认开）。
- 同一个存档**再次**读入 → 检测到已经补齐，直接跳过，不再改档。
- **回滚过的存档不会被自动补齐盖回去**：按了回滚热键之后，备份文件里会记一个 `"restored": true`，下次读这个档时自动补齐会主动跳过（日志写 `auto-fill skipped`）。想再补就按一次补齐热键，标记会清掉。
- 想手动：游戏里按 `F8` 强制补齐一次。

### 补之前会自动备份

第一次对某个存档动手前，会在 Mod 目录写一份：
`Managed\Mods\HunterJournalFill\JournalFill.backup.slot<存档号>.json`
里面有该存档补齐前的全部 `killed/kills/newData/fillJournal/hasJournal/完成度`。**这份备份永不覆盖**，是回滚的唯一依据，别删。

### 回滚

- 游戏里按 `F9` → 从上面那份备份把字段写回去（当场生效，再存盘即恢复）。
- 想彻底不要了：删掉 `Managed\Mods\HunterJournalFill` 整个文件夹，游戏本体无改动。

## 六、设置：直接进游戏里改（不用碰文件）

**主菜单 → 选项 → MODS → `HunterJournalFill`**（游戏进行中从「暂停 → 选项 → MODS」也能进），进去就是这个 Mod 的设置页。用左右方向键改，按返回键回到上一页，改完**立刻生效并自动存盘**，下次进游戏沿用。

| 菜单项 | 可选 | 说明 |
| --- | --- | --- |
| 补齐模式 | 完整补齐（会补发成就）／ 仅解锁图鉴（不碰成就） | **这就是「不触发成就」的开关**。完整补齐会重算完成度并补发图鉴/首领成就；仅解锁只让条目可见 |
| 读档后自动补齐 | 开／关 | 关掉后只有按热键才补 |
| 补齐热键 | F5–F12、Insert、Home、Delete、End、PageUp、PageDown | 游戏里按一下立刻补齐。如果选的键正好是当前的回滚热键，两个热键会**自动对调**，不会出现两个功能抢同一个键 |
| 回滚热键 | 同上 | 把当前存档的图鉴还原到第一次补齐之前；回滚会被记住，下次读档不再自动补齐 |
| 补齐后立即存档 | 开／关 | 关掉后补完不自动写盘 |
| 条目全部标成新的 | 关／开 | 开启会出一堆「新」标记 |
| 顺带给猎人日志 | 开／关 | 补齐时同时给你猎人日志道具 |

### 也可以改 JSON 文件

配置存放在 `Managed\Mods\HunterJournalFill\JournalFill.GlobalSettings.json`，和菜单是同一份数据（改文件需退出游戏后改，重启生效）：

```json
{
  "Mode": "full",
  "ApplyKey": "F8",
  "RestoreKey": "F9",
  "FillOnLoad": true,
  "MarkEntriesAsNew": false,
  "AutoSaveAfterApply": true,
  "UnlockJournalItem": true
}
```

`Mode`：`full` = 真补齐（会补成就）／`cosmetic` = 只解锁界面（不碰完成度与成就）。

### 补的是哪一份存档？

**只补你当前打开的那一份存档**，不是全部。每个存档各自独立：
- 每个存档有独立的备份 `JournalFill.backup.slot<存档号>.json`；
- 在菜单里改设置是全局的（对所有存档生效），但「补齐/回滚」这个动作只作用在你正在玩的那个档；
- 想补别的档，就换那个档读进去（开着自动补齐的话进去自己就补了）。


## 七、必须知道的副作用

1. **会补发成就。** `full` 模式下游戏下次检查成就时，图鉴达成会发 `HUNTER_1`（图鉴完成），以及被你置为「已杀」的 Boss 对应成就（如 `BROKEN_VESSEL`、`MANTIS_LORDS`、`COLLECTOR`、`GREY_PRINCE`、`GRIMM` 等）。`HUNTER_2`（猎人印记）**不会**被触发——它看的是 `killedHunterMark`，那不是图鉴条目，本 Mod 不动它。
   **如果你在意「成就必须是亲手打的」——用 `cosmetic` 模式，或者别用这个 Mod。**
2. `cosmetic` 模式不改完成度、不发成就，但图鉴里条目会显示为「已发现」，只是完成度计数不变。
3. 补齐后图鉴里条目描述文本照旧（只是解锁可见），不会凭空生成你没见过的文字。

## 八、已知限制

- 只在 **1.5.78.11833** 上实测；同属 1.5.x 的其他版本理论可用但未验证，跨大版本（1.4）不保证。
- 与其它 Mod 的兼容：只用 Modding API 的公开钩子（`ModHooks.SavegameLoadHook` 等），不改游戏本体；已知与 DebugMod / Benchwarp / Satchel / CustomKnight / EnemyHPBar / InfiniteNotches 同时装载正常。
- 「再次读档自动跳过」这条逻辑已实现，但只做过单次读档验证，没做过长时间反复读档压力测试。
- 设置页入口：**主菜单 → 选项 → MODS → HunterJournalFill**，**游戏进行中也可以**（暂停 → 选项 → MODS → HunterJournalFill），改完立即生效，不需要重启游戏。（只有手动改 JSON 文件时，才需要重开游戏让文件被重新读取。）
- 菜单里左右键到末尾不会循环，到头了要按反方向键。
- 热键对调之后，另一行显示的键名可能还是旧值（菜单不会立即刷新那一行），退出菜单再进来就对了；实际生效的键以 `JournalFill.GlobalSettings.json` 和日志 `Menu: ...` 为准。
- 「回滚会被记住」依赖备份文件里的 `restored` 标记：手动删掉 `JournalFill.backup.slotN.json` 就等于忘掉这次回滚，下次读档会重新自动补齐。
- 存档备份是 Mod 自己的 JSON，不是游戏 `.dat` 的副本；要更保险可自己先复制一份 `%USERPROFILE%\AppData\LocalLow\Team Cherry\Hollow Knight\userN.dat`。

## 九、文件清单

压缩包里有这些（`HunterJournalFill\` 文件夹拖进 Mods 即可）：

```
HunterJournalFill\
  HunterJournalFill.dll        <- 唯一必需的运行文件（19968 字节）
README.md                      <- 本文件
CHANGELOG.md                   <- 版本改动
LICENSE                        <- MIT
mod.json                       <- 元信息（版本 / 适配 / 改动清单）
install.ps1  install.cmd       <- 一键安装（自动找游戏目录）
uninstall.ps1  uninstall.cmd   <- 一键卸载
```

装好之后，`Mods\HunterJournalFill\` 里还会自动多出两个文件：

```
  JournalFill.GlobalSettings.json  <- 首次启动自动生成（你的设置）
  JournalFill.backup.slotN.json    <- 第一次补齐时自动生成（回滚用）
```

## 十、来源与许可

- 构建：2027-01-02　·　适配 Modding API 1.5.78.11833-77　·　维护：HunterJournalFill 项目
- 本 Mod 只包含自己写的代码，**不含任何游戏本体资源**，不绕过任何正版校验，纯单人本地改动。
- 转载/修改随意，出问题自负；出 bug 请附 `ModLog.txt`。