# 10. PlaceholderAPI 变量

[← 返回目录](./Home)

---

安装 **PlaceholderAPI** 后，插件自动注册 `ncnick` 扩展，可在其他插件中使用 `%ncnick_xxx%` 变量。

## 变量列表

| 变量 | 含义 | 无昵称时 |
| --- | --- | --- |
| `%ncnick_nickname%` | 昵称（含颜色，**带前缀**）如 `#小明` | 回退真实 ID |
| `%ncnick_nickname_plain%` | 昵称（含颜色，**不带前缀**）如 `小明` | 回退真实 ID |
| `%ncnick_nickname_empty%` | 昵称（含颜色，不带前缀） | **空串** |
| `%ncnick_display%` | 显示名（前缀 + 昵称），**不含真实 ID** | 回退真实 ID |
| `%ncnick_display_empty%` | 前缀 + 昵称 | **空串** |
| `%ncnick_fullname%` | 真实 ID + 前缀 + 昵称（`Steve#小明`） | 回退真实 ID |
| `%ncnick_raw%` | 昵称纯文本（无颜色，带前缀） | 回退真实 ID |
| `%ncnick_raw_plain%` | 昵称纯文本（无颜色，无前缀） | 回退真实 ID |
| `%ncnick_raw_empty%` | 昵称纯文本（无颜色，无前缀） | **空串** |
| `%ncnick_name%` | 真实 ID | 真实 ID |
| `%ncnick_color%` | 颜色十六进制（`#RRGGBB`） | 空串 |
| `%ncnick_hasnick%` | 是否已设置（`true`/`false`） | `false` |
| `%ncnick_prefix%` | 自定义前缀字符串 | — |

## 如何选择

### 名字槽（TAB、聊天 `<%1$s>`、计分板）

用 **`%ncnick_display%`** 或 **`%ncnick_nickname%`**：

- `display` 不含真实 ID，因为名字槽本身已在别处提供真实 ID，再拼一次会出现两个名字
- `nickname` 带前缀，可清楚区分昵称

### 独立信息牌（不会重复真实 ID 的地方）

用 **`%ncnick_fullname%`**，得到 `Steve#小明`。

### 需要严格空语义（没昵称就整行不显示）

用带 `_empty` 后缀的变量，无昵称时返回空串而非真实 ID。

## 设计说明

- `nickname` 无昵称时**回退真实 ID**：空串会让名字位置变空白（`<  > 你好`）
- `nickname` 默认**带前缀**：昵称是纯文字，不区分易误读；需要纯昵称用 `nickname_plain`
- `display` **不含真实 ID**：用途是替换名字槽，避免重复

## 技术实现

- PlaceholderAPI 是 `provided` 软依赖
- `PlaceholderHook` 不出现任何 PAPI 类型，用反射探测 + 延迟加载
- 真正实现 `NCNickExpansion` 隔离，仅在确认 PAPI 存在后才加载，避免未装 PAPI 时 `NoClassDefFoundError`
- `persist()` 返回 `true`，重载后变量仍可用

## 示例：TAB 插件

```yaml
# TAB 插件示例
tablist-name: "%ncnick_display%"
```

## 示例：聊天格式

```yaml
# 某聊天插件
format: '&7[&aVIP&7] %ncnick_nickname% &7» &f%2$s'
```