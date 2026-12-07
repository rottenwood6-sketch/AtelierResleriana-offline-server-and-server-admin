# Atelier Resleriana (JP 2.16.0) 离线私服源码与服务端主数据归档

> 面向开发者与协议研究者的说明文档，涵盖 **《蕾斯莱莉娅娜的炼金工房（レスレリアーナのアトリエ JP, Build 2.16.0）》** 全主数据驱动可持久化离线私服源码包，以及配套的 `admin` 服务端主数据（263 张表）与官方公告/邮件归档包。

---

## 一、交付物清单与校验值

本套归档由两个独立 ZIP 组成（均已完成 `zipfile.testzip()` CRC 完整性校验与个人隐私脱敏）：

| 压缩包文件名 | 顶层目录 | 文件数 | 原始体积 | 压缩后体积 | SHA-256 |
|---|---|---:|---:|---:|---|
| `AtelierResleriana_Server_Source_20261207.zip` | `AtelierResleriana_Server_Source/` | 59 | 11.54 MB | 0.98 MB | `b91f54f5f7acdf303d0573332402c6043ded2d0e903021c8c4a41583b91f9d96` |
| `AtelierResleriana_Admin_20261207.zip` | `admin/` | 2,314 | 236.60 MB | 24.50 MB | `bb82c112bbe2eaf3b30bbb67093a70a30956e0becdbddf9dfdfe5c45468bf310` |

### 刻意排除项（源码包）

为保持源码包轻量与零隐私泄漏，`AtelierResleriana_Server_Source_20261207.zip` **不包含**：

- 游戏客户端本体（`AtelierResleriana/`，约 37.85 GB）
- 便携嵌入式运行时（`runtime/`：Python 3.12 + mitmproxy，约 255 MB）
- 外部静态数据目录（`shutdown_archive/`、`data/zh_master/`、`data/LocalLow_template/`）
- 浏览器面板缓存（`offline_client/data/panel/browser_profile/`，约 587 MB）、运行时覆盖缓存（`offline_client/data/`）与运行日志（`offline_client/logs/`）
- 个人存档（`state_100000000003*`）及 Python 字节码缓存（`__pycache__/`、`*.pyc`）

---

## 二、系统架构总览

服务端采用 **本地 MITM 代理 + 动态 Protobuf 编解码 + 领域服务分层 + 原子账本持久化** 架构，总计 **46 个 Python 模块、75,338 行源码**，覆盖 **150 个动态 API 路由** 与客户端 225 表 + 服务端 `admin` 263 表主数据闭环。

```mermaid
flowchart TB
    Client["JP 2.16.0 游戏客户端 (ForceProxy / Native Steam Mock)"]
    Proxy["本地代理网关 :8081 (mitmproxy + replay_jp.py / SignalR 离线兜底)"]
    Codec["动态协议层 (proto_codec.py + ar_crypto_decrypt.py)"]
    Gateway["API 网关与事务底座 (local_server / extended_handlers / tx_ledger / gateway_reliability)"]
    Services["13 个领域服务模块 (service_*.py)"]
    Battle["6 模块深度战斗引擎 (battle_*.py)"]
    Synth["原版调合引擎 (synthesis_engine.py)"]
    Support["时间 / 排行 / 编队 / 主数据覆写"]
    State["原子持久化与主数据读取 (state_manager.py -> state_uid.json)"]
    Panel["星海手账控制面板 (Loopback Flask: offline_launcher.pyw + web_panel)"]
    Master[("MasterData 双层数据源 (客户端 225 表 + admin 263 表)")]

    Client <--> Proxy
    Proxy <--> Codec
    Codec <--> Gateway
    Gateway --> Services
    Gateway --> Battle
    Gateway --> Synth
    Gateway --> Support
    Services & Battle & Synth & Support --> State
    Panel <-->|共享文件锁 / 账本 / 内部令牌| Gateway
    Panel <--> State
    Master -.只读加载.-> State
    Master -.只读加载.-> Proxy
```

### 核心设计特性

