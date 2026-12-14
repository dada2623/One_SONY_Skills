---
name: notion-utils
description: 通用 Notion API 脚本工具集，提供页面创建、查询、更新、删除、添加内容块等常用操作。适用于所有 Notion 数据库。
triggers:
  - notion
  - Notion
  - notion-utils
tools_required:
  - filesystem
  - shell
---

# notion-utils

通用 Notion API 脚本工具集，可被所有 Notion 相关 skill 复用。

## 脚本位置

- `SKILL_DIR` = **当前加载的 SKILL.md 所在目录**（由 Agent 按实际加载路径确定；不同 Agent 的安装路径可能不同，也不一定自动提供 `SKILL_DIR` 环境变量）。
- 脚本位于 `$SKILL_DIR/scripts/`，不要假定 Agent 的当前工作目录是仓库根目录或 skill 目录。
- 在不同环境中安装的同一 skill 可能是**符号链接**（指向本仓库，改动即时生效）或**复制**（更新仓库后需要重新同步才生效）；判断实际副本用 `readlink` / `ls -l` 查看，不要假定某一处是唯一安装位置。

**一律用 `bash "$SKILL_DIR/scripts/xxx.sh"` 调用**：不依赖脚本的可执行位，也不需要 `chmod +x`。

确定 `SKILL_DIR` 的参考写法（在能拿到 SKILL.md 路径的 shell 中）：

```bash
# 例：Agent 知道当前加载的是 /path/to/notion-utils/SKILL.md
SKILL_DIR="$(cd "$(dirname "/path/to/notion-utils/SKILL.md")" && pwd)"
```

## 常用脚本列表

| 脚本 | 功能 | 用法 |
|------|------|------|
| `common.sh` | API 辅助函数 | 由其他脚本 `source "$SCRIPT_DIR/common.sh"` 引入，不单独调用 |
| `create-page.sh` | 创建页面 | `DATABASE_ID=xxx bash "$SKILL_DIR/scripts/create-page.sh" "标题" [内容]` |
| `list-pages.sh` | 列出页面 | `DATABASE_ID=xxx bash "$SKILL_DIR/scripts/list-pages.sh"` |
| `get-page.sh` | 获取页面详情 | `bash "$SKILL_DIR/scripts/get-page.sh" <page_id> [include_blocks]` |
| `update-page.sh` | 更新页面属性 | `bash "$SKILL_DIR/scripts/update-page.sh" <page_id> '<json>' 或 <json 文件路径>` |
| `delete-page.sh` | 归档页面 | `bash "$SKILL_DIR/scripts/delete-page.sh" <page_id>` |
| `add-block.sh` | 添加内容块 | `bash "$SKILL_DIR/scripts/add-block.sh" <page_id> "内容"` |

## 环境变量

| 变量 | 说明 |
|------|------|
| `NOTION_API_KEY` | Notion API 密钥（可选，默认从 `~/.config/notion/api_key` 读取） |
| `DATABASE_ID` | 目标数据库 ID（create-page.sh 和 list-pages.sh 需要） |

## 通用规则（所有调用方 skill 都应遵守）

1. **更新前先 GET 页面属性确认字段类型**：`update-page.sh` 会自动 GET 页面拿到每个字段的 type 再构造 payload；手动构造 payload 时也必须先 GET，select/status 用 `{name}`，multi_select 用对象数组 `[{"name": "..."}]`
2. **multi_select 直接传字符串数组**：调用 `update-page.sh` 时写 `{"观看方式": ["电视"]}` 即可，脚本会自动转换为 Notion 要求的 `[{"name": "电视"}]`；不要把字符串数组直接传给 Notion API。**multi_select 是整体覆盖**：传新数组会抹掉未列出的旧值，追加时先把原值读出来合并传入
3. **复杂更新用 JSON 文件**：字段多或含特殊字符时，把 JSON 写入文件再传入 `bash "$SKILL_DIR/scripts/update-page.sh" <page_id> /path/updates.json`，避免 shell 转义问题；也支持 `@/path/updates.json`
4. **报错看 message**：API 400/422 时脚本会打印 `error.message`，据此定位（最常见原因是 multi_select payload 结构错误或字段类型不匹配）
5. **只读/不存在的字段会被跳过并警告**：脚本输出 `Warning: skipped fields (missing from page or read-only): 字段名`，看到这条警告说明对应字段那次更新**没有生效**（字段名拼错或传了只读字段如 创建时间/上次编辑时间）
6. **省略 key = 不修改，不是清空**：payload 里没出现的字段不会被改动；要清空字段需显式传空值
7. **create-page.sh 是两段式**：只写 title（+ 可选正文段落），其余属性要紧接着跑一次 `update-page.sh` 补齐
8. **Notion-Version 固定 `2022-06-28`**：`common.sh` 已内置，不要手改成其他版本（如 `2024-02-28` 会被 API 拒绝并返回允许值清单）
9. **PATCH 响应体即回读证据**：`update-page.sh` 成功后打印的响应就是更新后的完整属性，可直接核对，不必再 GET 一次

## 使用示例

```bash
# 列出 Wishlist 数据库的所有页面
DATABASE_ID=c1b6e15bc8e5472897f80fa3b0a18a02 bash "$SKILL_DIR/scripts/list-pages.sh"

# 在影视记录数据库创建页面
DATABASE_ID=8ad61aac3afd4101862e50986e36b9bc bash "$SKILL_DIR/scripts/create-page.sh" "test"

# 读取页面属性与内容（更新前建议先跑）
bash "$SKILL_DIR/scripts/get-page.sh" <page_id>

# 更新页面状态（内联 JSON；multi_select 传字符串数组即可，脚本自动转换）
bash "$SKILL_DIR/scripts/update-page.sh" <page_id> '{"状态":"已买","平台":["Switch","PC"]}'

# 更新页面（推荐：JSON 文件方式，避免 shell 转义问题）
cat > /tmp/updates.json <<'EOF'
{"状态":"已通关","个人评分":"⭐⭐⭐⭐","结束日期":"2026-08-06"}
EOF
bash "$SKILL_DIR/scripts/update-page.sh" <page_id> /tmp/updates.json
```

**注意**: 上述示例里的 `SKILL_DIR` 都需按当前加载的 SKILL.md 实际路径确定；脚本自身用 `BASH_SOURCE` 定位 `common.sh`，不依赖当前工作目录。
