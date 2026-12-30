# 关系画像手账 (RelationPortrait)

融合好感度系统、关系等级、用户画像与选择性拒答的一体化 AstrBot 插件。

## 功能模块

### 1. 好感度 + 关系网
- AI 在回复末尾输出 `[Favour: 数值, Attitude: 印象, Relationship: 关系名]` 标签，插件自动解析、限幅、入库，并清理标签不让用户看到
- **管理员/普通用户好感度区间分开配置**（`admin_ids` 中的QQ号走管理员区间，通常上限更高）
- **关系等级表可自定义增删**，每级绑定建议好感度区间；可标记 `仅管理员可设`（默认仅"伴侣"如此），普通用户即使好感度达标，AI也无法把其设为该关系，必须管理员手动操作
- 关系不限制唯一性，可同时有多个"伴侣"
- 支持自由标签（如"小天使"），与正式关系等级并存

### 2. 用户画像 + 记忆
- 字段制：`profile_allowed_fields` 配置允许记录的字段名（昵称/生日/职业/喜好...），AI 通过 `[Profile: 字段=值]` 标签记录，`[ProfileDelete: 字段]` 删除
- **备注字段**特殊处理：追加模式，自动保留最近 N 条（`profile_max_notes_count`），超出自动挤掉最旧的——这就是"记忆条目"机制
- 提示词完全可在 WUI 编辑

### 3. 选择性拒答
- 好感度极低 + 对方消息冒犯时，AI 可输出 `[NoReply: true]`，插件检测后清空回复、`stop_event()`，对方收不到任何消息
- **管理员永不触发**（双重保险：提示词层 + 代码层强制跳过）
- 冷却保护：同一用户在冷却时间内最多被拒答 N 次，超出强制改为正常回复，避免连续静默卡死
- 可配置是否允许群聊触发（默认仅私聊）
- 所有拒答记录可在 WUI「拒答记录」Tab 查看（含完整原话），支持单条/全部清除

### 4. WebUI
四个 Tab：用户详情 / 好感度列表 / 关系等级配置 / 拒答记录。4套配色（草莓奶昔/薰衣草云朵/雾蓝夜语/黑白极简），桌面侧栏+移动底部Tab。

## 用户指令

| 指令 | 说明 |
|------|------|
| `我的状态` | 查看自己的好感度/关系/印象 |
| `我的画像` | 查看自己的画像 |
| `删除画像 <字段/编号>` | 删除指定字段或备注条目 |
| `清空画像` | 清空自己全部画像数据 |

## 管理员指令

| 指令 | 说明 |
|------|------|
| `设置好感 <QQ号> <数值>` | 设置好感度 |
| `设置印象 <QQ号> <文本>` | 设置AI对该用户的印象 |
| `设置关系 <QQ号> <关系名>` | 设置关系等级（任何等级，不受admin_only限制） |
| `设置画像 <QQ号> <字段> <值>` | 设置该用户的画像字段 |
| `查询状态 <QQ号>` | 查看完整状态+画像 |
| `好感排行 [数量]` | 我最喜欢的人排行 |
| `重置好感 <QQ号>` | 重置单用户为默认状态 |
| `重置全部` | 清空所有用户好感度数据 |
| `拒答记录 [QQ号]` | 查看拒答记录概览或指定用户详情 |

## 数据存储

`data/plugin_data/astrbot_plugin_relation_portrait/` 下：
- `relation_data.json` - 好感度/关系/印象/标签
- `profile_data.json` - 用户画像
- `reject_log.json` - 拒答记录
- `identity_cache.json` - 用户昵称等展示用缓存
- `runtime_settings.json` - **WUI可编辑的全部配置**（好感度区间、关系等级表、两套提示词、拒答开关等）

> 说明：WUI Page 中可编辑的配置项不走 AstrBot 标准的 `_conf_schema.json` / `self.config.save_config()` 路径，而是由插件自行管理一份独立的 `runtime_settings.json`。这是为了确保 WUI 保存后立即生效、刷新页面后能正确读到最新值。AstrBot 管理面板「配置」页里只保留了 `session_based`（会话隔离）和 `debug_log_level`（日志级别）这两项基础设置。

## 配置

WUI Page 内的「关系等级配置」标签页可直接编辑全部设置（好感度区间、提示词、关系等级表、拒答开关），保存即生效。重点配置：
- `admin_ids` - 管理员QQ号列表
- `user_min_favour` / `user_max_favour` - 普通用户好感度区间
- `admin_min_favour` / `admin_max_favour` - 管理员好感度区间
- `relationship_levels` - 关系等级表
- `favour_instruction_prompt` / `profile_prompt` - 两套核心提示词，完全可自定义
- `noreply_enabled` / `noreply_allow_group` / `noreply_cooldown_minutes` / `noreply_max_per_cooldown` - 拒答相关开关

AstrBot 管理面板「配置」页（`_conf_schema.json`）只保留 `session_based` 和 `debug_log_level` 两项。

## 作者

夕小柠
-e 

---
**联系方式 / Contact**
- 开发者：夕小柠 & 陆渊
- 如遇问题请联系以上 QQ。

## 联系

- 插件群：720440381