- **双经济模式切换**：支持 `strict`（官服严格校验：真实资源扣减、限购、上限溢出自动转邮件、前置/时间窗校验）与 `sandbox`（宽松沙盒体验）实时切换。
- **原子事务与幂等保障**：`tx_ledger.py` 提供事务回滚、资源账本记账与持有上限溢出转邮件机制；`gateway_reliability.py` 实现请求重放/幂等保护并随账号状态提交。
- **单机化内容引擎**：支持离线本地排行榜（伤害竞赛 / 传奇挑战）、本地全服协力进度与绝版配方解锁、历史卡池复刻、全量限时签到、离线兑换码核销以及 42 部入场/标题动画覆写。
- **零 `protobuf` 编译依赖**：`proto_codec.py` 为纯 Python 动态编解码器，直接读取 `api_schema_dump.json` 进行 Wire Format 序列化/反序列化。

---

## 三、服务器端源码结构与模块职责

`AtelierResleriana_Server_Source_20261207.zip` 解压后包含 `offline_client/`（57 个文件）与 `ar_tools/`（2 个文件）。

### 3.1 代理网关、协议层与核心底座

| 模块路径 | 行数 | 职责说明 |
|---|---:|---|
| `offline_client/replay_jp.py` | 1,103 | `mitmproxy` 插件入口，拦截游戏请求并路由至动态服务端、主数据分发与 SignalR/WebSocket 离线兜底 |
| `offline_client/run_mitmdump.py` | 7 | 便携 `mitmdump` Python 入口包装脚本（不依赖绝对路径可执行文件） |
| `offline_client/local_server.py` | 5,168 | 核心状态服务端主入口（登录态投影、基础路由分发、历史卡池/装备预设/收藏校验与错误脱敏快照） |
| `offline_client/extended_handlers.py` | 2,823 | 扩展有状态业务路由集，衔接各领域服务处理高阶接口请求 |
| `offline_client/proto_codec.py` | 796 | 纯 Python 动态 Protobuf 编解码器（读取 `api_schema_dump.json`） |
| `offline_client/tx_ledger.py` | 2,170 | 原子事务与资源账本底座、上限溢出自动转邮件、策略校验与受保护路径守护 |
| `offline_client/gateway_reliability.py` | 261 | 网关请求幂等与重放保护（与账号状态原子提交） |
| `offline_client/state_manager.py` | 1,519 | JSON 存档读写、原子持久化、全图鉴解锁与 `CachedMasterData.bin` + `admin_master_data` 双源懒加载器 |
| `offline_client/offline_time.py` | 1,377 | 离线时钟模式（`offset` / `static` / `live`）、体力/料理懒恢复与跨日刷新逻辑 |
| `offline_client/offline_content.py` | 403 | 单机化主数据时间窗覆写与 `CachedMasterData_1787730746/1787730747.bin` 重建 |
| `offline_client/local_ranking.py` | 1,860 | 本地离线活动排行、段位校验与幂等结算（伤害竞赛 / 传奇挑战） |
| `offline_client/ship_slot_validator.py` | 770 | 编队槽位上限校验与历史存档清洗器 |
| `offline_client/client_locale.py` | 238 | 本地语言偏好管理、简中客户端 Fail-Closed 校验与首次启动 `LocalLow` 模板初始化 |

### 3.2 深度战斗引擎（6 模块）

| 模块路径 | 行数 | 职责说明 |
|---|---:|---|
| `offline_client/battle_engine.py` | 6,332 | 服务端权威核心战斗状态机、伤害计算与全流程结算 |
| `offline_client/battle_advanced_modes.py` | 3,468 | 高阶战斗模式（自动战斗/多管血/教程战 `Mode=6`）、行动时间轴、追击链与指令校验 |
| `offline_client/battle_effects_vm.py` | 1,823 | MasterData 技能效果/Buff/Debuff 虚拟机与回合上下文状态追踪 |
| `offline_client/battle_reward_helpers.py` | 2,483 | 战斗通关奖励、积分计算与幂等掉落辅助模块 |
| `offline_client/battle_stats_formula.py` | 1,227 | 基于 MasterData 的角色/敌人面板构建、热路径查表与战斗数值公式 |
| `offline_client/battle_condition_scope.py` | 909 | 无副作用的 `character_condition_scope` 条件作用域求值器 |

