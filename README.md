# DED 9/10 远征监察官与掉落修复（evejs-ded910-expedition）

合并原 `mcr-ded910`（DED 9/10 监察官掉落与原生生成）与 `exp910-expedition`（9/10 远征客户端权威）为一个模组。

## 功能

- **9/10 远征（客户端权威）**：异常 → 9/10 远征三阶段（`exp:5244~5248`）、跨星系选点、Part2 升级、Fleet Outpost（28998 / 29020~29023）、P2 监察官（28863 / 28864）。
- **DED 9/10 原生生成补齐**：`ded910:2519/2575/2578/5209/5210` 五个原生站点的完整模板进入 `ded_rated` 候选与审核清单。
- **掉落表（zip 1.0.4）**：
  - 内嵌 `EVEJS远征监察官与掉落修复-Mod-1.0.4.zip` 中的 `npcLootTables`（`data/zipLootTables.json`）与显式监察官表绑定（`data/zipLootBindings.json`，86 个 profile）。
  - P2 28863 Hashi Keptzh / 28864 Uehiro Katsen、17749 The Antimatter Channeler 等死亡空间/远征监察官使用 zip 的 `loot_overseer_*` 显式掉落表（含 `guaranteedEntries` / `guaranteedGroups` / `chanceGroups`）。
- **9/10 远征与 9/10 死亡空间沿用原 9/10 远征模组掉落**：
  - 第二部 BC 监察官：`data/expeditionBcOverseerLoot.json`（22nd Tier OPE + 势力大型装 + 高级脑插）。
  - 第三部 Fleet Outpost：`data/expeditionOutpostLoot.json`（22nd Tier OPE + 势力模块 + BPC）。
  - 9/10 五站（`ded910:*`）监察官/哨戒炮通过 `expeditionOutpostLoot.json` 的 `profiles` 映射套用同势力 9/10 远征掉落。

## 加载方式

- 单入口 `loader.js` → `lib/patches.js`：注册注入总线钩子（远征模板/数据、DED 原生补齐、better-loot 上下文）与 6 个 sourceport 整文件载体（slot 10）。
- 所有改动只在内存中生效，不改写 `server/src` 与 `_local/gameStore` 磁盘文件。

## 依赖

- 运行环境沿用原两个模组的依赖：`better-loot`（数据覆盖/掉落上下文）、`mcr-overseer-respawn`（`overseerSpawnPolicy` 虚拟文件与配置）。
