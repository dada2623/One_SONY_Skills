---
name: books-manager
description: Manage your Notion reading records database - track books, reading progress, and reading habits. Use when user wants to add or manage book records, track reading progress, or search books via Douban.
triggers:
  - 图书
  - 书籍
  - 读书
  - books-manager
  - 新建书籍
tools_required:
  - filesystem
  - shell
  - web_fetch
---

# books-manager

A focused wrapper around Notion API for managing your **reading records** database.

## Database ID

- **阅读记录**: `c71d68a42dba491aa04d682b43b1a93e`

## Setup

Ensure Notion API key is saved to `~/.config/notion/api_key` (Windows: `%USERPROFILE%\.config\notion\api_key`)

---

## 字段列表

| 字段名 | 类型 | 说明 |
|--------|------|------|
| 书名 | title | 书籍名称（必填） |
| 作者 | rich_text | 作者姓名 |
| 状态 | status | 阅读状态 |
| 类型 | multi_select | 书籍分类 |
| 阅读方式 | multi_select | 阅读方式 |
| 豆瓣评分 | number | 豆瓣评分 (0-10) |
| 豆瓣网址 | url | 豆瓣链接 |
| 当前页数 | number | 当前阅读页码 |
| 总页数 | number | 书籍总页数 |
| 开始日期 | date | 开始阅读日期 |
| 结束日期 | date | 读完日期 |
| 进度 | formula | 自动计算进度百分比 |
| 个人评分 | select | 1-5星评分 |
| 创建时间 | created_time | 自动生成 |

### 状态选项
- 想读
- 在读
- 已读完
- 放弃

### 类型选项
小说, 非小说, 自传, 传记, 推理, 幻想, 科幻, 历史, 爱情, 惊悚, 工具书, 诗歌, 画册, 冒险, 恐怖, 犯罪, 儿童, 经典, 哲学, 人类学, 政治, 畅销, 短篇集, 科普, 经济, 校园, 商业, 魔幻现实

### 阅读方式选项
电纸书阅读器, iPad, 手机, 电脑, 纸质书

### 个人评分选项
- ⭐⭐⭐⭐⭐
- ⭐⭐⭐⭐
- ⭐⭐⭐
- ⭐⭐
- ⭐

---

## 核心原则

### ❌ 禁止事项
1. **严禁**在未查询数据库的情况下直接新建页面 —— 必须先查询数据库确认是否已存在同名书籍，存在则更新而非新建
2. **严禁**在未获取页面现有属性的情况下，询问用户是否要补充作者、类型、阅读方式、评分等信息 —— 必须先 GET 页面属性，检查哪些字段已有值，只有字段确实为空时才可提示
3. **严禁**更新页面时不先把现有信息列给用户看 —— 更新前必须先展示页面当前已有的所有字段值

### ✅ 必须做
1. 新建/更新书籍前，**先查询数据库确认是否已存在同名书籍**，存在则更新而非新建
2. 更新现有页面时，**先 GET 页面属性**，检查哪些字段已有值，仅对空字段提示或补全
3. 更新前**必须 GET 页面属性确认每个字段的 type**，再按类型构造 payload（multi_select 必须传对象数组 `[{"name": "选项"}]`，不能传字符串数组）
4. 更新页面前，**先把页面里已经有的信息列给用户看**，确认后再操作
5. 豆瓣链接自动识别和评分获取继续保留（这是有用的）
6. 图书封面获取继续保留（用户未放弃此要求）

---

## 新建书籍规则

### 询问缺失信息
当用户新建书籍记录时，如果用户没有提供以下必要信息，应主动向用户询问：
- 书名（必填）
- 作者
- 阅读方式（实体书/电子书等）
- 状态（想读/在读/已读完等）

除非用户明确确认不需要添加该信息，否则应尽量以完整的信息进行添加。

### 豆瓣链接自动识别规则
当用户提供豆瓣读书链接（如 `https://book.douban.com/subject/xxxxx`）时，应自动从页面提取以下信息：

- **书名**：页面标题中的书籍名称
- **作者**：作者信息
- **类型**：书籍分类标签（匹配已有类型选项）
- **豆瓣评分**：页面上的评分数字
- **豆瓣网址**：用户提供的豆瓣链接

#### 示例：从豆瓣提取数据后创建记录
```javascript
// 用户说"我想读这本书 https://book.douban.com/subject/123456/"
// 页面显示：百年孤独，作者: 加西亚·马尔克斯，评分: 9.3
const bookData = {
  parent: { database_id: 'c71d68a42dba491aa04d682b43b1a93e' },
  properties: {
    "书名": { title: [{ text: { content: "百年孤独" } }] },
    "作者": { rich_text: [{ text: { content: "加西亚·马尔克斯" } }] },
    "豆瓣评分": { number: 9.3 },
    "豆瓣网址": { url: "https://book.douban.com/subject/123456/" },
    "状态": { status: { name: "想读" } }
  }
};
```

---

## 图书封面获取规则
当用户通过豆瓣链接添加书籍时，应获取图书封面图片，并添加为页面内容的图片块。

### 图片来源（按优先级尝试）

| 优先级 | 来源 | 适用场景 | 网址 |
|--------|------|----------|------|
| 1 | 微信读书 | 中文书籍（推荐） | `https://weread.qq.com/` |
| 2 | LibraryThing | 英文书籍、国际书籍 | `https://www.librarything.com/` |
| 3 | 豆瓣 | 备选（直接从豆瓣页面获取） | 豆瓣图书页面 |