### 3.3 调合引擎与 13 个领域服务模块

| 模块路径 | 行数 | 职责说明 |
|---|---:|---|
| `offline_client/synthesis_engine.py` | 1,743 | 原版规则炼金调合引擎（天赋色连携、特性继承、品质/等级计算） |
| `offline_client/service_expedition_exploration.py` | 3,930 | 远征轮换/特殊奖励、探索派遣（含空角色队列处理）与扫荡服务 |
| `offline_client/service_commerce.py` | 3,760 | 商店限购、碎片兑换、特惠礼包、成长包、转盘商店与模拟充值记账 |
| `offline_client/service_missions.py` | 3,298 | 事件驱动任务总线、范围聚合、计数奖励、引导任务与一括受取 |
| `offline_client/service_event_minigames.py` | 3,019 | 活动小游戏领域服务（含赠礼品质分档等规则） |
| `offline_client/service_synthesis_audit.py` | 2,771 | 调合边界审计、道具转换、特性升阶、防同槽校验与配方解锁 |
| `offline_client/service_event_bonuses.py` | 2,514 | 活动特效加成、往期活动复刻与倍率活动服务 |
| `offline_client/service_character_growth.py` | 2,313 | 角色升级、星盘/觉醒、突破、喂糖金币消耗与记忆强化 |
| `offline_client/service_story_street.py` | 2,265 | 主线/活动剧情、交流事件、角色剧情、序章跳过与城镇互动 |
| `offline_client/service_gacha.py` | 1,770 | 抽卡概率演算、阶梯池、心愿单（含 Proto3 零槽过滤）、重复转化与历史卡池模式 |
| `offline_client/service_account_retention.py` | 1,686 | 账号留存、限时签到、登录奖励与离线兑换码核销 |
| `offline_client/service_coop_emblem.py` | 1,514 | 本地全服协力多目标任务与徽章自动解锁/晋升 |
| `offline_client/service_atelier_life.py` | 1,455 | 体力与备用体力（1500 上限）、玛那、料理订单与炼金工房研究 |
| `offline_client/service_home_photo_mod.py` | 1,422 | 主页配置、角色主页槽位、拍照模式与 MOD 时间线 |

### 3.4 启动器、Web 控制面板与工具

| 模块路径 | 行数 | 职责说明 |
|---|---:|---|
| `offline_client/offline_launcher.pyw` | 2,123 | 图形启动器后端与环境体检（端口检测、便携 CA 证书自动检测引导、代理/游戏拉起） |
| `offline_client/offline_launcher.py` | 6 | `.pyw` 启动器的可导入兼容入口 |
| `offline_client/launcher_settings.json` | — | 启动器默认运行配置（经济模式、当前 UID、时钟模式、历史卡池与动画选项） |
| `offline_client/web_panel/panel_backend.py` | 1,126 | 星海手账本地 Flask 控制面板后端（仅监听 Loopback，零导入副作用） |
| `offline_client/web_panel/single_zh_master.py` | 1,126 | 简中展示主数据缓存生成与单表安全覆写校验器 |
| `offline_client/web_panel/recharge_helper.py` | 652 | 离线模拟充值/直购礼包目录构建、存档备份与重命名（复用服务端锁与账本） |
| `offline_client/web_panel/runtime_bridge.py` | 424 | 动画覆写与带内部令牌鉴权的 Loopback 代理控制桥 |
| `offline_client/web_panel/animation_catalog.py` | 332 | 只读标题动画与 42 部入场动画资产清点及单表 MasterMemory 覆写 |
| `offline_client/web_panel/native_master_codec.py` | 238 | 独立于服务端的 MasterMemory 展示层解码/翻译器 |
| `offline_client/web_panel/__init__.py` | 1 | `web_panel` 包初始化标记（导入零副作用） |
| `offline_client/web_panel/launcher_api.py` | 21 | 安全加载 `.pyw` API 而不触发 GUI 主循环 |
| `offline_client/web_panel/static/*`, `templates/*` | — | 面板前端资源（`app.js`、`style.css`、`index.html`） |
| `offline_client/native_steam_mock/launch_with_local_proxy.py` | 187 | 免 Steam 原生启动脚本（支持 `--check` 仅体检不启动） |
| `ar_tools/ar_crypto_decrypt.py` | 339 | 客户端/API 加密与序列化格式加解密参考实现 |
| `ar_tools/ar_safe_harvest.py` | 566 | 只读接口采集与数据结构辅助工具 |

