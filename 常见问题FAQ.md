# 13. 常见问题 FAQ

[← 返回目录](./Home)

---

## 安装/启动

### Q：升级后昵称数据全没了？

**最常见原因：从 1.x 升级，`storage.yml` 默认是 sqlite，而数据在 MySQL。**

1. 检查控制台是否有迁移日志（`已从旧 config.yml 迁移存储设置 -> storage-type: mysql`）
2. 若没有，手动打开 `storage.yml`，把 `storage-type` 改为 `mysql` 并填好连接参数
3. **重启服务器**（存储类型不支持热重载）

数据其实还在你的 MySQL 里，切回去即可。

### Q：控制台提示"无法获取 mysql 数据库驱动，插件将停用"？

1. 检查服务器能否访问外网（默认从阿里云/腾讯云/官方下载）
2. 离线服务器：手动下载驱动放入 `plugins/NCNick/lib/`，并设 `driver.auto-download: false`
3. `/nca driver status` 查看驱动状态
4. `/nca driver download` 强制重新下载

### Q：1.8 服务器加载不了插件？

本插件**刻意不声明** `api-version`，以便 1.8-1.12 服务端也能加载。若你自行修改了 jar，请勿添加 `api-version: 1.13`，否则 1.8-1.12 会拒绝加载。

---

## 显示问题

### Q：头顶显示了两个名字（`SteveSteve#小明`）？

`display.yml` 的 `format.nametag` 里写了 `{name}`。原版头顶的"玩家实体名"无法移除，模板里再写 `{name}` 就会重复。改成只写 `{prefix}{nickname}`。

### Q：TAB 里昵称变成了 `Steve#小明` 两个名字？

这是**模式②**（原ID+昵称）。想要只显示昵称，把 `format.tab` 改为 `{prefix}{nickname}`。

### Q：渐变昵称不显示 / 报 `IllegalArgumentException`？

1.8-1.12 的长度上限按**原始长度（含颜色码）**计算，渐变每字符都带颜色码极易超限。插件已做双重截断，正常不会出现。若仍出现，请确认使用的是最新版本。

### Q：聊天栏显示字面的 `&7` 代码？

插件会把整个聊天格式的颜色代码一起转换，正常不会出现。若仍出现，可能是其他聊天插件在 NCNick **之后**覆盖了格式。尝试调整插件加载顺序或该插件的优先级。

### Q：改完配置没生效？

多数配置支持 `/nca reload`。但 **`storage-type` 必须重启**。

---

## 昵称/校验

### Q：玩家设置昵称提示"含有不允许的字符"？

默认只允许简繁中文。要允许英文/数字/符号，在 `validation.yml` 的 `charset` 中启用对应类别（`latin` / `digits` / `symbols`）。

### Q：两个看起来一样的昵称都能设置？

插件已做 Unicode NFKC 归一化 + 剥离零宽字符。若仍能重复，检查 `uniqueness.enabled` 是否为 `true`，以及数据库 `normalized` 列的 UNIQUE 索引是否存在。

### Q：管理员设置昵称能带颜色，玩家不能？

这是设计：玩家必须走颜色 GUI；管理员 `/nca set` 允许直接写颜色代码。字符集/长度/屏蔽词对管理员仍生效（除拥有 bypass 权限）。

---

## 经济

### Q：装了 Vault 但显示"仅权限模式（未装经济插件）"？

启动摘要在钩子初始化之后打印，正常不会误报。若确实如此，确认装了 Vault **且**装了具体经济插件（XConomy / EssentialsX Economy 等）。Vault 本身只是 API 桥，需要底层的经济插件。

### Q：想"昵称收金币，颜色收点券"？

`economy.yml` 支持按商品独立配置：

```yaml
purchase:
  nickname: { currency: coins }
  color:    { currency: points }
```

### Q：某种货币选项不显示？

未安装对应的经济插件（Vault 或 PlayerPoints），插件会自动隐藏不可用选项，避免玩家点了没反应。

---

## 存储/同步

### Q：多服昵称不同步？

1. 确认所有服都用 **MySQL** 且连**同一个库**
2. 检查 `sync-interval` 是否合理
3. 确认各服时间/时区一致

### Q：MySQL 连不上时能否自动回退 SQLite？

`fallback-to-sqlite` 默认 `false`，**不推荐开启**：回退会建空库让玩家以为数据丢了，且新改动写错地方。建议保持 `false`，修好 MySQL 后重启。

---

## 关闭/数据

### Q：关服时玩家刚改的昵称会丢吗？

不会。插件卸载时**先等异步写库完成**（最多 3 秒），再取消任务、关闭连接。

### Q：如何备份数据？

- SQLite：备份 `plugins/NCNick/data.db`
- MySQL：备份 `<prefix>players` 与 `<prefix>sync` 表

---

## 调试

### Q：如何排查问题？

临时开启调试（仅本次运行）：`/nca debug on`，或编辑 `debug.yml` 后 `/nca reload`。可细分开启 `log-sql` / `log-cache` / `log-packet` / `log-validation`。