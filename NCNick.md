# NCNick Wiki

> 中文昵称插件 · Minecraft 1.8 - 1.21.11 · Spigot / Paper
>
> 作者：**xiaotian_xt** · **Nice_Leo_**

---

## 📖 目录

| 页面 | 内容 |
|---|---|
| [1. 安装](#1-安装) | 前置条件、安装步骤、目录结构 |
| [2. 命令与权限](#2-命令与权限) | 玩家命令、管理命令、权限节点 |
| [3. 玩家使用流程](#3-玩家使用流程) | 设置昵称、选择颜色、购买 |
| [4. 配置详解](#4-配置详解) | 十个配置区块逐项说明 |
| [5. 字符集配置](#5-字符集配置) | Unicode 区间写法、常用字符集 |
| [6. 颜色系统](#6-颜色系统) | 纯色/渐变、价格、可用颜色 |
| [7. 数据库与驱动](#7-数据库与驱动) | SQLite/MySQL、驱动下载、离线部署 |
| [8. 实验性功能](#8-实验性功能) | 三个接管开关的用法与限制 |
| [9. 语言文件](#9-语言文件) | 三套语言、自定义、键说明 |
| [10. PlaceholderAPI](#10-placeholderapi) | 变量列表与用法示例 |
| [11. 故障排查](#11-故障排查) | 常见问题与排查步骤 |
| [12. 构建与源码](#12-构建与源码) | 编译、项目结构、测试 |
| [13. 许可](#13-许可) | GPL-3.0 的权利与义务、第三方组件 |

---

# 1. 安装

## 前置条件

| 项目 | 要求 |
|---|---|
| 服务端 | Spigot / Paper / 衍生核心 |
| 版本 | 1.8 - 1.21.11 |
| Java | 8 或更高 |

**可选依赖**（按需安装，不影响基础功能）：

| 插件 | 用途 | 不装的后果 |
|---|---|---|
| Vault + 经济插件 | 金币支付 | 金币选项不可用 |
| PlayerPoints | 点券支付 | 点券选项不可用 |
| PlaceholderAPI | 注册 `%ncnick_*%` 变量 | 变量不可用 |

> 若两个经济插件都不装，插件仍可运行，但只能通过**权限模式**免费设置昵称。

## 安装步骤

1. 下载 `NCNick-2.0.0.jar`
2. 放入服务端 `plugins/` 目录
3. 重启服务器（或使用支持热加载的工具）
4. 检查控制台，应看到类似输出：

```
[NCNick] 已启用 | 存储=SQLite | 版本=1.20.4-R0.1-SNAPSHOT(Paper) | 支付=金币+点券 | 字符集=4区间 | 唯一=开 | 42ms
```

## 目录结构

首次启动后自动生成：

```
plugins/NCNick/
├── config.yml              主配置（十区块）
├── lang/
│   ├── zh_CN.yml           简体中文
│   ├── zh_TW.yml           繁體中文
│   └── en_US.yml           English
├── lib/                    数据库驱动（首次使用时自动下载）
│   ├── mysql-connector-j-8.0.33.jar
│   └── sqlite-jdbc-3.45.3.0.jar
└── data.db                 SQLite 数据库（单服模式）
```

---

# 2. 命令与权限

## 玩家命令 `/nc`

| 命令 | 说明 | 所需权限 |
|---|---|---|
| `/nc` | 打开昵称主界面 | `ncnick.use` |
| `/nc set <昵称>` | 直接设置昵称（跳过 GUI 输入） | `ncnick.use` |
| `/nc color` | 打开颜色设置界面 | `ncnick.use` |
| `/nc remove` | 清除自己的昵称 | `ncnick.remove` |
| `/nc info` | 查看自己的昵称信息 | `ncnick.use` |
| `/nc help` | 查看帮助 | — |

**子命令别名**：

| 标准写法 | 也可写作 |
|---|---|
| `/nc` | `/nc open`、`/nc gui`、`/nc menu` |
| `/nc set` | `/nc create` |
| `/nc color` | `/nc colour` |
| `/nc remove` | `/nc clear`、`/nc delete` |
| `/nc info` | `/nc me` |

**命令别名**：`/ncnick`、`/nickname`、`/nick`

## 管理员命令 `/nca`

需要权限 `ncnick.admin`（默认仅 OP）。

| 命令 | 说明 |
|---|---|
| `/nca` | 打开玩家管理界面 |
| `/nca set <玩家> <昵称>` | 设置指定玩家昵称（**支持颜色代码**） |
| `/nca color <玩家> <颜色>` | 设置昵称颜色 |
| `/nca resetcolor <玩家>` | 重置昵称颜色为默认 |
| `/nca clear <玩家>` | 清除指定玩家昵称 |
| `/nca info <玩家>` | 查看玩家昵称详情 |
| `/nca list [页码]` | 列出所有已设置昵称的玩家（每页 10 条） |
| `/nca driver status` | 查看数据库驱动状态 |
| `/nca driver download [mysql\|sqlite]` | 强制重新下载驱动 |
| `/nca debug [on\|off]` | 切换调试模式（本次运行内有效） |
| `/nca reload` | 重载配置与语言文件 |

**子命令别名**：`/nca gui` = `/nca open` = `/nca menu`；`/nca resetcolor` = `/nca reset`；`/nca clear` = `/nca remove` = `/nca delete`

**命令别名**：`/ncnickadmin`

### 颜色参数的写法

`/nca color` 接受三种格式：

```bash
/nca color Steve &a          # 传统颜色代码
/nca color Steve &#FF5555    # 十六进制（1.16+ 真彩色）
/nca color Steve 红          # 中文色名
```

支持的中文色名：`红` `橙` `黄` `绿` `青` `蓝` `紫` `粉` `白` `灰` `黑`

## 权限节点

| 权限 | 默认 | 说明 |
|---|---|---|
| `ncnick.use` | 所有玩家 | 使用昵称功能（打开界面、设置昵称） |
| `ncnick.remove` | 所有玩家 | 清除自己的昵称 |
| `ncnick.color` | 所有玩家 | 使用自定义昵称颜色 |
| `ncnick.admin` | 仅 OP | 管理界面与全部管理命令 |

`ncnick.admin` 默认继承其余三个权限。

### ⚠️ 权限边界（重要）

| 角色 | 能否在昵称里写颜色代码 | 原因 |
|---|---|---|
| **玩家** | ❌ **不能** | 必须通过颜色 GUI 设置，避免滥用与写错 |
| **管理员** | ✅ **可以用** | `/nca set`、`/nca color` 直接支持颜色代码 |

玩家若在昵称中输入 `&a` 或 `§`，会被拒绝并提示"请使用颜色界面"。

### 权限配置示例

**LuckPerms**：

```bash
# 给玩家组授予基础昵称功能
/lp group default permission set ncnick.use true
/lp group default permission set ncnick.color true

# 给 VIP 组授予颜色权限（如果配置里开启了颜色权限要求）
/lp group vip permission set ncnick.color true
```

**若要让颜色需要权限**，修改 `config.yml`：

```yaml
validation:
  color:
    require-permission: true    # 默认 false
    permission: "ncnick.color"
```

---

# 3. 玩家使用流程

## 设置昵称

```
/nc
 ↓
点击「设置昵称」
 ↓
在聊天栏输入昵称（例如：小明）
 ↓
系统校验 → 通过
 ↓
支付方式选择界面
 ├── [权限免费]   ← 若拥有 ncnick.use 权限
 ├── [用金币购买]  ← 默认推荐
 └── [用点券购买]
 ↓
购买成功，昵称立即生效
```

### 校验规则

昵称会被逐项检查，任一不通过都会给出具体原因：

1. **非空** — 不能只输入空格
2. **不含颜色代码** — 玩家路径禁止（管理员例外）
3. **字符集白名单** — 默认只允许中文简繁
4. **长度限制** — 默认 1-10 个字符（按码点计数，颜色码不计）
5. **不与真实 ID 相同**
6. **不命中屏蔽词**
7. **全服唯一** — 归一化后不能与其他玩家重复

### 唯一性是如何判断的

比较前会做**归一化**，以下写法都会被判定为同一个昵称：

| 你的输入 | 会被视为重复于 |
|---|---|
| `§a小明` | `小明`（颜色代码被剥离） |
| `ABC` | `abc`（忽略大小写） |
| `ＡＢＣ` | `ABC`（全角转半角） |
| `小\u200B明` | `小明`（零宽字符被剥离） |
| `café`（NFC） | `cafe`+U+0301（NFD，组合字符归一） |

## 选择颜色

设置完昵称后才能设置颜色。

```
/nc → 点击「昵称颜色」
 ↓
第一层：选择 [纯色] 或 [渐变]
 ↓
第二层：
  纯色 → 从 16 种染料色中选 1 种 → 直接进入预览
  渐变 → 先选起始色 → 再选结束色 → 进入预览
 ↓
第三层：预览实际效果
 ├── 显示昵称在聊天栏的样子
 ├── [免费应用]    ← 若有权限
 ├── [用金币购买]
 └── [用点券购买]
 ↓
购买成功
```

### 为什么玩家不需要输入颜色代码

颜色通过界面选择，好处是：

- **不会写错** — 不需要知道 `&a` 和 `§a` 的区别
- **所见即所得** — 预览界面直接显示实际效果
- **渐变可行** — 手动写渐变颜色码几乎不可能
- **避免滥用** — 无法用 `&k`（乱码）等字符骚扰他人

## 清除昵称

```
/nc remove          → 清除自己的昵称
/nca clear <玩家>    → 管理员清除指定玩家（需要二次确认）
```

---

# 4. 配置详解

`config.yml` 分为十个区块。

## `config-version`

```yaml
config-version: 2
```

配置结构版本号，用于将来升级时判断是否需要迁移。**请勿手动修改。**

## `language`

```yaml
language: zh_CN     # zh_CN / zh_TW / en_US
```

选择语言文件。修改后 `/nca reload` 生效。

---

## 一、`validation` — 昵称字符规则

### 长度

```yaml
validation:
  min-length: 1      # 最短字数
  max-length: 10     # 最长字数
```

按**可见字符**计数（颜色代码不计入）。

### 字符集

```yaml
  charset:
    simplified-chinese:
      enabled: true
      ranges: [...]
```

详见 [第 5 章 字符集配置](#5-字符集配置)。

### 禁止字符

```yaml
  forbidden-chars: "&§<>\"'\\/|{}"
```

黑名单，**优先级高于字符集白名单**。默认禁止：

| 字符 | 为什么禁止 |
|---|---|
| `&` `§` | 颜色代码符号 |
| `<` `>` | 可能干扰聊天格式 |
| `"` `'` | 引号，可能干扰配置/命令解析 |
| `\` `/` | 路径分隔符 |
| `\|` | 管道符 |
| `{` `}` | **花括号**：昵称中的 `{}` 会在消息占位符替换时被二次展开 |

### 颜色代码限制

```yaml
  block-color-codes: true
```

- `true` — 玩家**不能**在昵称里写颜色代码，必须走颜色 GUI
- 管理员用 `/nca set` 时**不受此限制**

### 其他校验

```yaml
  block-same-as-realname: true    # 禁止昵称与真实 ID 相同
  blocked-words: []               # 屏蔽词列表，命中即拒绝
```

`blocked-words` 示例：

```yaml
  blocked-words:
    - "管理员"
    - "服主"
    - "admin"
```

不区分大小写，只要昵称**包含**该词就会被拒绝。

### 颜色权限

```yaml
  color:
    require-permission: false     # true = 需要权限才能用颜色
    permission: "ncnick.color"
    available-colors: all         # all 或数字（限制可选颜色数量）
```

---

## 二、`uniqueness` — 全服唯一

```yaml
uniqueness:
  enabled: true                    # 总开关
  ignore-color-codes: true         # 忽略颜色代码（推荐开启）
  ignore-case: true                # 忽略大小写
  ignore-spaces: false             # 忽略空格
```

| 配置 | 说明 |
|---|---|
| `ignore-color-codes: true` | `§a小明` 与 `§b小明` 视为重复 |
| `ignore-case: true` | `ABC` 与 `abc` 视为重复（对中文无影响） |
| `ignore-spaces: false` | 若开启，`小 明` 与 `小明` 视为重复 |

> 💡 无论怎么配置，插件都会做 **Unicode 归一化**（NFKC + 剥离零宽/组合字符），
> 这部分不可关闭，是防伪装的基础。

---

## 三、`modes` — 创建与购买

### 权限模式

```yaml
modes:
  permission:
    enabled: true
    permission: "ncnick.use"
    revoke-on-permission-lost: true
```

| 配置 | 说明 |
|---|---|
| `enabled` | 是否启用权限模式 |
| `permission` | 拥有此权限可免费设置 |
| `revoke-on-permission-lost` | `true` = 权限被移除后昵称自动隐藏 |

### 购买模式

```yaml
  purchase:
    enabled: true
    currency: both         # coins / points / both
```

| `currency` | 效果 |
|---|---|
| `coins` | 只能用金币 |
| `points` | 只能用点券 |
| `both` | **两种都展示，玩家自选**（推荐） |

### 价格

```yaml
    nickname:
      price-coins: 10000
      price-points: 1000
      extra-fee:
        enabled: true
        threshold: 5           # 超过 5 个字后加价
        per-char-coins: 2000   # 每超 1 字加 2000 金币
        per-char-points: 200

    color:
      solid:                   # 纯色
        price-coins: 5000
        price-points: 500
      gradient:                # 渐变（默认比纯色贵）
        price-coins: 15000
        price-points: 1500
```

**加价计算示例**（默认配置）：

```
昵称"小明"（2 字）    → 10000 金币（未超阈值，无加价）
昵称"测试昵称"（4 字）  → 10000 金币（未超阈值）
昵称"一二三四五六"（6 字）→ 10000 + 1×2000 = 12000 金币
昵称"一二三四五六七"（7 字）→ 10000 + 2×2000 = 14000 金币
```

### 修改是否重新计费

```yaml
    charge-on-modify: true    # true = 每次修改都要重新付费
```

---

## 四、`display` — 显示格式

这是控制**显示效果**的核心区块。

```yaml
display:
  custom-prefix: "#"                        # 自定义占位符字符串
  prefix-when-no-nickname: false            # 无昵称时是否仍显示前缀

  chat-format:     "{prefix}{nickname}"     # 聊天栏
  tab-format:      "{name}{prefix}{nickname}"  # TAB 列表
  nametag-format:  "{name}{prefix}{nickname}"  # 头顶

  fallback-to-vanilla: true                 # 无昵称时回退原版显示
```

### 三个可用变量

| 变量 | 含义 | 示例值 |
|---|---|---|
| `{name}` | 玩家真实 ID | `Steve` |
| `{nickname}` | 玩家昵称（含颜色） | `小明` |
| `{prefix}` | `custom-prefix` 的值 | `#` |

### 两种占位符模式

需求里的「两种占位符」就是通过格式字符串实现的：

**① 仅自定义（`#小明`）**

```yaml
  chat-format: "{prefix}{nickname}"
```
→ 聊天栏显示 `<#小明> 你好`

**② 原ID + 自定义（`Steve#小明`）**

```yaml
  tab-format: "{name}{prefix}{nickname}"
```
→ TAB 显示 `Steve#小明`

### 自定义分隔符

把 `custom-prefix` 改成其他字符即可：

```yaml
  custom-prefix: "·"      # → Steve·小明
  custom-prefix: " | "    # → Steve | 小明
  custom-prefix: ""       # → Steve小明（无分隔）
```

### 只想要昵称，不要原 ID

把 `{name}` 从格式里去掉：

```yaml
  tab-format: "{prefix}{nickname}"     # → #小明
```

> ⚠️ **头顶位置有平台限制**：即使去掉 `{name}`，原版玩家实体名仍会显示。
> 详见 [第 8 章](#头顶的原版-id-为什么去不掉)。

---

## 五、`chat` — 聊天栏样式

```yaml
chat:
  bold-name: false            # 是否给聊天名字加粗
```

### 名字包裹符号去哪了

配置里**刻意没有** `name-wrapper` 选项。

聊天格式由服务端或聊天插件决定（通常是 `<%1$s> %2$s`），
本插件只替换其中的「玩家名占位符 `%1$s`」，**不重写整个格式** ——
这样能保留 TAB、EssentialsX 等插件添加的前缀。

若插件再套一层包裹符号，会出现 `<#小明> ` 这类双重包裹。
需要改包裹符号，请改服务端或聊天插件的格式配置。

### 关于聊天格式里的颜色代码

**Bukkit 不会自动转换聊天格式里的 `&` 代码。**
如果服务端（`spigot.yml`）或聊天插件写了：

```yaml
format: '&7[&aVIP&7] &f%1$s &7» &f%2$s'
```

却不自己调用 `translateAlternateColorCodes`，玩家就会在聊天栏看到
字面的 `&7`、`&a` 而不是颜色。

**本插件会自动把整个聊天格式的 `&` 代码转换为 `§` 颜色**，
所以你可以放心地在服务端格式里直接写 `&` 代码。

> 这一步是安全的：
> - 已经转换过的 `§` 代码不受影响
> - 不像颜色代码的裸 `&`（如 `Tom & Jerry`）不会被误改
>   —— Bukkit 只处理 `&` 后跟合法颜色字符的情况

### 优先级说明

本插件用 `EventPriority.HIGH` 监听聊天事件，即**较晚**执行，
以确保能看到其他聊天插件处理后的格式。

> ⚠️ 若你同时用了聊天格式化插件，建议二选一：
> 要么让那个插件负责格式、本插件只提供 `%ncnick_*%` 变量，
> 要么关闭那个插件的聊天格式功能。

---

## 六、`experimental` — 实验性功能

详见 [第 8 章](#8-实验性功能)。

---

## 七、`storage` — 存储

```yaml
storage:
  type: sqlite            # sqlite / mysql
```

### SQLite（单服，默认）

```yaml
  sqlite:
    file: "data.db"
```

数据文件位于 `plugins/NCNick/data.db`。
已开启 WAL 模式提升并发性能，写入操作串行化避免 `database is locked`。

### MySQL（多服同步）

```yaml
  mysql:
    host: "127.0.0.1"
    port: 3306
    database: "minecraft"
    username: "root"
    password: ""
    table-prefix: "ncnick_"       # 只允许字母/数字/下划线
    use-ssl: false
    server-timezone: "Asia/Shanghai"
    pool-size: 6                  # 连接池大小
    connection-timeout: 8000      # 连接超时（毫秒）
    sync-interval: 5              # 跨服同步轮询间隔（秒）
```

插件会自动建表：

| 表 | 用途 |
|---|---|
| `{prefix}players` | 玩家昵称数据（`normalized` 列有唯一索引） |
| `{prefix}sync` | 跨服同步增量表 |

> **表名前缀会被强制过滤**：只保留字母、数字、下划线，超过 24 字符会报错并回退为默认值。

---

## 八、`driver` — 驱动下载

```yaml
driver:
  auto-download: true       # 是否自动下载
  warn-restart: true

  sources:                  # 按顺序尝试，失败自动降级
    - name: "阿里云镜像"
      url: "https://maven.aliyun.com/repository/public"
    - name: "腾讯云镜像"
      url: "https://mirrors.cloud.tencent.com/nexus/repository/maven-public"
    - name: "Maven 官方中央仓库"
      url: "https://repo1.maven.org/maven2"

  timeout: 15000            # 单源超时（毫秒）
  retries: 2                # 每源重试次数
  min-file-size: 10240      # 文件大小下限（防下到错误页面）

  artifacts:                # 驱动坐标（一般无需修改）
    mysql:
      group: "com.mysql"
      artifact: "mysql-connector-j"
      version: "8.0.33"
      file-name: "mysql-connector-j-8.0.33.jar"
      main-class: "com.mysql.cj.jdbc.Driver"
    sqlite:
      group: "org.xerial"
      artifact: "sqlite-jdbc"
      version: "3.45.3.0"
      file-name: "sqlite-jdbc-3.45.3.0.jar"
      main-class: "org.sqlite.JDBC"
```

### 网络慢怎么办

调小超时和重试次数：

```yaml
driver:
  timeout: 8000
  retries: 1
```

### 完全离线怎么办

```yaml
driver:
  auto-download: false
```

然后手动把驱动 jar 放进 `plugins/NCNick/lib/`，执行 `/nca reload`。

> ⚠️ **安全说明**：出于防止代码注入的考虑，插件**只加载文件名以已知驱动包名开头**的 jar。
> 其他文件名会被跳过并在控制台告警。

---

## 九、`performance` — 性能

```yaml
performance:
  permission-check-interval: 60    # 权限检查间隔（秒），0 = 关闭
  cache-refresh-ticks: 100         # 缓存刷新间隔（tick）
  write-queue-limit: 500           # 写库队列上限
```

`permission-check-interval` 用于权限模式：权限被移除后，插件多久检测一次并隐藏昵称。

---

## 十、`debug` — 调试

```yaml
debug:
  enabled: false          # 总开关，默认关闭
  log-sql: false          # SQL 相关日志
  log-cache: false        # 缓存相关日志
  log-packet: false       # 数据包相关日志
  log-validation: false   # 校验相关日志
```

关闭时零开销（提前返回）。

**临时开启**（不改配置）：

```bash
/nca debug on
```

> 注意：`/nca debug` 只在本次运行内有效，重启后恢复配置文件的值。

---

## 十一、`gui` — 界面外观

```yaml
gui:
  main-title: "&8昵称设置"
  color-title: "&8昵称颜色"
  fill-empty: true                              # 用玻璃板填充空槽位
  input-title: "&8输入昵称"
  input-placeholder: "<在此输入昵称>"
```

---

# 5. 字符集配置

## 工作原理

字符集用 **Unicode 码点区间**描述。插件在启动时把这些区间编译成
**合并排序后的区间表**，校验时用**二分查找**，性能稳定。

区间写法支持：

| 写法 | 含义 |
|---|---|
| `"\\u4E00-\\u9FFF"` | CJK 统一汉字基本区 |
| `"a-zA-Z"` | ASCII 字母 |
| `"0-9"` | 数字 |
| `"\\u00B7"` | 单个码点 |
| `" ._-"` | 逐个字符 |

一条配置里也可以用逗号写多个区间：`"\\u3040-\\u309F,\\u30A0-\\u30FF"`

## 内置字符类别

| 类别 | 默认 | 覆盖范围 |
|---|---|---|
| `simplified-chinese` | ✅ 开启 | CJK 基本区、扩展 A、兼容汉字、CJK 标点 |
| `traditional-chinese` | ✅ 开启 | 同上（繁简共用码点） |
| `latin` | ❌ 关闭 | `a-zA-Z` |
| `digits` | ❌ 关闭 | `0-9` |
| `kana` | ❌ 关闭 | 平假名、片假名 |
| `hangul` | ❌ 关闭 | 谚文音节、谚文字母 |
| `symbols` | ❌ 关闭 | 空格、`.`、`_`、`-`、间隔号 `·` |

## 常用配置方案

### 只允许中文（默认）

```yaml
charset:
  simplified-chinese:
    enabled: true
  traditional-chinese:
    enabled: true
```

### 允许中英文数字

```yaml
charset:
  simplified-chinese:
    enabled: true
  traditional-chinese:
    enabled: true
  latin:
    enabled: true
  digits:
    enabled: true
```

### 允许中文 + 日文

```yaml
charset:
  simplified-chinese:
    enabled: true
  traditional-chinese:
    enabled: true
  kana:
    enabled: true
```

### 允许更多生僻字（扩展 B 区）

默认**不包含**扩展 B 区（U+20000 以上），因为大部分场景用不到。
若需要（例如某些人名用字），手动添加：

```yaml
charset:
  simplified-chinese:
    enabled: true
    ranges:
      - "\\u4E00-\\u9FFF"
      - "\\u3400-\\u4DBF"
      - "\\uF900-\\uFAFF"
      - "\\u3000-\\u303F"
      - "\\u20000-\\u2A6DF"     # ← 新增：CJK 扩展 B 区
```

> 插件按**码点**遍历，扩展 B 区的字符（Java 中是代理对）会被正确识别为 **1 个字**，
> 不会被误算成 2 个字。

### 允许特定符号

```yaml
  extra-chars: "☆★♡♪"      # 始终生效，无论其他开关
```

## ⚠️ 全部关闭的后果

若所有类别都关闭且 `extra-chars` 为空，字符集为空 →
**任何玩家都无法设置昵称**。

插件检测到这种情况会在控制台输出警告：

```
[NCNick] 字符集为空！所有玩家都无法设置昵称。
[NCNick] 请在 config.yml 的 validation.charset 中至少启用一个字符类别（如 simplified-chinese）。
```

---

# 6. 颜色系统

## 三层 GUI 流程

### 第一层：选择类型

```
┌──────────────────────────────────┐
│           昵称颜色设置            │
│                                  │
│      [纯色]         [渐变]        │
│    为昵称设置      从起始色平滑    │
│    单一颜色        过渡到结束色    │
│                                  │
│   5000 金币         15000 金币    │
│   500 点券          1500 点券     │
└──────────────────────────────────┘
```

### 第二层：选择颜色

**纯色** → 从 16 种染料色中选 1 种，直接进入预览。

**渐变** → 先选起始色，再选结束色：

```
第一步：选择起始色
┌──────────────────────────────┐
│      渐变 - 选择起始色         │
│  [白][淡灰][灰][黑][棕][红]... │
│  颜色值：#FF5555              │
│  作为 起始色                  │
└──────────────────────────────┘
         ↓
第二步：选择结束色
┌──────────────────────────────┐
│      渐变 - 选择结束色         │
│  起始色：██████ 红色          │
│  [白][淡灰][灰][黑][棕][红]... │
│  作为 结束色                  │
└──────────────────────────────┘
```

### 第三层：预览与购买

```
┌──────────────────────────────────┐
│            效果预览               │
│                                  │
│   你的昵称将显示为：              │
│   ████ 小明                      │
│                                  │
│   在聊天栏中的效果：              │
│   <████ 小明> 你好！              │
│                                  │
│  [用金币购买] [用点券购买]         │
└──────────────────────────────────┘
```

## 可用的 16 种染料颜色

| 颜色名 | 十六进制 | 颜色名 | 十六进制 |
|---|---|---|---|
| 白色 | `#FFFFFF` | 黄绿色 | `#55FF55` |
| 淡灰色 | `#AAAAAA` | 绿色 | `#00AA00` |
| 灰色 | `#555555` | 青色 | `#55FFFF` |
| 黑色 | `#000000` | 淡蓝色 | `#55AAFF` |
| 棕色 | `#8B5A2B` | 蓝色 | `#5555FF` |
| 红色 | `#FF5555` | 紫色 | `#AA00AA` |
| 橙色 | `#FFAA00` | 品红色 | `#FF55FF` |
| 黄色 | `#FFFF55` | 粉红色 | `#FFAACC` |

## 渐变是如何渲染的

渐变**逐字符**插值着色：

```
输入：小明（起始色红色 #FF5555 → 结束色蓝色 #5555FF）

小 → #FF5555（起点）
明 → #5555FF（终点）

输入：一二三四五
一 → #FF5555
二 → #FF8080
三 → #FFAAAA
四 → #80AAFF  （示意）
五 → #5555FF
```

**长度影响**：昵称越长，渐变的过渡越平滑。

**版本差异**：
- 1.16+ 服务端 → 真彩色（`§x§R§R§G§G§B§B`）
- 1.8 - 1.15 → **自动降级**为最接近的传统 16 色

## 限制可用颜色数量

```yaml
validation:
  color:
    available-colors: 8      # 只展示前 8 种颜色（默认 all = 全部 16 种）
```

## 价格配置

```yaml
modes:
  purchase:
    color:
      solid:
        price-coins: 5000
        price-points: 500
      gradient:
        price-coins: 15000
        price-points: 1500
```

默认设计中**渐变比纯色贵**（近 3 倍），因为视觉效果更复杂。

若你希望渐变更便宜，直接改数字即可。插件在启动时会检查并给出提示：

```
[NCNick] 提示：渐变价格低于纯色价格，如需符合默认设计（渐变更贵）请调整 modes.purchase.color。
```

## 重置颜色

```
/nc color → 选择「重置为默认颜色」     ← 玩家自助
/nca resetcolor <玩家>                 ← 管理员操作
```

---

# 7. 数据库与驱动

## 单服模式（SQLite，默认）

```yaml
storage:
  type: sqlite
  sqlite:
    file: "data.db"
```

数据存于 `plugins/NCNick/data.db`。

**内置优化**：
- `PRAGMA journal_mode=WAL` — 提升读写并发
- `PRAGMA synchronous=NORMAL` — 平衡安全与性能
- `PRAGMA busy_timeout=5000` — 锁等待 5 秒，避免瞬时并发直接失败
- 写入操作串行化（`synchronized`），避免 `database is locked`

## 多服模式（MySQL）

```yaml
storage:
  type: mysql
  mysql:
    host: "127.0.0.1"
    port: 3306
    database: "minecraft"
    username: "root"
    password: "你的密码"
    table-prefix: "ncnick_"
    sync-interval: 5
```

### 跨服同步原理

```
服务器 A                    数据库                    服务器 B
   │                         │                          │
   │ 玩家设置昵称             │                          │
   ├──────写 players 表──────→│                          │
   ├──────写 sync 表─────────→│                          │
   │                         │                          │
   │                         │←──── 每 5 秒轮询 ─────────┤
   │                         │      (id > 游标)          │
   │                         ├──────返回增量记录─────────→│
   │                         │                          │
   │                         │              应用变更，刷新显示
```

`sync` 表记录每次变更，其他服务器按 `id` 递增拉取，实现增量同步。

### 自动建表

插件首次连接时会自动创建：

```sql
CREATE TABLE IF NOT EXISTS ncnick_players (
    uuid       VARCHAR(36) PRIMARY KEY,
    name       VARCHAR(16) NOT NULL,
    nickname   VARCHAR(64) NOT NULL,
    normalized VARCHAR(64) NOT NULL,          -- 唯一索引，兜底防重复
    color      VARCHAR(64) NULL,
    mode       VARCHAR(16) NOT NULL,
    updated_at BIGINT NOT NULL,
    UNIQUE KEY uk_normalized (normalized)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS ncnick_sync (
    id         BIGINT AUTO_INCREMENT PRIMARY KEY,
    uuid       VARCHAR(36) NOT NULL,
    name       VARCHAR(16) NOT NULL,
    nickname   VARCHAR(64) NOT NULL,
    color      VARCHAR(64) NULL,
    mode       VARCHAR(16) NOT NULL,
    updated_at BIGINT NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

> **升级旧表**：插件启动时会检查并自动补充缺失的列（`normalized`、`color`），
> 无需手动迁移。

## 驱动按需下载

### 为什么驱动不打包

| 方案 | jar 大小 |
|---|---|
| 驱动打包进 jar（1.x 做法） | **18.4 MB** |
| 按需下载（2.0.0） | **0.47 MB** |

SQLite 驱动单独就占 12.9 MB，MySQL 驱动 2.4 MB。
对只用单服的服务器来说，这些体积完全是浪费。

### 驱动存放位置

```
plugins/NCNick/lib/mysql-connector-j-8.0.33.jar
plugins/NCNick/lib/sqlite-jdbc-3.45.3.0.jar
```

### 下载流程

```
插件启动
   ↓
检查 lib/ 目录是否已有驱动
   ├── 有 → 直接加载
   └── 没有 → 按顺序尝试下载源
              ├── ① 阿里云镜像
              ├── ② 腾讯云镜像      ← 前一个超时/失败才降级
              └── ③ Maven 官方中央仓库
                   ↓
              校验文件（大小下限 + ZIP 魔数 + 主类存在性）
                   ↓
              原子移动到 lib/
                   ↓
              动态加载并注册
```

### 下载安全措施

| 措施 | 作用 |
|---|---|
| 协议白名单 | 只允许 http/https，阻断 `file://`、`jar://` |
| 内网地址阻断 | 解析主机名到 IP，拒绝回环、私有网段、链路本地、云元数据地址 |
| 禁止自动重定向 | 改为逐跳校验（最多 5 跳），防止 SSRF |
| 文件大小下限 | 防止把错误页面当成 jar |
| ZIP 魔数校验 | 确认是合法压缩包 |
| 主类存在性校验 | 用 `JarFile` 确认驱动类真的在包里 |
| 临时文件随机名 | 避免并发下载互相覆盖 |
| 原子移动 | 校验通过才落盘，避免半截文件污染 |

### 离线部署

```yaml
driver:
  auto-download: false
```

手动下载驱动 jar 放入 `plugins/NCNick/lib/`，然后 `/nca reload`。

**手动下载地址**（任选）：

```
https://maven.aliyun.com/repository/public/com/mysql/mysql-connector-j/8.0.33/mysql-connector-j-8.0.33.jar
https://maven.aliyun.com/repository/public/org/xerial/sqlite-jdbc/3.45.3.0/sqlite-jdbc-3.45.3.0.jar
```

### 查看驱动状态

```bash
/nca driver status
```

输出示例：

```
===== 数据库驱动状态 =====
- mysql (mysql-connector-j-8.0.33.jar): 已就绪
- sqlite (sqlite-jdbc-3.45.3.0.jar): 缺失
目录: /srv/minecraft/plugins/NCNick/lib
```

### 强制重新下载

```bash
/nca driver download           # 下载全部
/nca driver download sqlite    # 只下载 SQLite
```

---

# 8. 实验性功能

## 这是什么

NCNick 默认通过**记分板队伍**和 **setPlayerListName** 来显示昵称。
但如果服务器装了多个显示类插件（TAB、ProtocolLib、聊天格式化插件等），
可能出现"各显示一套"的混乱。

实验性功能提供另一种思路：**直接接管原版显示内容的替换**，
而不是新增一套并行显示。

## 三个接管开关

```yaml
experimental:
  enabled: false          # 总开关

  tab:
    enabled: false
    mode: name-nickname

  nametag:
    enabled: false
    mode: name-nickname

  chat:
    enabled: false
    mode: name-nickname
```

| 开关 | 接管位置 | 实现方式 |
|---|---|---|
| `tab` | 原版 TAB 列表 | `player.setPlayerListName()` |
| `nametag` | 原版头顶悬浮 ID | 记分板队伍前缀/后缀 |
| `chat` | 原版聊天栏 | 聊天事件格式替换 |

## 两种显示模式

每个开关可**独立**选择模式：

| 模式 | 效果 |
|---|---|
| `full` | ① 全自定义 —— 只显示昵称 |
| `name-nickname` | ② 原 ID + 自定义 —— `Steve#小明` |

## 总开关的级联

```
experimental.enabled: false
        ↓
三个子开关全部失效（无论各自设成什么）
```

## 使用建议

### 场景一：只装了 NCNick

**保持全部关闭**（默认）。

### 场景二：装了 TAB 插件

TAB 插件通常自己管理 TAB 列表和头顶。
建议**只开启 `chat`**，让 NCNick 管聊天，TAB 管列表和头顶。

### 场景三：希望完全由 NCNick 控制

```yaml
experimental:
  enabled: true
  tab:
    enabled: true
  nametag:
    enabled: true
  chat:
    enabled: true
```

> ⚠️ 此时请**关闭其他显示类插件的对应功能**，否则会互相覆盖。

## 头顶的原版 ID 为什么去不掉

这是**平台限制**，不是插件缺陷。

原版头顶名字的结构：

```
┌─────────────┬─────────────────┬─────────────┐
│  队伍前缀    │   玩家实体名      │  队伍后缀    │
│  (可设置)    │   (无法移除)      │  (可设置)    │
└─────────────┴─────────────────┴─────────────┘
```

Bukkit 的记分板 API 只能设置**前缀**和**后缀**，
中间的「玩家实体名」无法通过 API 移除。

因此：

| 模式 | 头顶实际显示 | 是否符合预期 |
|---|---|---|
| `name-nickname` | `Steve#小明` | ✅ 完全符合 |
| `full` | `Steve小明` | ⚠️ 原 ID 仍在 |

**解决方案**：若需要真正只显示昵称，使用 `experimental.tab`
（TAB 位置没有这个限制，因为 `setPlayerListName` 可以完全覆盖原名）。

插件启动时会输出一次提示：

```
[NCNick] 头顶显示限制：原版玩家 ID 无法通过记分板 API 隐藏，
因此 experimental.nametag.mode=full 在头顶实际显示为「原ID+昵称」。
如需真正只显示昵称，请使用 TAB 位置（experimental.tab）或安装支持数据包层的插件。
```

## 数据包模式（预留）

```yaml
experimental:
  packet-mode: auto          # auto / packetevents / none
```

当前版本统一通过 **Bukkit 原生 API** 完成替换，不依赖 PacketEvents。

- `packet-mode` 保留供将来扩展
- 设置 `packetevents` 但未安装该插件时，会给出提示并继续用 API 模式
- 插件**不会**谎报使用了数据包层

## 1.19+ 聊天适配

Paper 1.19+ 改用 `AsyncChatEvent`，旧的 `AsyncPlayerChatEvent` 不再派发。
插件会自动检测并反射注册适配器：

```
[NCNick] 已适配 1.19+ 聊天事件（AsyncChatEvent）
```

实现要点：

- **反射注册**，不产生编译期依赖（1.8 API 里没有这个类）
- 通过 `ChatRenderer` 替换显示名，**保留玩家消息内容**
- 1.8 - 1.18 继续使用 `AsyncPlayerChatEvent`

> ⚠️ Paper 的 `renderer` 是**单值字段**，本插件设置的渲染器会覆盖
> 其他插件写入的显示名。若你用了聊天格式化插件，建议二选一。

---

# 9. 语言文件

## 三套内置语言

```
plugins/NCNick/lang/
├── zh_CN.yml    简体中文
├── zh_TW.yml    繁體中文
└── en_US.yml    English
```

切换语言：

```yaml
# config.yml
language: zh_TW
```

然后 `/nca reload`。

## 语言文件结构

```yaml
prefix: "&7[&b昵称&7]&r "      # 消息前缀

msg:                # 通用消息
  no-permission: "..."
  not-player: "..."

validate:           # 校验相关
  invalid-length: "&c昵称长度需在 &e{min} &c- &e{max} &c个字符之间..."
  duplicate: "&c昵称 &e{nickname} &c已被其他玩家使用..."

purchase:           # 购买相关
  set-success: "..."
  not-enough-coins: "..."

remove:             # 删除相关
admin:              # 管理员消息
help:               # 帮助文本
color:              # 颜色 GUI（标题 + 物品名 + lore）
admin-gui:          # 管理 GUI
experimental:       # 实验性功能提示
driver:             # 驱动下载提示
pay:                # 支付选择界面
```

## 颜色代码

语言文件支持：

| 写法 | 效果 |
|---|---|
| `&a` `&c` `&6` ... | 传统 16 色 |
| `&l` `&o` `&n` ... | 加粗、斜体、下划线 |
| `&#FF5555` | 十六进制真彩色（1.16+） |
| `&r` | 重置 |

## 占位符变量

用 `{变量名}` 表示，插件会替换成实际值：

| 变量 | 出现在 | 含义 |
|---|---|---|
| `{player}` | 管理员消息 | 目标玩家名 |
| `{nickname}` | 校验消息 | 昵称 |
| `{display}` | 成功消息 | 完整显示名 |
| `{price}` | 购买消息 | 价格 |
| `{balance}` | 购买消息 | 余额 |
| `{min}` `{max}` | 长度消息 | 长度范围 |
| `{length}` | 长度消息 | 实际长度 |
| `{chars}` | 字符消息 | 非法字符 |
| `{word}` | 屏蔽词消息 | 命中的词 |
| `{permission}` | 权限消息 | 权限节点 |
| `{color}` | 颜色消息 | 颜色描述 |
| `{error}` | 重载失败 | 错误信息 |

> 💡 **不要删除变量**，否则对应内容会显示为空或字面量。

## 自定义示例

### 修改消息前缀

```yaml
prefix: "&8[&6NCNick&8] &r"
```

### 修改特定消息

```yaml
validate:
  duplicate: "&c这个名字有人用啦，换一个吧～"
```

### 添加帮助行

```yaml
help:
  entry-custom: "&e/nc vote &7- 给昵称投票"
```

然后在代码中调用（需要改插件源码）。

## 缺失键的回退机制

若你的语言文件缺少某个键，插件会：

1. 先查用户语言文件
2. 找不到 → 查**内置默认**（jar 内的同语言文件）
3. 还找不到 → 显示键名本身（便于排查）

## 多语言切换建议

若你想同时支持多种语言，需要配合其他插件（如 PlaceholderAPI 的条件判断）。
本插件的 `language` 是**全局设置**，对所有玩家生效。

---

# 10. PlaceholderAPI

安装 PlaceholderAPI 后，插件会自动注册以下变量。

| 变量 | 返回 | 无昵称时 |
|---|---|---|
| `%ncnick_nickname%` | 昵称（**含颜色**） | 空字符串 |
| `%ncnick_raw%` | 昵称（**纯文本**，无颜色） | 空字符串 |
| `%ncnick_name%` | 玩家真实 ID | 玩家真实 ID |
| `%ncnick_display%` | 完整显示名（如 `Steve#小明`） | 玩家真实 ID |
| `%ncnick_color%` | 昵称颜色十六进制（如 `#FF5555`） | 空字符串 |
| `%ncnick_hasnick%` | `true` / `false` | `false` |
| `%ncnick_prefix%` | `custom-prefix` 的值（如 `#`） | — |

别名：`%ncnick_raw%` = `%ncnick_rawnickname%`；`%ncnick_display%` = `%ncnick_fullname%`；`%ncnick_hasnick%` = `%ncnick_has%`

## 使用示例

### 在 TAB 插件中显示昵称

```yaml
# TAB 插件配置
tablist-name: "%ncnick_display%"
```

### 在聊天格式中

```yaml
# 其他聊天插件配置
format: "%ncnick_nickname% &7» &f{message}"
```

### 在计分板中

```yaml
lines:
  - "&7昵称: %ncnick_nickname%"
  - "&7颜色: %ncnick_color%"
```

### 条件判断

```yaml
# 若已有昵称显示昵称，否则显示真实 ID
display: "%ncnick_display%"
```

### 判断是否设置过昵称

```
%ncnick_hasnick%
```
返回 `true` 或 `false`，可用于其他插件的条件逻辑。

> **性能提示**：`%ncnick_*%` 变量如果被 TAB 插件每 tick 渲染，
> 会频繁调用。插件已内置**权限判定缓存**来降低开销，
> 但建议不要把变量放在每 tick 刷新的位置。

---

# 11. 故障排查

## 插件没有启用

**检查控制台**，找 `[NCNick]` 开头的行。

### "存储初始化失败"

```
[NCNick] 存储初始化失败: SQLite 驱动未加载...
```

**原因**：驱动文件缺失或无法加载。

**排查步骤**：

1. 检查 `plugins/NCNick/lib/` 目录是否存在且非空
2. 执行 `/nca driver status` 查看状态
3. 若显示"缺失"，手动下载驱动放入该目录
4. `/nca reload`

### "驱动下载失败，请检查网络"

**原因**：三个下载源都连不上。

**解决**：

1. 检查服务器能否访问外网
2. 手动下载驱动放入 `plugins/NCNick/lib/`
3. 或调小超时：`driver.timeout: 8000`

## 昵称不显示

### 检查清单

| 检查项 | 怎么看 |
|---|---|
| 玩家是否设置了昵称 | `/nc info` |
| 权限是否有效 | `/nc info` 会显示来源（权限/购买） |
| 是否被其他插件覆盖 | 尝试开启 `experimental` 对应开关 |
| 昵称是否超长 | 看控制台是否有 `IllegalArgumentException` |

### 可能的原因

**① 被 TAB 插件覆盖**

TAB 插件接管了 TAB 列表和头顶。解决方案：

- 在 TAB 插件里使用 `%ncnick_display%` 变量，**或**
- 开启 NCNick 的 `experimental.tab` 和 `experimental.nametag`，并在 TAB 插件里关闭对应功能

**② 权限模式下的权限失效**

若 `revoke-on-permission-lost: true`，权限被移除后昵称会自动隐藏。
检查玩家权限：`/lp user <玩家> permission check ncnick.use`

**③ 1.8-1.12 上昵称过长**

1.8-1.12 的 TAB/头顶有 16 字符硬限制（含颜色码）。
渐变昵称每个字符都带颜色码，很容易超限。

插件已经做了双重截断（可见长度 + 原始长度），但**渐变在旧版本上能显示的字符数会很少**。
建议在 1.8-1.12 上：
- 调小 `validation.max-length`
- 或使用纯色而非渐变

## 中文昵称设置后变成乱码

**原因**：MySQL 数据库字符集不是 `utf8mb4`。

**解决**：

```sql
ALTER DATABASE minecraft CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
ALTER TABLE ncnick_players CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

插件建表时已指定 `utf8mb4`，但**已有的数据库**需要手动改。

## 提示"昵称包含不允许的字符"

**原因**：默认字符集只允许中文简繁。

**解决**：在 `config.yml` 中开启需要的类别：

```yaml
validation:
  charset:
    latin:
      enabled: true
    digits:
      enabled: true
```

## 玩家无法设置昵称（所有人都不行）

**原因**：字符集为空。

**检查**：`validation.charset` 下是否所有 `enabled` 都是 `false`，且 `extra-chars` 为空。

**解决**：至少开启一类（推荐 `simplified-chinese`）。

## 提示"昵称已被其他玩家使用"但其实没人用

**可能原因**：归一化后与其他昵称重复。

例如已有玩家昵称是 `小明`，你想设置 `小明 `（带空格）或 `小明`（含零宽字符），
都会被判定为重复。

**排查**：`/nca list` 查看所有已用昵称。

## 重载后配置没生效

`/nca reload` 能重载：

- ✅ `config.yml` 全部内容
- ✅ 语言文件
- ✅ 调试开关
- ✅ 实验性功能
- ✅ 定时任务间隔
- ✅ 驱动坐标定义

**不能**重载：

- ❌ 存储类型（`sqlite` ↔ `mysql`）—— 需要**重启服务器**
- ❌ 已建立的数据库连接

若改了存储类型，控制台会提示：

```
[NCNick] 存储类型已由 sqlite 变更为 mysql（当前运行 SQLite），需重启服务器才能切换。
```

## 如何获取详细日志

```bash
/nca debug on
```

或在配置中永久开启：

```yaml
debug:
  enabled: true
  log-sql: true          # 想看数据库问题时开启
  log-validation: true   # 想看校验过程时开启
  log-cache: true        # 想看缓存更新时开启
  log-packet: true       # 想看数据包/聊天替换时开启
```

然后重现问题，把日志中的 `[DEBUG/xxx]` 行提供给开发者。

## 性能问题

若服务器 TPS 下降，检查：

1. **TAB 插件是否每 tick 查询 `%ncnick_*%`**
   变量本身有缓存，但高频查询仍有开销。

2. **`permission-check-interval` 是否太短**

   ```yaml
   performance:
     permission-check-interval: 60    # 不要低于 10 秒
   ```

3. **MySQL 模式下的 `sync-interval`**

   ```yaml
   storage:
     mysql:
       sync-interval: 5               # 多服才需要调小
   ```

4. **开启调试模式下性能会下降**，排查完记得关闭。

---

# 12. 构建与源码

## 环境要求

| 项目 | 要求 |
|---|---|
| JDK | 8 或更高 |
| Maven | 3.6+ |

## 编译

```bash
git clone <仓库地址>
cd NCNick
mvn clean package
```

产物：`target/NCNick-2.0.0.jar`

## 依赖说明

| 依赖 | 作用域 | 是否打包 |
|---|---|---|
| spigot-api 1.8.8 | provided | ❌ |
| HikariCP 4.0.3 | compile | ✅（relocate 到 `com.ncnick.libs.hikari`） |
| slf4j-api | compile | ✅（relocate） |
| mysql-connector-j | **provided** | ❌ **运行时下载** |
| sqlite-jdbc | **provided** | ❌ **运行时下载** |
| VaultAPI | provided | ❌ |
| PlaceholderAPI | provided | ❌ |

> **注意**：两个数据库驱动是 `provided`，且 shade 配置里有 `artifactSet/excludes` 双保险，
> 确保**绝不会**被打进 jar。

## 项目结构

```
src/main/java/com/ncnick/
├── NCNick.java                    插件主类
├── ConfigManager.java             配置读取
├── command/
│   ├── PlayerCommand.java         /nc
│   └── AdminCommand.java          /nca
├── config/
│   └── LangManager.java           语言文件管理
├── driver/                        数据库驱动模块
│   ├── DriverArtifact.java        驱动坐标定义
│   ├── DriverSource.java          下载源定义
│   ├── DriverDownloader.java      下载（三源降级 + 安全校验）
│   ├── DriverClassLoader.java     动态加载 + DriverShim
│   └── DriverManagerImpl.java     统一管理
├── experimental/
│   └── ExperimentalManager.java   实验性功能
├── gui/
│   ├── GuiUtil.java               界面工具
│   ├── GuiManager.java            界面总管理 + 支付选择
│   ├── MainGui.java               主界面
│   ├── admin/AdminGui.java        管理界面
│   └── color/
│       ├── ColorGui.java          颜色三层界面
│       └── ColorPalette.java      16 种染料色
├── hook/
│   ├── VaultHook.java             金币（反射）
│   ├── PlayerPointsHook.java      点券（反射）
│   └── PlaceholderHook.java       PAPI 变量
├── listener/
│   ├── PlayerListener.java        GUI 点击 / 进出 / 聊天输入
│   ├── ChatListener.java          1.8-1.18 聊天
│   └── ModernChatAdapter.java     1.19+ 聊天（反射）
├── manager/
│   ├── NickManager.java           核心业务逻辑
│   ├── DisplayManager.java        TAB / 头顶显示
│   └── ValidateResult.java        校验结果
├── model/
│   ├── NickData.java              昵称数据
│   ├── ColorPreset.java           颜色定义
│   ├── NickMode.java              来源模式
│   ├── PayType.java               支付方式
│   └── SyncEntry.java             同步记录
├── storage/
│   ├── Storage.java               存储接口
│   ├── MySQLStorage.java          MySQL 实现
│   └── SQLiteStorage.java         SQLite 实现
├── task/
│   ├── SyncTask.java              跨服同步
│   └── PermissionCheckTask.java   权限检查
└── util/
    ├── Msg.java                   颜色/渐变/占位符
    ├── CharsetFilter.java         字符集校验
    ├── NicknameNormalizer.java    Unicode 归一化
    ├── VersionUtil.java           版本探测
    └── Debug.java                 调试日志
```

## 测试

项目附带测试套件，可一键运行：

```bash
cd tests
run-all-tests.cmd
```

覆盖内容：

| 测试 | 断言数 | 验证内容 |
|---|---|---|
| `FillTest` | 14 | 占位符替换（含防二次展开） |
| `CharsetTest` | 36 | 字符集（简繁中文、代理对、禁止字符） |
| `NormalizerTest` | 28 | Unicode 归一化（各类伪装绕过） |
| `ColorTest` | 52 | 颜色序列化、渐变、颜色码解析 |
| `RendererLookupTest` | 10 | 聊天渲染器方法查找逻辑 |
| `TruncateTest` | 15 | 长度截断与 1.8 原始长度限制 |
| `ClassLoaderVisibilityTest` | 5 | 类加载器可见性（驱动加载） |
| `selfcheck.py` | 134 | 需求覆盖 + 安全 + YAML 合法性 |

**合计 294 项断言。**

## 版本兼容策略

| 策略 | 说明 |
|---|---|
| 编译目标 | 锁定 **1.8.8 API**，任何 1.9+ API 都会编译失败 |
| 高版本特性 | 全部通过**反射探测**，失败则降级 |
| 不声明 api-version | 声明 `1.13` 会导致 1.8-1.12 拒绝加载 |
| 材质兼容 | `GuiUtil.material(modern, legacy)` 双名称查找 |
| 颜色降级 | 1.16 以下十六进制自动转最近的传统色 |
| 聊天事件 | 1.8-1.18 用旧事件，1.19+ 反射注册新事件 |

## 安全性设计

| 层面 | 措施 |
|---|---|
| SQL | 全 `PreparedStatement`；表名/列名标识符白名单 |
| 驱动下载 | 协议白名单 + 内网阻断 + 逐跳重定向校验 |
| 类加载 | 只加载文件名匹配已知驱动包的 jar |
| 路径 | SQLite 文件名白名单 + 绝对路径二次确认 |
| GUI | 管理视图权限门禁 + 服务端上下文记录目标 |
| 占位符 | 单次扫描，防二次展开 |
| 数据一致性 | 先落库再更新缓存，冲突时如实反馈 |
| 日志 | 过滤控制字符，防日志注入 |

---

# 13. 许可

本项目采用 **GNU General Public License v3.0**（GPL-3.0）。

```
Copyright (C) 2025 xiaotian_xt, Nice_Leo_

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```

完整条款见插件包根目录的 `LICENSE` 文件（GPL-3.0 原文，553 行）。

## 这意味着什么

### 你可以

| 权利 | 说明 |
|---|---|
| ✅ 自由使用 | 在任何服务器上使用，包括商业服务器 |
| ✅ 自由修改 | 按需修改源码 |
| ✅ 自由分发 | 把插件或修改版分享给他人 |
| ✅ 收费分发 | 可以就分发行为收取费用（但须提供源码） |

### 你必须

| 义务 | 说明 |
|---|---|
| ⚠️ **开源衍生作品** | 修改后发布的版本**必须**同样以 GPL-3.0 授权 |
| ⚠️ **提供源代码** | 分发时须提供完整源码（或给出获取途径） |
| ⚠️ **保留版权声明** | 不得移除原作者版权信息与许可声明 |
| ⚠️ **标明修改** | 修改过的文件须注明已修改 |

### 你不能

| 限制 | 说明 |
|---|---|
| ❌ 闭源二次开发 | 不能把修改版做成闭源插件发布 |
| ❌ 附加限制 | 不能对下游用户施加 GPL 之外的额外限制 |

> 💡 **一句话总结**：GPL-3.0 是**传染性**（copyleft）许可证。
> 你可以免费用、随便改，但**改了再发布就必须开源**。

## 对服主的说明

**在服务器上使用本插件不构成"分发"**，因此：

- 你**不需要**公开自己服务器的配置
- 你**不需要**因为用了这个插件而开源任何东西
- 你可以自由地在商业服务器上使用

只有在**分发插件本身**（或它的修改版）时，才触发开源义务。

## 第三方组件许可

本插件打包了以下第三方库（已 relocate 到 `com.ncnick.libs.*` 命名空间）：

| 组件 | 版本 | 许可 |
|---|---|---|
| HikariCP | 4.0.3 | Apache License 2.0 |
| slf4j-api | 1.7.36 | MIT License |

**数据库驱动不打包**，由插件在运行时按需下载，各自遵循其原始许可：

| 驱动 | 许可 |
|---|---|
| mysql-connector-j | GPL-2.0 with Universal FOSS Exception |
| sqlite-jdbc | Apache License 2.0 |

---

## 相关文档

- **README** —— 快速上手
- **发行说明** —— 2.0.0 版本变更
- **验证报告** —— 交付前的验证证据

## 获取帮助

遇到问题时请提供：

1. 服务端类型与版本（`/version` 输出）
2. NCNick 版本
3. `/nca debug on` 后的详细日志
4. 复现步骤

---

*NCNick · 作者 xiaotian_xt · Nice_Leo_*