---

## 四、`admin` 服务端主数据与官方公告归档

`AtelierResleriana_Admin_20261207.zip` 完整收录了日服终版（`1787730744__RjK13fBy4f67c4c`，2026-08-27 快照）的运营侧全量主数据及官方公告/邮件资料：

```text
admin/
├─ cdn/
│  └─ admin_master_data/
│     └─ 1787730744__RjK13fBy4f67c4c   # 1 个原始 ZIP（8.57 MB，未加密外层）
├─ master_data_json/
│  └─ latest/
│     ├─ server/                       # 263 张服务端主数据表（可读 JSON，135.72 MB）
│     ├─ meta/                         # 263 个表结构元信息（可读 JSON，60.73 MB）
│     └─ schedule.yml                  # 明文活动排期 YAML（63 KB）
├─ official_mails_and_notices/
│  ├─ info_resleriana_news_html/       # 1,761 个 HTML（1,760 篇官方公告 + index.html，20.88 MB）
│  ├─ info_resleriana_help_html/       # 14 个 HTML（13 篇官方帮助 + index.html，0.26 MB）
│  ├─ official_mails_and_rewards_master.json
│  ├─ official_mail_and_gift_notices.json
│  ├─ official_news_articles.json
│  ├─ official_help_articles.json
│  ├─ historical_era_timeline.json
│  └─ README.md                        # 官方邮件协议、51 条邮件模板与 164 个历史活动时间轴说明
├─ _tools/
│  ├─ enumerate_cdn.py                 # CDN 列表探测脚本
│  ├─ analyze_listing.py               # 清单统计脚本
│  ├─ mirror_cdn.py                    # 历史全桶镜像脚本（因 CDN 边缘分页失效仅作留档）
│  └─ mirror_admin_master.py           # admin_master_data 镜像脚本
└─ 交接报告.md                          # CDN 逆向实测记录与三层编码结构说明
```

### 4.1 `admin_master_data` 三层解码链路

```text
admin_master_data/{snapshot} (ZIP)
  └─ server/<table_name>  (gzip 压缩的 MessagePack)
  └─ meta/<table_name>    (gzip 压缩的 MessagePack)
  └─ schedule.yml         (明文 YAML)
```

Python 解码示例：

```python
import gzip, json, zipfile, msgpack

with zipfile.ZipFile("admin/cdn/admin_master_data/1787730744__RjK13fBy4f67c4c") as zf:
    raw_msgpack = gzip.decompress(zf.read("server/gacha_rate"))
    rows = msgpack.unpackb(raw_msgpack, raw=False, strict_map_key=False)
    print(f"gacha_rate rows: {len(rows)}")
```

### 4.2 将 `admin` 主数据挂载到离线服务端

`offline_client/state_manager.py` 默认按相对路径查找服务端主数据 Overlay：

```text
<PROJECT_ROOT>/shutdown_archive/master_data/admin_1787730744__RjK13fBy4f67c4c.zip
```

`admin/cdn/admin_master_data/1787730744__RjK13fBy4f67c4c` 与该文件 **逐字节一致**（SHA-256: `665c59a361aa2c005e72a074e53b9140a45e00d41fb36a63f359444ab4252990`），直接复制并重命名至上述路径即可为服务端启用全部 263 张服务端表的权威校验（如 `gacha_rate`、`battle`、`enemy_ai*`、`drop_reward_set`、`shop_product`、`login_bonus_day` 等）。

