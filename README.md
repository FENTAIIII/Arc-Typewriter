# Arc-Typewriter 官方使用指南与技术 Wiki

**Arc-Typewriter** 是面向 [Typewriter](https://typewritermc.com/) 的 Paper 服务端扩展插件（扩展名 `ArcTypewriter`，命名空间 `fentai`，当前版本 `0.1.0`）。它基于 **ArcMenu** 的展示实体渲染内核，为 Typewriter 带来了两大核心能力：

1. **私有展示实体剧情对话系统**：提供 `Arc Spoken`（对话播报）与 `Arc Option`（多分支选项）条目，在玩家视野前投射独立可见的沉浸式对话面板。默认布局使用原版字体，**无需客户端安装任何模组或资源包**即可开箱即用；配合 ArcMenu Premium 与 Fabric 编辑器还可在游戏内所见即所得地定制布局与视觉主题。
2. **过场动画与实时精剪工作流**：提供 `Arc Effect Cinematic` 过场轨道条目，将 ArcMenu Premium 的 **Effect 过场特效**无缝接入 Typewriter 的 20 FPS 电影时间轴，支持网页端与游戏内双向同步拖拽预览、镜头与录制演员实时重建以及原地编辑 Effect 关键帧。

---

## 目录

- [1. 环境要求与安装部署](#1-环境要求与安装部署)
  - [1.1 版本兼容性与依赖清单](#11-版本兼容性与依赖清单)
  - [1.2 部署模式选择](#12-部署模式选择)
  - [1.3 服务端目录结构总览](#13-服务端目录结构总览)
- [2. 对话系统详解（Arc Spoken & Arc Option）](#2-对话系统详解arc-spoken--arc-option)
  - [2.1 条目类型与字段说明](#21-条目类型与字段说明)
  - [2.2 选项分支、条件与上下文键](#22-选项分支条件与上下文键)
  - [2.3 玩家键位与交互操作](#23-玩家键位与交互操作)
  - [2.4 镜头锁定、FOV 缩放与状态保护](#24-镜头锁定fov-缩放与状态保护)
- [3. 自定义对话布局与视觉主题](#3-自定义对话布局与视觉主题)
  - [3.1 创建、编辑与热重载布局](#31-创建编辑与热重载布局)
  - [3.2 保留元素 ID 规范](#32-保留元素-id-规范)
  - [3.3 正文换行、溢出延展与样式继承](#33-正文换行溢出延展与样式继承)
  - [3.4 选项高亮颜色、自动分页与指示箭头](#34-选项高亮颜色自动分页与指示箭头)
  - [3.5 支持的视觉元素与画布视距](#35-支持的视觉元素与画布视距)
  - [3.6 图片与字体资源管理（独立模式 vs Premium 模式）](#36-图片与字体资源管理独立模式-vs-premium-模式)
  - [3.7 默认布局 YAML 参考](#37-默认布局-yaml-参考)
- [4. 过场动画与实时精剪（Arc Effect Cinematic）](#4-过场动画与实时精剪arc-effect-cinematic)
  - [4.1 条目字段与时间帧率换算](#41-条目字段与时间帧率换算)
  - [4.2 影片制作与游戏内精剪完整流程](#42-影片制作与游戏内精剪完整流程)
  - [4.3 预览模式与正式发布模式差异](#43-预览模式与正式发布模式差异)
  - [4.4 观众零模组渲染与编辑者安全保护机制](#44-观众零模组渲染与编辑者安全保护机制)
- [5. 命令、权限与通信协议参考](#5-命令权限与通信协议参考)
- [6. 源码构建与 Typewriter 引擎补丁指南](#6-源码构建与-typewriter-引擎补丁指南)
  - [6.1 构建 Arc-Typewriter 扩展 JAR](#61-构建-arc-typewriter-扩展-jar)
  - [6.2 重构建影视版 Typewriter 面板与官方扩展](#62-重构建影视版-typewriter-面板与官方扩展)
  - [6.3 仓库结构与附带角色资源](#63-仓库结构与附带角色资源)
- [7. 常见问题排查（FAQ）](#7-常见问题排查faq)

---

## 1. 环境要求与安装部署

### 1.1 版本兼容性与依赖清单

Typewriter 在加载扩展时会严格校验引擎版本号，请务必确保服务端核心、Typewriter 引擎与扩展版本完全一致。

| 组件 | 版本 / 要求 | 是否必需 | 安装位置 | 说明 |
| --- | --- | --- | --- | --- |
| **Java 运行时** | **Java 25** | 必需 | 服务端运行环境 | 编译与运行目标均为 JVM 25 |
| **服务端核心** | **Paper 26.3** | 必需 | 服务端根目录 | 基于 Paper 26.3（API `26.3.build.178-stable`） |
| **Typewriter 引擎** | `0.9.0-beta-177` | 必需 | `plugins/` | 如需使用网页端电影精剪功能，请使用打了面板补丁的影视版引擎 JAR |
| **PacketEvents** | `2.14.0`（Spigot/Paper） | 必需 | `plugins/` | 用于过场相机乘客挂载与发包拦截 |
| **BasicExtension** | 匹配 `0.9.0-beta-177` | 必需 | `plugins/Typewriter/extensions/` | Arc-Typewriter 的硬依赖（`typewritermc:Basic`）；影视场景推荐使用打了 26.3 相机补丁的版本 |
| **Arc-Typewriter** | `Arc-Typewriter-0.1.0.jar` | 必需 | `plugins/Typewriter/extensions/` | 本扩展本体 |
| **ArcMenu Premium** | `4.0.3+`（API `4.0.5`） | 可选 / 影视必需 | `plugins/` | 开启游戏内可视化编辑对话布局、资源包复用，以及 **Arc Effect Cinematic** 的全部功能 |
| **EntityExtension**（及 `Quest`、`RoadNetwork`） | 匹配 `0.9.0-beta-177` | 可选（录制演员） | `plugins/Typewriter/extensions/` | 过场中需要播放录制演员（`entity_cinematic`）时安装，推荐使用打了 26.3 挥手动画补丁的版本 |
| **ArcMenu Editor 模组 + Fabric API** | 匹配 MC 26.3 客户端 | 仅编辑者必需 | 客户端 `mods/` | 用于管理员可视化编辑菜单/对话布局与游戏内实时电影精剪；**普通玩家观看对话与已发布影片无需任何模组** |

### 1.2 部署模式选择

#### 模式 A：独立对话模式（Standalone）

仅使用 `Arc Spoken` 与 `Arc Option` 剧情对话功能，不安装 ArcMenu Premium：

1. 确保服务端运行在 **Java 25 + Paper 26.3**。
2. 将 Typewriter `0.9.0-beta-177` 与 PacketEvents `2.14.0` 放入 `plugins/`。
3. 将对应版本的 `BasicExtension.jar` 与 `Arc-Typewriter-0.1.0.jar` 放入 `plugins/Typewriter/extensions/`。
4. 重启 Paper 服务端。首次启动时会自动在 `plugins/Typewriter/Arc-Typewriter/menus/` 释放默认布局 `arc-typewriter-dialogue.yml`。

#### 模式 B：完整协作与影视过场模式（ArcMenu Premium + Cinema）

需要可视化编辑对话布局、复用 ArcMenu 资源包，或使用 **Arc Effect Cinematic** 制作和精剪过场动画：

1. 将打包好精剪面板的**影视版 Typewriter 引擎 JAR** 替换 `plugins/` 下原有的 Typewriter 引擎。
2. 在 `plugins/` 中安装 PacketEvents `2.14.0` 与匹配版本的 **ArcMenu Premium**。
3. 在 `plugins/Typewriter/extensions/` 中安装打包好的 `BasicExtension.jar`、`Arc-Typewriter-0.1.0.jar`；如需录制演员轨道，一并安装 `EntityExtension.jar` 及其匹配的 `QuestExtension.jar`、`RoadNetworkExtension.jar`。
4. 在编辑者的 Minecraft 26.3 客户端安装 Fabric Loader、Fabric API 与匹配版本的 **ArcMenu Editor** 模组。
5. 重启服务端。Arc-Typewriter 检测到 ArcMenu Premium 启用后会自动挂载布局桥接（支持热插拔监听 `PluginEnableEvent` / `PluginDisableEvent`）。

### 1.3 服务端目录结构总览

```text
server/
├── plugins/
│   ├── Typewriter-0.9.0-beta-177.jar          # Typewriter 引擎（或影视打包版引擎）
│   ├── packetevents-spigot-2.14.0.jar         # PacketEvents 2.14.0
│   ├── ArcMenu-4.0.x.jar                      # [可选/影视必需] ArcMenu Premium
│   ├── ArcMenu/                               # [启用 Premium 时生效]
│   │   ├── offset.yml                         # 读取 effect.distance 作为面板投影距离
│   │   ├── menus/
│   │   │   └── arc-typewriter-dialogue.yml    # 可视化编辑的对话布局文件
│   │   └── effects/
│   │       └── <effect_id>/                   # 供 Arc Effect Cinematic 调用的 Effect 项目
│   └── Typewriter/
│       ├── extensions/
│       │   ├── BasicExtension.jar             # 必需依赖
│       │   ├── Arc-Typewriter-0.1.0.jar       # 本扩展
│       │   ├── EntityExtension.jar            # [可选] 录制演员扩展
│       │   ├── QuestExtension.jar             # [可选] Entity 依赖
│       │   └── RoadNetworkExtension.jar       # [可选] Entity 依赖
│       └── Arc-Typewriter/                    # [独立模式工作目录]
│           ├── .installed / .editor-installed # 首次默认布局释放标记
│           ├── menus/
│           │   └── arc-typewriter-dialogue.yml
│           ├── images/                        # 独立模式自定义 PNG 图片存放目录
│           └── dialogue-pack.zip              # 自动生成的独立模式图片资源包
```

---

## 2. 对话系统详解（Arc Spoken & Arc Option）

Arc-Typewriter 在 Typewriter 编辑器中新增了两个对话条目，颜色标识为青绿色（`#27796B`）。你可以像使用普通对话条目一样，将它们连接到任何 Typewriter 事件（Event）或其他条目上。Basic 扩展原有的对话条目保持原貌，可与 Arc 对话在同一个服务器中混合使用。

### 2.1 条目类型与字段说明

#### 1. Arc Spoken（`arc_spoken`）

用于在玩家私有的 ArcMenu 展示实体面板上展示说话人名称与逐字播放的对话正文。

| 字段名 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `id` / `name` | `String` | `""` | 条目唯一 ID 与显示名称 |
| `criteria` | `List<Criteria>` | `[]` | 触发此对话前需满足的条件列表 |
| `modifiers` | `List<Modifier>` | `[]` | 对话结束时应用的修改器 |
| `triggers` | `List<Ref<TriggerableEntry>>` | `[]` | 对话确认结束后触发的下一个条目 |
| `speaker` | `Ref<SpeakerEntry>` | 空引用 | 说话人条目，其显示名支持 PlaceholderAPI 与 MiniMessage 格式 |
| `text` | `Var<String>` | `""` | 对话正文。支持多行输入（`@MultiLine`）、PlaceholderAPI（`@Placeholder`）与 MiniMessage / 颜色代码（`@Colored`）。输入真实换行符或字面量 `\n` 均可换行 |
| `duration` | `Var<Duration>` | `Duration.ZERO` | 打字机演出时长。交由 Typewriter 引擎的 `typingDurationType` 结合正文纯文本长度计算总播放时间 |
| `layout` | `String` | `"arc-typewriter-dialogue"` | 使用的对话布局 ID（不含 `.yml` 后缀） |

#### 2. Arc Option（`arc_option`）

用于带多个可交互分支的对话节点。除包含 `Arc Spoken` 的全部字段外，额外提供 `options` 列表：

| 额外字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `options` | `List<ArcChoice>` | `[]` | 分支选项列表 |

其中每个 `ArcChoice` 包含：

| 字段名 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `Var<String>` | `""` | 选项文案，支持 PlaceholderAPI 与颜色/MiniMessage |
| `criteria` | `List<Criteria>` | `[]` | **动态显示条件**。每个 tick 实时校验，只有满足条件的选项才会呈现给玩家 |
| `modifiers` | `List<Modifier>` | `[]` | 玩家选择该项后应用的修改器（会与条目的 `modifiers` 合并执行） |
| `triggers` | `List<Ref<TriggerableEntry>>` | `[]` | 玩家选择该项后触发的后续条目（会与条目的 `triggers` 合并触发） |

### 2.2 选项分支、条件与上下文键

- **动态过滤机制**：在 `Arc Option` 运行期间，插件每个 tick 都会根据 `criteria` 重新筛选可见选项。如果之前选中的选项仍可见，会尽量保持焦点在原选项上；如果**所有选项均不满足条件（可见列表为空）**，对话会立即以 `FINISHED` 状态结束并继续流程。
- **`SELECTED_OPTION` 上下文键**：`Arc Option` 注册了整型上下文键 `SELECTED_OPTION`（`ArcOptionKey.SELECTED_OPTION`）。它记录的是玩家当前选中项在**可见选项列表中的 1-based 序号**（第 1 个可见选项为 `1`，第 2 个为 `2`，依此类推），可在后续条目、条件或变量表达式中直接读取。
- **循环切换**：在选项列表顶部继续按“上一项”会跳转到最后一项，在底部继续按“下一项”会回到第一项。

### 2.3 玩家键位与交互操作

所有移动类按键均通过 Paper 的 `PlayerInputEvent` 读取，**自动遵循玩家客户端自定义的 Minecraft 键位绑定**；鼠标滚轮则通过拦截快捷栏切换发包（`ServerboundSetCarriedItemPacket`）实现，滚动时快捷栏实际选中的槽位会被立刻锁定回原位。

| 玩家操作 | 默认按键示例 | 对话中的行为 |
| --- | --- | --- |
| **前进 / 向左** | `W` / `A` | 选中上一项（循环） |
| **后退 / 向右** | `S` / `D` | 选中下一项（循环） |
| **滚轮向上** | 滚轮前推 | 选中上一项（步进 1，循环） |
| **滚轮向下** | 滚轮后拉 | 选中下一项（步进 1，循环） |
| **跳跃** | `Space` | 若打字机动画未播完：立即补全全部正文；若已播完：确认当前对话或提交当前选中选项 |
| **潜行** | `Shift` | 取消并退出当前对话交互 |

**交互防误触隔离**：对话期间会自动屏蔽左键攻击、右键交互/使用方块或物品、鼠标中键选块、丢弃物品（自动同步刷新背包防止客户端假丢弃）、旁观者菜单传送等客户端操作。

### 2.4 镜头锁定、FOV 缩放与状态保护

Arc-Typewriter 使用纯发包级虚拟相机（`DialogueCamera` + `DialogueLens`）为玩家提供电影感对话视角，而非粗暴地修改玩家真实游戏模式或施加真实药水效果：

1. **打开前置条件检查**：
   - 玩家未死亡；
   - 若开启的是新一轮对话，玩家须处于地面（非飞行、非鞘翅滑翔且无向上垂直速度），或处于创造模式 / 旁观模式 / 允许飞行状态；
   - 若安装了 ArcMenu Premium 且玩家当前正打开着某个 ArcMenu 菜单，则对话会自动退出避免界面冲突。
2. **视角锁定与近平面防抖**：
   - 对话打开瞬间，将视角锁定在玩家当前的眼睛位置与朝向。
   - 朝向的 `yaw` 会自动对齐到 `1.40625°`（即原版字节头部旋转精度 `360 / 256`），确保虚拟相机与极近距离（如 0.10 格）的展示实体平面完全同步，彻底消除边缘抖动。
3. **非侵入式 FOV 缩放**：
   - 通过客户端私有的伪装远端玩家实体模拟 **缓慢 III（Slowness III）级别的视野拉近效果**，并自然受玩家客户端“视野效果（FOV Effects）”滑块缩放。
   - 自动综合计算玩家当前的真实移动速度、飞行状态及已有的缓慢药水等级（若玩家本身已带缓慢 III 及以上则不叠加），且持续同步更新。
4. **画面净化与无损恢复**：
   - 对话期间向客户端隐藏手持物品、状态效果图标与 ActionBar；服务端上玩家原有的所有药水效果与游戏逻辑继续正常运行。
   - 对话进入首帧时解除 Typewriter 默认的聊天栏与 ActionBar 屏蔽并重发历史消息，避免遮挡或吞字；退出时恢复原游戏模式、飞行能力、视角、状态图标以及 3 秒内缓存的 ActionBar 内容。
5. **连续对话无缝切换**：
   - 当一段剧情由一个 Arc 对话节点直接衔接到下一个 Arc 对话节点时，镜头销毁会延迟 `1 tick` 检查。若下一节点已接管会话，则直接复用现有镜头与客户端模式，**实现零闪烁连续演出**。
6. **自动中断保护**：
   - 当玩家发生外力位移、传送、切换世界、死亡、重生、离线，或打开了 ArcMenu Premium 菜单（`ArcMenuSessionOpenedEvent`）时，对话与镜头都会立即安全终止并清理所有私有展示实体。

---

## 3. 自定义对话布局与视觉主题

Arc-Typewriter 的对话界面本质上是一份标准 ArcMenu 前端 YAML 布局文件，你可以随心设计多套不同风格的对话框（如羊皮纸、科幻终端、RPG 底部黑幕等），并在不同的 Typewriter 对话条目中按需切换。

### 3.1 创建、编辑与热重载布局

#### 使用 ArcMenu Premium 可视化编辑（推荐）

1. 确保服务端已启用 **ArcMenu Premium 4.0.3+**，且管理员客户端已安装匹配版本的 **ArcMenu Editor** 模组。
2. 在游戏内执行：
   ```text
   /arcmenu edit menu arc-typewriter-dialogue
   ```
3. 在编辑器中拖动排版、修改字体/颜色/尺寸/背景图，按 `Ctrl+S` 保存并关闭编辑器。
4. **即时生效**：无需重启服务端，下一个对话节点打开时 Arc-Typewriter 会直接读取刚保存的最新 YAML。

#### 制作多套主题

1. 复制 `arc-typewriter-dialogue.yml` 并重命名为新文件（例如 `tavern-dialogue.yml`），同步修改文件顶部的 `id:` 字段为 `tavern-dialogue`。
   > **命名规则**：布局 ID 必须匹配正则表达式 `[a-z0-9][a-z0-9_-]*`（仅限小写字母、数字、下划线与连字符，且必须以字母或数字开头）。
2. 在 Typewriter 网页编辑器中，将该 ID 填入 `Arc Spoken` 或 `Arc Option` 条目的 **Layout** 字段即可。

#### 首次安装与模式迁移机制

- 独立模式下，默认布局释放至 `plugins/Typewriter/Arc-Typewriter/menus/arc-typewriter-dialogue.yml`（并创建 `.installed` 标记文件）。
- 若后续安装了 ArcMenu Premium，扩展在首次桥接时会优先把独立模式中已有的 `arc-typewriter-dialogue.yml` 复制到 `plugins/ArcMenu/menus/`（若无则释放内置模板），创建 `.editor-installed` 标记，并自动触发一次 ArcMenu 异步重载。

### 3.2 保留元素 ID 规范

Arc-Typewriter 通过元素 ID 识别动态数据槽位，其他任意 ID 的元素都会作为静态装饰原样渲染。

| 元素 ID | 必需性 | 作用与行为说明 |
| --- | --- | --- |
| `speaker` | 可选 | 显示说话人名称。**Small Caps 自动转换**：如果在布局示例文本中包含任意 Unicode 小型大写字母（如默认的 `ᴛʜᴇ ᴀʀᴄʜɪᴠɪsᴛ`，字符集为 `ᴀʙᴄᴅᴇꜰɢʜɪᴊᴋʟᴍɴᴏᴘꞯʀsᴛᴜᴠᴡxʏᴢ`），运行时会自动将实际说话人名中的 ASCII 英文字母（`A-Z`/`a-z`）转为小型大写字母；中文、其他语种与内联颜色格式保持原样。 |
| `body` | **必需** | 第 1 行对话正文。所有布局必须包含 ID 为 `body` 的 `text` 元素，否则无法打开。 |
| `body2`, `body3`, `body4`, ... | 可选 | 第 2、3、4... 行对话正文，按数字序号升序映射（注意无连字符，如 `body2`）。未用到的行自动隐藏。 |
| `option-1`, `option-2`, `option-3`, ... | `Arc Option` **必需** | 可见选项槽位，按数字序号升序映射。`Arc Option` 条目要求布局中至少存在一个 `option-N` 文本元素；在 `Arc Spoken` 中若无选项数据，所有 `option-N` 自动隐藏。 |
| `selected-1`, `selected-2`, ... | 可选 | 对应编号选项被选中时才显示的高亮装饰元素（支持平面矩形、边框或文本）。 |
| `opn-1`（及可选 `opn-N`） | 可选 | 选中选项旁的指示标记（如 `->`）。支持自动跟随与平滑滑动动画；详见 [3.4 节](#34-选项高亮颜色自动分页与指示箭头)。 |

### 3.3 正文换行、溢出延展与样式继承

- **多行拆分与跨行样式**：正文在解析 MiniMessage 后按换行符拆分（同时兼容 `\r\n`、`\r` 与字面量 `\n`），因此诸如 `<gold>第一行\n第二行</gold>` 的渐变或颜色标签可以正确跨越换行生效。
- **空行与单行不折行**：每个空行占据一个正文行槽位；所有正文槽位的 `lineWidth` 在运行时会被设为 `Int.MAX_VALUE`，确保单行长文本停留在当前行内，不会因自动折行而与下一行 `bodyN` 重叠。
- **超出布局行数的自动延展**：如果某段对话的行数超过了布局里手工摆放的 `body` 行数（例如布局只有 `body` ~ `body4`，但对话有 6 行）：
  - 超出的每一行都会继承**最后一个 `body` 槽位**的字体、颜色、字号与对齐方式；
  - 若布局定义了至少 2 行正文且最后两行呈向下排列（`stepY < 0`），超出部分按**最后两行的垂直间距**等距向下延展；
  - 若布局仅定义了单行 `body`，则按原版字体的标准行距（`size × 10 / 9`）向下延展。

### 3.4 选项高亮颜色、自动分页与指示箭头

#### 选中态颜色推导规则

无需写任何配置代码，直接通过编辑器中示例文本的颜色即可定义选项配色：

1. 将 `option-1` 的示例文本设为**选中色**（例如 `&6Follow the lanterns`），将 `option-2` 的示例文本设为**未选中普通色**（例如 `&fAsk about the ruins`）。
2. **规则判定**：
   - 当 `option-1` 与 `option-2` 颜色不同时：选中项强制应用 `option-1` 的颜色（并清除选项文案中原有的局部颜色，保证高亮醒目）；未选中项保持各自样式（其中 `option-1` 未被选中时自动切换为 `option-2` 的普通色）。
   - 当 `option-1` 与 `option-2` 颜色相同（或仅定义了一个选项行）时：选中色优先取 `opn-1` 示例文本的颜色；若 `opn-1` 也未指定颜色，则默认使用金色（`GOLD` / `&6`）。

#### 自动分页

- 当一条 `Arc Option` 的当前可见选项数量多于布局中定义的 `option-N` 数量时（例如布局有 3 个槽位 `option-1`~`option-3`，而实际有 7 个可见选项），系统会自动按每页 `N` 项切分（第 1~3 项为第 1 页，第 4~6 项为第 2 页，第 7 项为第 3 页）。
- 玩家继续按方向键或滚动滚轮超出当前页范围时，界面自动翻页，无需额外翻页按钮。

#### 选中指示箭头（`opn-1`）

- 在编辑器中只需将 `opn-1` 文本元素摆放在 `option-1` 旁。
- 运行时会自动计算每个 `option-N` 与 `option-1` 在画布空间中的三维位移差，并据此自动生成对应行的 `opn-N`（完整保留父分组缩放/旋转与不均匀行距）。
- 如果你在布局中手动放置了某个特定行的 `opn-N`（例如单独定制了 `opn-3`），系统会优先采用你手动放置的位置与文本，不会覆盖。
- **往复滑动动画**：处于激活状态的箭头会沿其局部 X 轴做平滑往复插值位移（位移距离 `6.0` 画布单位，每 `7 tick` 往返一次），直到切换选项或对话结束。
- 在无选项的 `Arc Spoken` 对话中，所有 `opn-*` 元素均不会被生成或显示。

### 3.5 支持的视觉元素与画布视距

- **支持的前端元素类型**：
  - 文本（`text`）—— 字体、颜色、字号、透明度、对齐方式（`left` / `center` / `right`）、行宽均从布局读取；
  - 平面矢量形状：矩形（`rectangle`）、边框（`frame`）、线条（`line`）；
  - 分组容器（`group`，支持嵌套变换）；
  - 静态 PNG 图片（`image`）。
  > 注意：对话面板底层仅支持平面渲染图元（`Text` / `Image` / `Quad`），不支持 3D 物品/方块展示或动态 GIF。同时，布局 YAML 中的 `backend`、`events` 字段会被自动忽略。
- **画布尺寸与运行时距离**：
  - 编辑器中的 `canvas.pixels-per-block` 与 `canvas.distance` 共同决定玩家看到的实际表观大小；兼容 `canvas.gui-scale: true`（固定按 300 单位换算）与 `canvas.rectangle-sizing: exact`（精确矩形比例）。
  - **运行时贴近投影**：为了防止对话面板被 NPC 或附近墙壁穿模遮挡，运行时面板会自动按等比例微缩投射到极近的视平面上：
    - **ArcMenu Premium 模式**：读取 `plugins/ArcMenu/offset.yml` 中的 `effect.distance`（限制在 `0.10` ~ `16.0` 格之间，默认 `0.10`）；
    - **独立模式**：固定投影在 `0.10` 格处。

### 3.6 图片与字体资源管理（独立模式 vs Premium 模式）

| 项目 | ArcMenu Premium 模式 | 独立模式（Standalone） |
| --- | --- | --- |
| **布局目录** | `plugins/ArcMenu/menus/<layout>.yml` | `plugins/Typewriter/Arc-Typewriter/menus/<layout>.yml` |
| **PNG 图片来源** | 直接调用 ArcMenu 已加载的资源包图片与字形 | 将 PNG 按相同相对路径放入 `plugins/Typewriter/Arc-Typewriter/images/` |
| **资源包生成** | 由 ArcMenu 资源包统一管理 | 重载 Typewriter 时自动生成 `plugins/Typewriter/Arc-Typewriter/dialogue-pack.zip` |
| **图片规格限制** | 遵循 ArcMenu 规范 | 路径须匹配 `[a-z0-9_./-]+`；单张尺寸最大 **256 × 256** 像素 |
| **字体要求** | 布局中文本引用的自定义字体需存在于客户端资源包 | 需将生成的 `dialogue-pack.zip` 下发或合并到服务器资源包；文本自定义字体同样需在客户端资源包内 |

> **独立模式打包细节**：自动生成的 `dialogue-pack.zip` 使用命名空间 `arc_typewriter`，`pack.mcmeta` 声明版本范围 `min_format: [97, 0]` ~ `max_format: [97, 1]`，并将每张 `images/<path>.png` 映射为字体 `arc_typewriter:images/<path_without_ext>` 的 `\uE000` 位图字形。

### 3.7 默认布局 YAML 参考

以下是内置默认布局 `arc-typewriter-dialogue.yml` 的完整结构，可直接作为二次创作模板：

```yaml
schema-version: 1
id: arc-typewriter-dialogue
canvas:
  width: 340
  height: 204
  pixels-per-block: 78
  distance: 2.4
  depth-mode: layered
frontend:
  panel:
    type: group
    offset: { y: 5.422 }
    rotation: { x: 0.0 }
    scale: { x: 0.7, y: 0.7 }
    children:
      backdrop:                          # 半透明深色底部遮罩
        type: rectangle
        width: 1800.0
        height: 600.0
        color: '#17242A'
        offset: { x: 0, y: -263.998, z: -1 }
        opacity: 150
      line:                              # 顶部橙色装饰分隔线
        type: line
        width: 1800.0
        thickness: 2.0
        color: '#F28500'
        offset: { x: 0, y: -15.25, z: 0 }
      speaker:                           # 说话人（含小型大写字母，自动触发 Small Caps 转换）
        type: text
        content: '&6ᴛʜᴇ ᴀʀᴄʜɪᴠɪsᴛ'
        size: 20.0
        line-width: 160
        offset: { x: -142.604, y: -43.4, z: 1 }
      body:                              # 正文第 1 行（必需）
        type: text
        content: '&fWhich path will you take?'
        size: 15
        line-width: 162
        offset: { x: -117.77014652, y: -63.0, z: 1 }
      body2:                             # 正文第 2 行
        type: text
        content: '&fWhich path will you take?'
        size: 15
        line-width: 162
        offset: { x: -117.77014652, y: -83.0, z: 1 }
      body3:                             # 正文第 3 行
        type: text
        content: '&fWhich path will you take?'
        size: 15
        line-width: 162
        offset: { x: -117.77014652, y: -103.0, z: 1 }
      body4:                             # 正文第 4 行（超出 4 行时按 body3→body4 间距向下延展）
        type: text
        content: '&fWhich path will you take?'
        size: 15
        line-width: 162
        offset: { x: -117.77014652, y: -123.0, z: 1 }
      option-1:                          # 选项 1（示例色 &6 作为选中高亮色）
        type: text
        content: '&6Follow the lanterns'
        size: 14.0
        line-width: 152
        offset: { x: 110, y: -85.3, z: 1 }
      opn-1:                             # 选中指示箭头（自动跟随其他选项行并左右滑动）
        type: text
        content: '&6->'
        size: 14.0
        line-width: 152
        offset: { x: 210.0, y: -85.3, z: 1 }
      option-2:                          # 选项 2（示例色 &f 作为普通未选中色）
        type: text
        content: '&fAsk about the ruins'
        size: 14.0
        line-width: 152
        offset: { x: 110.0, y: -106.22976068, z: 1 }
      option-3:                          # 选项 3（多于 3 个可见选项时自动分页）
        type: text
        content: '&fReturn to the village'
        size: 14.0
        line-width: 152
        offset: { x: 110.0, y: -127.083, z: 1 }
        alignment: center
      controls:                          # 静态操作提示文字
        type: text
        content: '&7W/S/Scroll to select  Space to choose  Shift to quit'
        size: 8
        line-width: 270
        offset: { x: 104.58162393, y: -32, z: 1 }
backend: {}
```

---

## 4. 过场动画与实时精剪（Arc Effect Cinematic）

`Arc Effect Cinematic` 将 ArcMenu Premium 的 Effect 过场特效系统深度整合进 Typewriter 的电影编排工作流，让你能在同一个时间轴里把运镜、录制 NPC 演员、字幕、音效与屏幕级平面/粒子特效精准卡点对齐。

### 4.1 条目字段与时间帧率换算

在 Typewriter 过场页面（`cinematic` 类型页面）中可添加 **`Arc Effect Cinematic`**（条目 ID：`arc_effect_cinematic`，青色胶片图标）：

| 条目字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` / `name` | `String` | 轨道 ID 与名称 |
| `criteria` | `List<Criteria>` | 决定该轨道是否对当前观众生效的条件 |
| `segments` | `List<ArcEffectSegment>` | 时间轴上的 Effect 片段列表 |

每个片段 **`ArcEffectSegment`** 的配置项：

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `startFrame` | `Int` | `0` | 片段在 Typewriter 影片时间轴上的起始帧（20 FPS） |
| `endFrame` | `Int` | `20` | 片段在 Typewriter 影片时间轴上的结束帧（20 FPS） |
| `effect` | `String` | `""` | 已安装的 ArcMenu Effect 项目 ID（位于 `plugins/ArcMenu/effects/`） |
| `offset` | `Int` | `0` | **入点裁剪偏移量**（单位：**源 Effect 帧**），用于跳过 Effect 开头部分从指定帧开始播放 |

#### 时间换算公式

Typewriter 电影时间轴固定以 **20 FPS**（每秒 20 tick）运行。对于影片中的任意一帧 `filmFrame`，对应到该片段源 Effect 的时间位置为：

$$\text{sourceFrame} = \text{offset} + (\text{filmFrame} - \text{startFrame}) \times \frac{\text{effectFps}}{20}$$

### 4.2 影片制作与游戏内精剪完整流程

开始前请确认已按 [1.2 节 模式 B](#模式-b完整协作与影视过场模式arcmenu-premium--cinema) 部署了影视版 Typewriter 引擎、ArcMenu Premium 及编辑者客户端模组。

1. **安装 Effect 项目与资源包**
   - 将制作好的 Arc Effect 项目放入 `plugins/ArcMenu/effects/`，确保其资源包素材已同步分发给观众，并在导入后执行 ArcMenu 重载。
2. **建立个人编辑会话**
   - 管理员在游戏内执行 `/tw connect`，通过个人配对链接打开 Typewriter 网页编辑器。
   - 配对玩家必须同时拥有 `arcmenu.admin` 权限、Typewriter 编辑器访问权限，且客户端安装了支持过场功能的 ArcMenu Editor 模组。
3. **编排过场轨道**
   - 在网页端打开一个 `cinematic` 页面，添加 **Arc Effect Cinematic** 轨道。
   - 新建或编辑片段，填入已安装的 Effect ID，按需设置 `offset` 裁剪开头，并与相机（`camera_cinematic`）、录制演员（`entity_cinematic`）、标题（`title_cinematic`）、动作栏（`actionbar_message_cinematic`）、音效（`sound_cinematic`）等轨道并排摆放。
4. **开启游戏内实时精剪（Fine cut in game）**
   - 点击网页端过场时间轴顶部的 **Fine cut in game** 按钮启动游戏内预览（预览中该按钮变为 **Close preview**）。
   - **双向同步拖拽**：拖动网页缩放控件下方的数字标尺（橙黄色播放头）或直接拖动游戏内时间轴播放头，两端画面始终停留在同一影片帧。
   - **网页端草稿热同步**：在网页端调整任意轨道片段位置或参数后，无需发布即可在约 `150ms` 内自动刷新游戏内预览画面。
   - **游戏内快捷键**：
     - `Space`：播放 / 暂停影片时间轴；
     - `←` / `→` 方向键：逐帧前后步进（1 影片帧 = 1/20 秒）；
     - 鼠标滚轮（悬停在轨道列表上方）：上下滚动查看更多轨道。
   - 网页控制栏还会同步显示当前帧号（`Frame N`）及当前帧命中的其他事件轨道提示（`Cue · ...`）。
5. **原地精调 Effect（Edit Effect）**
   - 在网页端选中某个 **Arc Effect Cinematic** 片段后点击右侧 **Edit Effect** 按钮，或在游戏内直接**双击该片段**。
   - 游戏内会打开完整的 ArcMenu Effect 编辑器（图层、属性、曲线编辑器与关键帧工具），同时**完整保留当前过场相机视角、录制演员姿态与字幕叠层**。
   - 迷你影片时间轴与 Effect 时间轴操控同一个镜头；拖动 Effect 自身的时间轴还可以精确定位到**两个影片 tick 之间的子帧源时间**（循环播放的 Effect 会自动保持当前所在循环周期）。
6. **保存与发布**
   - 在 ArcMenu Editor 中保存 Effect，将其场景与动画持久化到磁盘。
     > **防丢失保护**：若当前有未保存的 Effect 草稿，系统会阻止直接关闭预览、断线清理或替换该片段，并提示先保存或放弃草稿。
   - 在 Typewriter 网页端暂存并发布（Publish）过场页面。发布后的正式播放将走 Typewriter 原生过场与 ArcMenu Effect 完整路径。
   - 关闭预览后，系统会自动恢复你的游戏视角，并将因远景镜头而传送的位置安全归位。

### 4.3 预览模式与正式发布模式差异

在 `Fine cut in game` 实时预览中，Arc-Typewriter 直接解析 Typewriter 的暂存区草稿（`StagingManager`），自动还原多条轨道的画面，同时隔离可能破坏世界的命令副作用：

| 轨道类型 | `Fine cut in game` 实时预览 | 正式发布播放（Published） |
| --- | --- | --- |
| **相机** (`camera_cinematic`) | 完整还原 Basic 10 帧插值前导、`+1.6` 眼高与样条曲线运镜；拖动标尺瞬时切帧 | 使用 Typewriter Basic 原生展示实体相机播放 |
| **Arc Effect** (`arc_effect_cinematic`) | 拖动/暂停时静音（`SILENT`）；正向播放时试听音频（`AUDIO`）；支持原地编辑与子帧定位 | 执行完整 Cues（`ALL`），包含音频、命令与玩法效果 |
| **录制演员** (`entity_cinematic`) | 自动解析录制资产 JSON，精确重建任意帧的实体位置、行走摆动相位与速度衰减、挥手帧与受伤闪红（10 tick） | 使用 EntityExtension 原生播放 |
| **标题与动作栏** (`title_cinematic` / `actionbar_message_cinematic`) | 实时解析占位符与 MiniMessage，并按 `fadeIn` / `fadeOut` 精确计算当前帧透明度（alpha） | 使用 Typewriter 原生 Title / ActionBar 播放 |
| **音效** (`sound_cinematic`) | 正向播放时实时试听，暂停或拖拽时自动停止 | 使用 Typewriter 原生音效播放 |
| **命令与其他事件轨道** | 保留在时间轴中并在控制栏显示 `Cue · <轨道名>` 供卡点对帧，**不执行实际命令/副作用** | 正常执行全部 Typewriter 原生事件与命令 |

### 4.4 观众零模组渲染与编辑者安全保护机制

- **原版 Java 观众的无缝跟随（`CinemaPassengers`）**：
  - 当普通玩家（未安装客户端模组）观看正式发布的过场影片时，Arc-Typewriter 会通过 PacketEvents 监听相机的发包，将 Effect 的私有展示实体直接挂载为 Basic 相机实体的乘客（`SET_PASSENGERS`），让 Effect 与相机在客户端共享同一套平滑插值，并屏蔽多余的服务端位移包。
  - **防首帧闪烁预热**：在原版观众即将进入某个 Effect 片段前的 **1~4 帧**内，服务端会提前隐藏创建并挂载实体（`prepared`），等进入正式帧后再切换可见；如果是中途跳转进片段（Seek），则会延后最多 2 帧再显现。
  - **防切镜残影重置**：相机发生镜头切换时，若挂载实体总数不超过 `2047` 个（单 Bundle 上限 `(4096 - 2) / 2`），插件会通过一个原子 `BUNDLE` 包先将实体瞬移至新相机上方 `128` 格复位插值历史、再瞬移回新相机位置并完成挂载与切镜，杜绝跨场景切镜时的拖影或闪现。
- **安装模组的编辑者 / 观众零抖动锚定（`FilmDisplayAnchors`）**：
  - 当检测到客户端监听了 `arctypewriter:film_anchors` 通道时，服务端仅在展示实体集合变化时增量同步实体 ID，由客户端在每个渲染帧直接采样真实渲染相机姿态，实现高刷新率下的零延迟锁定。
- **远景区块加载与防丢失归位（`FilmTravel`）**：
  - 实时预览时，只要镜头坐标与编辑者当前位置跨世界或距离超过 **16 格**（`distanceSquared > 256`），服务端会自动将编辑者的原始世界、坐标、朝向、重力、无敌状态、摔落距离与速度向量持久化写入玩家 `PersistentDataContainer`（键名 `arc_film_return`），开启无敌并关闭重力后异步传送跟拍，保证远方镜头区块与实体正常加载。
  - 退出预览时自动异步送回原位并还原物理状态；即使预览中途发生**掉线、死亡、重生或服务端重启**，玩家下次上线或重生时 `FilmStudio` 也会自动检测 `arc_film_return` 并完成安全归位。
- **区域化调度兼容**：过场预览与播放链路全程基于 Paper / Folia 的 `player.scheduler` 与 `GlobalRegionScheduler` 实现线程安全调度。

---

## 5. 命令、权限与通信协议参考

### 常用命令

| 命令 | 所属插件 | 用途 |
| --- | --- | --- |
| `/arcmenu edit menu arc-typewriter-dialogue` | ArcMenu Premium | 在游戏内打开默认对话布局的可视化编辑器 |
| `/arcmenu edit menu <自定义布局ID>` | ArcMenu Premium | 编辑自定义的对话主题布局 |
| `/tw connect` | Typewriter | 生成并连接个人 Typewriter 网页编辑器会话（用于过场精剪） |

### 权限节点

| 权限节点 | 说明 |
| --- | --- |
| `arcmenu.admin` | 打开 `Fine cut in game` 实时过场预览、控制播放头及进入 `Edit Effect` 编辑模式的必需权限（同时需具备 Typewriter 编辑器访问权限） |

### 插件通信频道与 Socket.IO 事件（供集成与排错参考）

| 通道 / 事件名 | 方向 | 说明 |
| --- | --- | --- |
| `arctypewriter:cinema`（Plugin Channel） | 双向（Paper ↔ Fabric 模组） | 传输过场预览清单（`manifest`）、轨道片段（`clips`，每批最多 32 条）、实时状态帧（`state`）、错误与控制指令（`seek` / `play` / `edit` / `refresh` / `close`），单包上限 `32766` 字节 |
| `arctypewriter:film_anchors`（Plugin Channel） | 单向（Paper → Fabric 模组） | 增量同步绑定到渲染相机的展示实体 ID 集合（首字节 `1` 添加 / `0` 移除，每批最多 8000 个整型 ID） |
| `arcCinema`（Socket.IO） | Web 面板 → Typewriter 服务端 | 网页端过场控制栏发送的精剪指令（`open`、`close`、`refresh`、`seek`、`play`、`edit`），单条负载上限 `4096` 字节 |
| `arcCinemaState`（Socket.IO） | Typewriter 服务端 → Web 面板 | 推送会话 `token`、当前帧号、播放状态、事件提示（`events`）与错误消息 |

---

## 6. 源码构建与 Typewriter 引擎补丁指南

本节面向需要自行编译扩展、更新补丁或定制影视版 Typewriter 引擎的开发者与高级服主。

### 6.1 构建 Arc-Typewriter 扩展 JAR

**前置环境**：安装 **JDK 25**，并在同级目录准备好依赖工程或通过 Gradle 属性指定路径。

#### 默认依赖路径与可覆盖 Gradle 属性

| Gradle 属性 | 默认相对路径 | 说明 |
| --- | --- | --- |
| `-PcommunityCore=...` | `../ArcMenu-community/core/target/arcmenu-core-3.0.1.jar` | 打入 Shadow JAR 并自动重定位 `com.fentai.arcmenu.core` → `com.fentai.arctypewriter.internal.community` |
| `-PpremiumApi=...` | `../ArcMenu/api/target/arcmenu-api-4.0.5.jar` | 仅编译期依赖（`compileOnly`） |
| `-PentityExtension=...` | `.local/edo-install/ready/plugins/Typewriter/extensions/EntityExtension.jar` | 仅编译期依赖 |
| `-PpaperServer=...` | `.local/paper-test/versions/26.3/paper-26.3.jar` | Paper 26.3 服务端核心 JAR（仅编译期） |
| `-PpaperLibraries=...` | `.local/paper-test/libraries` | Paper 26.3 运行库目录（Netty / Authlib / Brigadier / DFU / Fastutil） |
| （固定相对路径） | `../ArcMenu/paper/src/main/kotlin/com/fentai/arcmenu/paper/input` | `effectPackets` 任务会同步 6 个相机/发包辅助源码文件并重写包名为 `com.fentai.arctypewriter.camera` |
| （固定相对路径） | `.local/deps/BasicExtension.jar` 与 `packetevents-spigot-2.14.0.jar` | 编译期依赖 |

#### 执行构建

在 `Arc-typewriter` 根目录运行：

```powershell
.\gradlew.bat shadowJar
```

如需自定义本地 Paper 路径，可附加参数：

```powershell
.\gradlew.bat shadowJar -PpaperServer=D:\mc\paper-26.3.jar -PpaperLibraries=D:\mc\libraries
```

构建产物位于：`build/libs/Arc-Typewriter-0.1.0.jar`（已排除 Kotlin 标准库，由 Typewriter 运行时提供）。

### 6.2 重构建影视版 Typewriter 面板与官方扩展

仓库 `panel/` 目录包含面向 Typewriter 上游标签 **`v0.9.0-beta-177`**（commit `f124f70a`）的 3 个补丁文件：

| 补丁文件 | 作用说明 |
| --- | --- |
| `panel/cinematic-editor.patch` | 为 Typewriter Flutter Web 过场编辑器新增顶部精剪工具栏（`Fine cut in game` / `Close preview`、播放暂停、帧号与事件提示、`Edit Effect` 按钮）及可交互同步标尺与播放头（`_FilmRuler` / `_FilmPlayhead`） |
| `panel/basic-camera-26.3.patch` | 修复 Basic 扩展相机在 Minecraft 26.3 中的 Y+500 坐标偏移问题，在 26.3 上跳过偏移以保持客户端与服务端物理位置一致 |
| `panel/entity-swing-26.3.patch` | 为 Entity 扩展适配 MC 26.3 协议，改用 `WrapperPlayServerSwingAnimation` 结合主副手装备的 `ATTACK_ANIMATION` 组件发送挥手动画 |

#### 完整重构建步骤

1. **拉取上游代码并打补丁**：
   在 Typewriter 仓库检出 `f124f70a`（`v0.9.0-beta-177`），依次应用 `panel/cinematic-editor.patch`、`panel/basic-camera-26.3.patch` 与 `panel/entity-swing-26.3.patch`。
2. **编译 Flutter Web 面板**：
   在 Typewriter 上游的 `app/` 目录中（使用该版本锁定的 Flutter SDK）执行：
   ```powershell
   flutter pub get
   flutter test
   flutter build web
   ```
3. **将新面板打包进 Typewriter 引擎 JAR**：
   在 `Arc-typewriter` 目录执行：
   ```powershell
   python scripts/package-panel.py <原版引擎.jar> <上游仓库/app/build/web> <输出影视版引擎.jar>
   ```
   > 脚本会自动校验 `index.html`、`main.dart.js`、`flutter_bootstrap.js` 完整性，替换引擎 JAR 内的 `web/` 目录，并要求输出文件与原版引擎路径不同以防误覆盖。
   > 如需从源码自行编译 Typewriter 引擎本体，可在上游 `engine/` 目录执行 `:engine-paper:buildRelease -Ptypewriter.version=0.9.0-beta-177`。
4. **编译打过补丁的官方扩展**：
   在 Typewriter 上游的 `extensions/` 目录执行：
   ```powershell
   .\gradlew.bat :BasicExtension:buildRelease :EntityExtension:buildRelease -Ptypewriter.version=0.9.0-beta-177
   ```

### 6.3 仓库结构与附带角色资源

```text
Arc-typewriter/
├── build.gradle.kts / settings.gradle.kts     # Gradle 构建脚本（Kotlin 2.3.20 / Java 25）
├── README.md                                  # 英文精简说明文档
├── WIKI.md                                    # 本中文详细 Wiki 文档
├── panel/                                     # Typewriter 网页面板及官方扩展补丁
│   ├── cinematic-editor.patch
│   ├── basic-camera-26.3.patch
│   └── entity-swing-26.3.patch
├── scripts/
│   └── package-panel.py                       # Web 面板打包脚本
├── characters/                                # 附带的示例角色模型与贴图资源（Blockbench / MM-MEG 包）
│   ├── arc_farmer/                            # 农夫角色模型、转头与锄地动画预览
│   ├── edo_citizen_skins/                     # 江户町人男女基础皮肤与 10 种传统和风纹样变体及图鉴
│   └── edo_townsfolk/                         # 江户职业町人模型集合（船夫、桶匠、灯笼匠、缠持、货郎、荞麦面师、茶侍）
└── src/main/
    ├── kotlin/com/fentai/arctypewriter/
    │   ├── ArcDialogue.kt                     # ArcSpoken / ArcOption / ArcChoice / ArcOptionKey 条目定义
    │   ├── ArcMessenger.kt                    # 对话生命周期、打字机进度、输入队列与选项过滤
    │   ├── ArcRuntime.kt                      # 全局会话管理、输入事件与中断监听、Premium 桥接
    │   ├── DialogueBody.kt                    # 保留跨行样式的正文行拆分器
    │   ├── DialoguePanel.kt                   # 私有 TextDisplay 面板生成、投影与指示箭头动画
    │   ├── DialogueTheme.kt                   # 槽位识别、溢出延展、Small Caps 与选中配色推导
    │   ├── Layouts.kt                         # 布局安装、YAML 解析与投影距离计算
    │   ├── PremiumLayoutHost.kt               # ArcMenu Premium API 桥接实现
    │   ├── StandaloneImages.kt                # 独立模式 PNG 扫描与 dialogue-pack.zip 构建器
    │   ├── camera/
    │   │   ├── DialogueCamera.kt              # 虚拟镜头、发包拦截、滚轮与动作栏状态恢复
    │   │   └── DialogueLens.kt                # 伪装远端玩家实体与 Slowness III 级 FOV 模拟
    │   └── cinema/
    │       ├── ArcEffectCinematic.kt          # ArcEffectCinematic 过场条目与帧级播放驱动
    │       ├── CinemaCamera.kt                # Basic 相机样条曲线路径采样器
    │       ├── CinemaPassengers.kt            # PacketEvents 乘客挂载与无闪影切镜控制
    │       ├── FilmActor.kt                   # 录制演员姿态、步态、挥手与受伤状态重建
    │       ├── FilmDisplayAnchors.kt          # 客户端模组渲染相机锚点同步通道
    │       ├── FilmDraft.kt                   # Typewriter 暂存区草稿加载与引用解析器
    │       ├── FilmPreview.kt                 # 实时精剪会话主循环、Seek 与 Edit Effect 协调
    │       ├── FilmStudio.kt                  # Socket.IO 与插件频道注册、会话生命周期管理
    │       └── FilmTravel.kt                  # 远景镜头自动传送与持久化位置恢复
    └── resources/
        ├── layouts/arc-typewriter-dialogue.yml
        └── META-INF/licenses/                 # ArcMenu Community 许可与第三方声明
```

---

## 7. 常见问题排查（FAQ）

### Q1：触发 `Arc Spoken` / `Arc Option` 后界面没有弹出，或瞬间关闭？
请按以下顺序排查：
1. **玩家状态限制**：非创造/非旁观且无法飞行的玩家必须在**着地且未起跳/未滑翔**的状态下才能开启镜头；如果玩家正处于空中或正在打开 ArcMenu Premium 菜单，对话会被安全拒绝。
2. **布局校验失败**：查看服务端控制台是否有 `Cannot open dialogue layout '<布局ID>': ...` 警告。常见原因包括：
   - 布局 ID 不存在或包含大写字母/非法字符；
   - 布局中缺少必填的 `body` 文本元素；
   - 使用了 `Arc Option` 但布局中没有任何 `option-N` 文本元素；
   - 布局中包含了不支持的非平面元素（例如物品/方块/GIF 节点）。
3. **选项条件全部不满足**：对于 `Arc Option`，如果所有 `options` 的 `criteria` 对当前玩家都不成立，条目会直接结束而不显示空白选项框。

### Q2：独立模式下放入了自定义 PNG 图片，但游戏里报错或看不到图？
1. 确认图片放在 `plugins/Typewriter/Arc-Typewriter/images/` 下，且与布局 `image` 节点中的相对路径一致。
2. 检查文件名与路径是否全为小写且仅包含 `[a-z0-9_./-]`，且单张图片宽高**均不超过 256 像素**。
3. 放入或修改图片后需要**重载 Typewriter**，确认同级目录下生成了最新的 `dialogue-pack.zip`，并将其配置为服务器资源包或合并进你现有的资源包中分发给玩家。

### Q3：说话人名字为什么变成了小型大写字母（Small Caps），或者怎么关闭它？
这是由布局中 `speaker` 元素的示例文本自动决定的。默认布局示例为 `&6ᴛʜᴇ ᴀʀᴄʜɪᴠɪsᴛ`（包含 Unicode 小型大写字母），因此自动启用了 ASCII 字母转换。如需使用普通大小写，只需在布局中把 `speaker` 的 `content` 改为普通英文字母或中文（例如 `&6The Archivist` 或 `&6档案管理员`）即可。

### Q4：在 Typewriter 网页端点击 `Fine cut in game` 失败或报错？
请核对以下错误提示与对应原因：
- **`Connect using your in-game Typewriter session.`**：未使用游戏内 `/tw connect` 绑定的个人玩家会话连接网页面板。
- **`ArcMenu editor permission is required.`**：配对玩家缺少 `arcmenu.admin` 权限。
- **`Install the cinematic-capable ArcMenu Editor.`**：配对玩家客户端未安装支持过场预览的 ArcMenu Editor 模组（未注册 `arctypewriter:cinema` 通道）。
- **`Select a cinematic page` / `Cinematic page is unavailable`**：当前打开的不是 `cinematic` 页面，或草稿尚未同步到服务端暂存区。
- **`Your previous film camera is returning to its starting location.`**：上一次远景预览的归位传送尚未完成，请稍等片刻再重新打开。
- **`Save or discard the open Effect draft first.`**：当前有尚未保存的 Effect 编辑器草稿，请先在游戏内保存或放弃修改后再关闭预览或更换轨道片段。

### Q5：过场动画发布后，普通未装模组的玩家能看到 Effect 和录制演员吗？
**完全可以。** 仅管理员在进行可视化布局编辑与实时精剪时需要安装 Fabric 模组；普通玩家使用纯原版 Java 26.3 客户端（并加载服务器资源包以显示 Effect 所需图片/音频）即可正常观看完整的过场镜头、录制演员与 ArcMenu Effect。

### Q6：服务端启动时 Typewriter 拒绝加载 `Arc-Typewriter-0.1.0.jar`？
1. 确认服务端运行在 **Java 25** 与 **Paper 26.3**；
2. 确认 Typewriter 引擎版本号严格为 **`0.9.0-beta-177`**；
3. 确认 `plugins/` 下已安装 PacketEvents `2.14.0`，且 `plugins/Typewriter/extensions/` 中同时存在匹配版本的 `BasicExtension.jar`。
