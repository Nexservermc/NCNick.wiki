# 1. 安装与升级

[← 返回目录](./Home.md)

---

## 环境要求

| 项 | 要求 |
| --- | --- |
| 服务端 | Spigot / Paper / 衍生核心 |
| Minecraft | **1.8 ~ 最新**（单 jar 兼容） |
| Java | 8+ |

## 可选依赖

| 插件 | 作用 |
| --- | --- |
| Vault + 经济插件（XConomy / EssentialsX Economy 等） | 金币购买 |
| PlayerPoints | 点券购买 |
| PlaceholderAPI | `%ncnick_*%` 变量 |
| PacketEvents / TAB / ProtocolLib | 软依赖，探测到则利用，未装不影响 |

> 所有依赖都是**软依赖**。插件在未安装它们时仍能正常加载，相关功能自动隐藏或降级。

---

## 安装步骤

1. 将 `NCNick-2.0.0.jar` 放入服务端的 `plugins/` 目录
2. 启动服务器
   - 首次启动会在 `plugins/NCNick/lib/` 自动下载数据库驱动
   - 首次启动会释放全部默认配置文件与语言文件
3. 观察控制台启动摘要，确认存储类型、驱动状态、钩子（Vault/PAPI）状态
4. 玩家 `/nc`、管理员 `/nca` 开始使用

---

## 目录结构

```text
plugins/NCNick/
├── config.yml         主配置（版本、语言、功能总开关、冷却）
├── validation.yml     昵称校验（字符集、长度、屏蔽词、唯一性）
├── economy.yml        经济（价格、支付方式、权限模式）
├── display.yml        显示格式（聊天/TAB/头顶/占位符）
├── storage.yml        存储与驱动下载
├── experimental.yml   实验性功能
├── gui.yml            界面外观
├── debug.yml          调试
├── lang/              语言文件（首次启动释放 30 种）
│   ├── zh_CN.yml
│   └── ...
├── lib/               数据库驱动（自动下载或手动放入）
│   ├── mysql-connector-j-8.0.33.jar
│   └── sqlite-jdbc-3.45.3.0.jar
└── data.db            SQLite 数据文件（使用 SQLite 时生成）
```

---

## 离线部署

服务器无法联网时：

1. 编辑 `storage.yml`，把 `driver.auto-download` 设为 `false`
2. 手动下载所需驱动，放入 `plugins/NCNick/lib/`：
   - MySQL：`mysql-connector-j-8.0.33.jar`
   - SQLite：`sqlite-jdbc-3.45.3.0.jar`
3. 执行 `/nca driver status` 确认已就绪，或 `/nca reload`

---

## 从 1.x 升级

> ⚠️ **这是最容易出问题的地方，请务必阅读。**

1.x 把所有配置塞在一个 `config.yml` 里（含 `storage:` 段）。2.0 拆成了多个文件，其中 `storage.yml` **默认是 sqlite**。

### 会发生什么

如果你原来用 **MySQL**，升级后不改配置，插件会：
- 按默认去读一个**全新的空 `data.db`**
- 现象是"昵称数据全没了"
- 但数据其实还在你的 MySQL 里

### 如何处理

插件已内置**自动迁移**：仅当 `storage.yml` 是本次启动**新建**的，才会尝试把旧 `config.yml` 里的 `storage:` 段搬过来，并打印日志：

```text
已从旧 config.yml 迁移存储设置 -> storage-type: mysql
继续使用 MySQL（127.0.0.1:3306/minecraft）
```

**若你已经在旧配置基础上手动改过 `storage.yml`，迁移不会覆盖它。** 此时请手动核对：

```yaml
# storage.yml
storage-type: mysql     # ← 确认这里是你想要的
mysql:
  host: "你的主机"
  database: "你的库"
  username: "用户名"
  password: "密码"
```

改完**重启服务器**（`storage-type` 不支持热重载）。

### 其他 1.x → 2.0 变化

- 配置拆分为 8 个文件（见上文目录结构）
- 数据库驱动不再打包进 jar，改为自动下载
- 新增 `economy.yml` 中**昵称与颜色独立**的 `currency` 配置
- 新增实验性接管、30 种语言