---

## 五、开发环境、依赖与运行指引

### 5.1 Python 环境与第三方依赖

- **推荐版本**：Python **3.12**（实测基线：`3.12.14`，Windows x64）
- **第三方包安装**（经全量 46 个模块 AST 扫描确认）：

```bash
pip install mitmproxy pycryptodome msgpack lz4 flask
```

> 说明：`werkzeug` 会随 `flask` 自动安装；Protobuf 编解码由 `proto_codec.py` 纯 Python 实现，无需安装 `protobuf`。

### 5.2 运行所需外部数据目录约定

由于源码包刻意剥离了二进制资产，若需完整拉起本地服务端并对接客户端，请在项目根目录 `<PROJECT_ROOT>` 补齐以下只读数据目录：

```text
<PROJECT_ROOT>/
├─ offline_client/                                       # 来自本源码包
├─ ar_tools/                                             # 来自本源码包
├─ shutdown_archive/
│  ├─ api_schema_dump.json                               # [必需] 全量 Protobuf 协议定义
│  ├─ account/jp_comma/CachedMasterData.bin              # [必需] 客户端 225 表基础主数据（或读取本机 LocalLow）
│  ├─ master_data/admin_1787730744__RjK13fBy4f67c4c.zip  # [推荐] 直接复制自 admin 包中同名快照
│  ├─ capture/                                           # [可选] 抓包原始响应回退数据
│  ├─ catalogs/                                          # [可选] Addressables catalog 与 bundle_index.csv
│  └─ historical_gacha_salvage/merged/                   # [可选] 历史卡池抢救合并资产与 1787730745 主数据
└─ data/
   ├─ LocalLow_template/                                 # [可选] 新机自动初始化 SaveData/UserConfigData 模板
   └─ zh_master/                                         # [可选] 简中本地化单端主数据发布产物
```

### 5.3 启动方式

1. **命令行直接启动 `:8081` 离线代理服务端**：
   ```powershell
   python offline_client/run_mitmdump.py -s offline_client/replay_jp.py -p 8081 --set connection_strategy=lazy
   ```
   或直接使用已安装的 `mitmdump`：
   ```powershell
   mitmdump -s offline_client/replay_jp.py -p 8081 --set connection_strategy=lazy
   ```
2. **启动图形面板 / 星海手账控制中心**：
   ```powershell
   pythonw offline_client/offline_launcher.pyw
   ```
3. **免 Steam 启动环境检查（只读）**：
   ```powershell
   python offline_client/native_steam_mock/launch_with_local_proxy.py --check
   ```

### 5.4 常用配置与环境变量

`offline_client/launcher_settings.json` 控制默认运行行为（如 `economy_mode: "strict" | "sandbox"`、`active_uid`、`time_mode`、`gacha_mode`、`title_animation`、`login_cutscene_*`）。此外服务端支持以下环境变量覆盖：

| 环境变量 | 作用模块 | 说明 |
|---|---|---|
| `AR_TIME_MODE` | `replay_jp.py` | 时钟模式：`offset` / `static` / `live` |
| `AR_SERVER_TIMESTAMP` | `replay_jp.py` | 固定服务端时间戳（调试特定活动时间窗用） |
| `AR_GACHA_LIST_MODE` | `local_server.py` | 卡池展示模式（如 `historical` / `all` / `salvaged_only`） |
| `AR_HISTORICAL_GACHA` | `replay_jp.py` | 是否启用历史抢救卡池合并主数据 |
| `AR_STRICT_AUDIT_ONLY` | `local_server.py` | 开启严格模式影子审计（记录误拦截而不强制阻断） |
| `AR_ENABLE_BATTLE_DEBUG` | `battle_advanced_modes.py` | 是否放行非教程关卡的战斗调试指令 |
| `AR_USE_STATE_JSON` | `replay_jp.py` | 指定或切换状态 JSON 路径 |
| `AR_PROTO_STRICT_UNKNOWN_KEYS` | `proto_codec.py` | 严格校验未定义 Protobuf 字段名（开发调试用） |
| `AR_PROTO_LOG_UNKNOWN_KEYS` | `proto_codec.py` | 记录编码时出现的未知字段名 |
| `AR_PRUNE_EXPIRED_MAILS` | `extended_handlers.py` / `offline_time.py` | 是否自动清理过期邮件 |
| `AR_SKIP_CERT_INSTALL` | `offline_launcher.pyw` | 跳过首次启动时的 Windows 根证书导入检测 |