### 操作步骤

#### 方法1：微信读书（推荐中文书）
1. 打开 `https://weread.qq.com/`
2. 搜索书名或 ISBN
3. 进入书籍详情页
4. 找到封面图片，右键复制图片地址

#### 方法2：LibraryThing
1. 打开 `https://www.librarything.com/`
2. 搜索 ISBN 或书名
3. 进入书籍详情页
4. 找到封面图片，右键复制图片地址

#### 方法3：豆瓣
1. 从豆瓣图书页面直接获取封面图片
2. 右键复制图片地址

### 添加图片块到 Notion
```javascript
const pageId = "页面ID";
const coverUrl = "封面图片URL";

const imageBlock = {
  object: "block",
  type: "image",
  image: {
    type: "external",
    external: { url: coverUrl }
  }
};

// PATCH /v1/blocks/{page_id}/children
fetch(`https://api.notion.com/v1/blocks/${pageId}/children`, {
  method: 'PATCH',
  headers: {
    'Authorization': `Bearer ${NOTION_API_KEY}`,
    'Notion-Version': '2022-06-28',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    children: [imageBlock]
  })
});
```

**重要**：不要下载图片，直接使用图片 URL 链接，Notion 可以解析外部链接。

---

## 创建阅读记录示例

```javascript
const readingData = {
  parent: { database_id: 'c71d68a42dba491aa04d682b43b1a93e' },
  properties: {
    "书名": { title: [{ text: { content: "百年孤独" } }] },
    "作者": { rich_text: [{ text: { content: "加西亚·马尔克斯" } }] },
    "状态": { status: { name: "想读" } },
    "类型": { multi_select: [{ name: "小说" }] },
    "阅读方式": { multi_select: [{ name: "电纸书阅读器" }] },
    "总页数": { number: 360 }
  }
};
```

---

## 更新状态示例

> 把「百年孤独」标记为已读完

```javascript
const updateData = {
  properties: {
    "状态": { status: { name: "已读完" } },
    "结束日期": { date: { start: new Date().toISOString().split('T')[0] } }
  }
};
// PATCH /v1/pages/{page_id}
```

---

## API 使用说明

### Headers
```javascript
{
  'Authorization': `Bearer ${NOTION_API_KEY}`,
  'Notion-Version': '2022-06-28',
  'Content-Type': 'application/json'
}
```

### 常用端点
- 创建页面: `POST /v1/pages`
- 更新页面: `PATCH /v1/pages/{page_id}`
- 查询数据库: `POST /v1/databases/{database_id}/query`
- 获取数据库结构: `GET /v1/databases/{database_id}`

### 字段类型对照表

| Notion 类型 | JavaScript 格式 |
|-------------|-----------------|
| title | `{ title: [{ text: { content: "..." } }] }` |
| rich_text | `{ rich_text: [{ text: { content: "..." } }] }` |
| select | `{ select: { name: "Option" } }` |
| multi_select | `{ multi_select: [{ name: "A" }, { name: "B" }] }` |
| status | `{ status: { name: "Option" } }` |
| date | `{ date: { start: "2024-01-15" } }` |
| number | `{ number: 5 }` |
| url | `{ url: "https://..." }` |

---

## Scripts

通用脚本位于 `notion-utils` skill 的 `scripts/` 下。不要假定当前工作目录；按实际加载路径确定：

- `SKILL_DIR`：**本 skill** 的 SKILL.md 所在目录（由 Agent 按加载路径确定；不假定所有环境都会自动提供这个环境变量）
- `NOTION_SKILL_DIR`：`notion-utils` skill 的 SKILL.md 所在目录，通常与本 skill 同级；不在同级时直接指定实际路径

```bash
SKILL_DIR="<本 skill 的 SKILL.md 所在目录>"
NOTION_SKILL_DIR="${NOTION_SKILL_DIR:-$(cd "$SKILL_DIR/../notion-utils" && pwd)}"
```

**一律用 `bash "$NOTION_SKILL_DIR/scripts/xxx.sh"` 调用**：不依赖脚本的可执行位，不需要 `chmod +x`。

```bash
# 列出阅读记录数据库的所有页面
DATABASE_ID=c71d68a42dba491aa04d682b43b1a93e bash "$NOTION_SKILL_DIR/scripts/list-pages.sh"

# 在阅读记录数据库创建页面
DATABASE_ID=c71d68a42dba491aa04d682b43b1a93e bash "$NOTION_SKILL_DIR/scripts/create-page.sh" "百年孤独"

# 读取页面属性与内容（更新前建议先跑）
bash "$NOTION_SKILL_DIR/scripts/get-page.sh" <page_id>

# 更新页面状态（multi_select 字段如 类型/阅读方式 直接传字符串数组即可，脚本自动转换）
bash "$NOTION_SKILL_DIR/scripts/update-page.sh" <page_id> '{"状态":"已读完","阅读方式":["电纸书阅读器"]}'

# 新建页面不支持写属性：create-page.sh 第 2 参数是正文纯文本（非属性 JSON），
# 属性需创建后用 update-page.sh 写入
DATABASE_ID=c71d68a42dba491aa04d682b43b1a93e bash "$NOTION_SKILL_DIR/scripts/create-page.sh" "百年孤独"
bash "$NOTION_SKILL_DIR/scripts/update-page.sh" <page_id> '{"作者":["加西亚·马尔克斯"],"状态":"想读","类型":["小说"]}'
```

**注意**: 复杂更新建议把 JSON 写入文件再传入，避免转义问题。