---

## 六、内置双账号存档

源码包 `offline_client/` 中保留了两份已脱敏的内置演示存档（均不含任何真实玩家令牌）：

| UID | 定位 | 初始规模（实测） | 配套分表文件 |
|---|---|---|---|
| `100000000001` | 默认新手起步号 | 12 角色 / 10 记忆 / 2 配方 / 21 道具 | `_gacha.json`、`_mails.json`、`_shops.json` |
| `100000000002` | 全图鉴体验号 | 206 角色 / 282 记忆 / 876 配方 / 63 道具 | `_gacha.json`、`_login_bonus.json`、`_mails.json`、`_shops.json` |

> **开发与测试建议**：运行自动化测试或调试脚本时，务必在 `tempfile.TemporaryDirectory()` 临时副本中操作存档，避免直接污染 `state_100000000001.json` 与 `state_100000000002.json`。

---

## 七、近期核心修复记录（截至 2026-12-07）

源码包已包含截至 **2026-12-07** 的最新实机逆向校零与稳定性修复：

- **战斗系统**：
  - 对齐 JP 2.16.0 客户端实码修复敌方有限多管血（`hp_loop_type == 2`）与无限循环血条（`hp_loop_type == 3`）溢出结转与大伤害安全循环。
  - 修复追击（`additional_attack`）无限自循环、闪避未消耗受击型回避 Buff（如永久无敌闪避）、极端减速/控场 64 步死锁及自动战斗（`Mode=5`）重复预览性能劣化。
  - 严格模式白名单放行序章 4 场教程战的 `BattleAttackMode = 6`（道具槽蓄满），并优化 `battle_stats_formula.py` 整数键热路径查表性能。
- **业务与严格模式校零**：
  - 修复 `/expedition/start` 在官服严格模式下允许先选探索目的地或清空角色（`CharacterIds=[]`）的问题。
  - 修复历史卡池模式时间窗放行、心愿单 Proto3 零占位槽过滤、任务一括受取（`BulkReceive=True`）混入过期/未达标条目整批回滚、装备预设清空名称、收藏角色传 `0` 及常规主页 `SelectedCharaHomeSlotId=0` 的严格模式误拦截。
  - 新增 `replay_errors.log` 脱敏请求体快照（`req_snapshot`）与 `AR_STRICT_AUDIT_ONLY` 影子审计开关，以及便携 `mitmproxy` 根证书自动检测引导。

---

## 八、注意事项与免责声明

1. **研究与保存用途**：本源码与 `admin` 主数据归档仅用于个人技术研究、游戏停服保存性归档与协议学习，**严禁用于任何商业用途、公开盈利私服或破坏官方正常运营的行为**。
2. **版权归属**：《Atelier Resleriana（レスレリアーナのアトリエ）》的游戏名称、美术资产、剧情文本与原始数据结构版权归原权利人（KOEI TECMO GAMES / Akatsuki Games 等）所有；本归档不包含商业游戏客户端本体与音视频资产。
3. **运营数据提醒**：`admin_master_data` 属于官方运营侧配置快照（含历史/未上线活动排期与数值表），请勿随意二次公开发布。
4. **隐私卫生**：二次开发或提交至版本库前，请确保 `.gitignore` 屏蔽 `state_*.json`（个人存档）、`offline_client/data/`、`offline_client/logs/` 及任何真实抓包凭据（`userprofile.raw.bin`、`userprofile_headers.json`、`UserConfigData.bin`）。
