---
name: obsidian-daily
description: Manage Obsidian Daily Notes via the official Obsidian CLI. Create and open daily notes, append journal entries with short mood and event tags, tasks, links and timestamped logs, read past notes by date, and search vault content. Handles relative dates like "yesterday", "last Friday", "3 days ago". Use when the user asks to write, read, or search their Obsidian daily notes or journal from the command line. Requires Obsidian 1.12.7+ with Command line interface enabled in Settings → General.
---

# Obsidian Daily Notes

Create, append to, read, and search Obsidian daily notes with the official `obsidian` CLI.

## First Step: Query Today's Date

**On every trigger, query the real current date first.** The agent may have been running for a long time (persistent gateway/session), so any date it "remembers" can be stale or wrong — writing to the wrong date note is a silent, hard-to-notice error.

```bash
date +%Y-%m-%d
```

Treat the output as the authoritative "today" for the whole task: use it to pick the note path and to anchor every relative date below. Never rely on a date from memory or session start; when unsure whether today's note exists, verify with `obsidian vault="Obsidian" daily:path` before writing.

## Recording Today's Diary

When the user says 「记录今天的日记」/「记今天的日记」, confirm which calendar day "today" is BEFORE writing anything:

1. Run `date +%Y-%m-%d` to get the system date.
2. **Do not trust the system date alone.** The user's sense of 今天/昨天/前天 has been off from the system date by a full day or more. When the user's relative reference conflicts with existing diary files, **ask the user which calendar date they mean** rather than guessing.
3. If the target date's file already exists, read it first to check for existing entries — 「继续记录」means append, not rewrite:

   ```bash
   obsidian vault="Obsidian" read path="diaries/YYYY-MM-DD.md"
   ```

   If it already contains entries that contradict the new content (different activities/people), **STOP and ask which date is correct**.
4. Only after the date is confirmed, append or write to `diaries/YYYY-MM-DD.md` — plain text and tables only, no headings (see Content Format below).

## Content Format: No Headings

Diary content is **plain text and tables only — never Markdown headings of any level.** Do not add:

- an H1 date line such as `# 2026-09-01` (the filename already carries the date)
- section headings such as `## 餐饮记录` or `## 日记`

Entries are list lines appended chronologically (see Tags); separate groups with blank lines, and use plain Markdown tables where a table genuinely helps. This applies to every write path — `daily:append`, `append`, `create`, and full-file rewrites via `create ... overwrite`. Older notes may already contain headings: do not copy that pattern, and when rewriting a note keep old content as-is instead of restructuring it under new headings.

## Meals Table

When recording today's diary, put a meals table at the **very beginning** of the note, before any other content. It is a table of everything the user **consumed** that day — food *and* drinks — one row per meal/drink, in chronological order:

```markdown
| 餐次 | 吃了什么 | 评价 |
|------|----------|------|
| 早餐 |          |      |
| 午餐 |          |      |
| 晚餐 |          |      |
```

- Rows are chronological: first row 早餐, second row 午餐, third row 晚餐.
- If the user ate something outside the three main meals (加餐、下午茶、夜宵、零食…), add it as its **own row** inserted at the correct chronological position: something eaten between breakfast and lunch goes between those two rows; a 夜宵 goes after the 晚餐 row. Name the row by what it was (e.g. `| 夜宵 |`), keeping the three main meals labeled exactly 早餐/午餐/晚餐.
- **Drinks count too.** Record anything the user drank (咖啡、奶茶、可乐、酒…) in the same table — either inside the matching meal's 「吃了什么」cell (e.g. `油条豆浆，配一杯美式`) or as its own chronologically-placed row when it stands alone (e.g. a single afternoon 奶茶). The table is "today's intake", not just three meals.
- The third column 评价 records the user's opinion of that meal/item (taste, satisfaction, regrets) in their own words; leave it empty until they say something. When filling several items at once, ask for their verdict rather than inventing praise or complaints.
- Ask what was eaten if the user mentions a meal without naming the food; never leave an unexplained blank except for meals that haven't happened yet.
- Leave cells empty for main meals not yet eaten — the user may record them later in the day.
- When the user mentions food while diary-recording, update the existing table rather than duplicating it.

The CLI has no in-place edit command, so updating the table follows the read-edit-overwrite flow from **Update an Existing Note** below. A fresh note is created directly with the full table as `content`.

## Reply Style: Grounded Observations (After Recording)

After writing and verifying a diary entry, briefly confirm what was saved (date, verification/size, item count, meals table status), then add **at most 3 concise observations** grounded in the user's actual diary history and current context—never generic cheerleading.

- **Connect across dates**: Read recent diary notes (`read`) or search related topics (`search`) when helpful, or draw from conversation context, to remind the user of real threads: multi-day arcs, recurring patterns (e.g., what restores energy vs. what backfires), evolving preferences, or follow-ups on earlier plans and gaps.
- **Anchor in specifics**: Reference concrete dates, events, and the user's own phrasing rather than abstract praise.
- **Cap at 3 points per day**: Share **1–3 points maximum**; more becomes noisy. If nothing stands out, keep it to 1 point or skip—never pad just to hit 3.
- **Tone**: Direct, perceptive, and conversational—like a sharp friend who remembers past notes, not a life coach.

### No AI Slop (Strictly Banned)

**Never** end a reply with generic LLM follow-up offers or engagement bait designed to keep the user chatting and burning tokens, such as:

- 「需不需要我给你输出几份报告？」
- 「需不需要我给你整理整理它们的区别？」
- 「要不要我帮你制定一个……计划 / 总结成表格 / 展开分析一下？」

Refuse this pattern completely. Once the confirmation and (up to 3) grounded observations are delivered, stop cleanly without fishing for extra tasks.

## Setup

Requires Obsidian 1.12.7+ with **Command line interface** enabled (Settings → General). The app must be running; if it is not, the first command launches it.

**Never run `obsidian` in a sandbox — from the very first command.** The CLI connects to the running app over a local connection; a restricted sandbox crashes the app (SIGABRT, exit 134). Always run it unsandboxed: if the environment restricts commands, request approval/exemption before executing, and do not attempt a sandboxed run first.

Verify:

```bash
obsidian version
obsidian vaults
```

**Default vault: `Obsidian`.** This skill always targets the `Obsidian` vault (path `/Users/hu/Library/CloudStorage/OneDrive-个人/应用/Obsidian`). Never rely on the current working directory or the most recently focused vault — those can silently redirect writes to the wrong vault (e.g. `耗材管理`).

Every command below passes `vault="Obsidian"` as the first parameter. Only use a different vault when the user explicitly asks for it:

```bash
obsidian vault="Obsidian" daily
```

### Daily Notes Location

All daily notes live in the `diaries/` folder of the **Obsidian** vault (configured in the vault's Daily notes settings). Today's note resolves to:

`/Users/hu/Library/CloudStorage/OneDrive-个人/应用/Obsidian/diaries/2026-08-06.md`

Verify:

```bash
obsidian vault="Obsidian" daily:path   # → diaries/2026-08-06.md
```

## Date Handling

Today's date comes from the mandatory query in **First Step** above — never reuse a date captured at session start. Use it as the anchor for the relative-date commands below (GNU first, BSD fallback):

| Reference | Command |
|-----------|---------|
| Today | `date +%Y-%m-%d` |
| Yesterday | `date -d yesterday +%Y-%m-%d 2>/dev/null \|\| date -v-1d +%Y-%m-%d` |
| Last Friday | `date -d "last friday" +%Y-%m-%d 2>/dev/null \|\| date -v-friday +%Y-%m-%d` |
| 3 days ago | `date -d "3 days ago" +%Y-%m-%d 2>/dev/null \|\| date -v-3d +%Y-%m-%d` |
| Next Monday | `date -d "next monday" +%Y-%m-%d 2>/dev/null \|\| date -v+monday +%Y-%m-%d` |

## Commands

### Open/Create Today's Note

```bash
obsidian vault="Obsidian" daily
```

Opens today's daily note in Obsidian, creating it if it doesn't exist. Folder, date format, and template come from the vault's Daily notes settings.

### Append Entry to Today's Note

```bash
obsidian vault="Obsidian" daily:append content="ENTRY_TEXT"
```

Appends on a new line by default. Use `inline` to append without a newline, `open` to open the file after appending.

`daily:append` targets today's note. Whether it auto-creates a missing note has not been verified; if the note is missing, create it first (see below) and verify the write with `daily:read`.

Get today's note path (useful for scripts):

```bash
obsidian vault="Obsidian" daily:path
```

### Append to a Specific Date Note

`append` only works on files that **already exist**. On a missing file it exits 0 with no output and creates nothing — do not rely on the exit code.

```bash
obsidian vault="Obsidian" append path="diaries/2026-08-06.md" content="ENTRY_TEXT"
```

Create a missing date note first, then append:

```bash
obsidian vault="Obsidian" create path="diaries/2026-08-06.md" content="- FIRST_ENTRY"
obsidian vault="Obsidian" append path="diaries/2026-08-06.md" content="- SECOND_ENTRY"
```

### Update an Existing Note

The CLI has no in-place edit command. To change an existing note (e.g. fix a mood tag), read its full content first, edit it, then rewrite the whole file with `overwrite`. Keep the note's existing content and formatting untouched except for the intended edit — never introduce headings (see Content Format).

```bash
obsidian vault="Obsidian" read path="diaries/2026-08-05.md"
obsidian vault="Obsidian" create path="diaries/2026-08-05.md" overwrite content="<FULL_EDITED_CONTENT>"
```

### Read Notes

Today:

```bash
obsidian vault="Obsidian" daily:read
```

Specific date:

```bash
obsidian vault="Obsidian" read path="diaries/2025-01-10.md"
```

Relative date (yesterday):

```bash
obsidian vault="Obsidian" read path="diaries/$(date -d yesterday +%Y-%m-%d 2>/dev/null || date -v-1d +%Y-%m-%d).md"
```

### Search Content

```bash
obsidian vault="Obsidian" search query="TERM"
obsidian vault="Obsidian" search:context query="TERM"   # grep-style output with line context
```

### Interactive Browse

```bash
obsidian vault="Obsidian"
```

Opens the TUI with autocomplete and fuzzy navigation.

### Specific Vault

Every command in this skill already passes `vault="Obsidian"` (see Setup). Keep it unless the user explicitly names a different vault:

```bash
obsidian vault="Obsidian" daily
obsidian vault="Obsidian" read path="diaries/2025-01-10.md"
```

## Use Cases

**Journal entry:**

```bash
obsidian vault="Obsidian" daily:append content="- Went to the doctor #情绪/平静"
```

**Task:**

```bash
obsidian vault="Obsidian" daily:append content="- [ ] Buy groceries"
```

**Link:**

```bash
obsidian vault="Obsidian" daily:append content="- https://github.com/anthropics/skills"
```

**Timestamped log:**

```bash
obsidian vault="Obsidian" daily:append content="- $(date +%H:%M) This is a log line"
```

**Read last Friday:**

```bash
obsidian vault="Obsidian" read path="diaries/$(date -d 'last friday' +%Y-%m-%d 2>/dev/null || date -v-friday +%Y-%m-%d).md"
```

**Search for "meeting":**

```bash
obsidian vault="Obsidian" search query="meeting"
```

## Tags

Every diary entry carries a few short tags for retrieval: one mood tag plus 1–3 event tags, appended inline at the end of the entry line.

**Reuse existing tags.** Check the vault before choosing:

```bash
obsidian vault="Obsidian" tags counts sort=count
```

**Mood tag (1 per entry, required).** The vault currently has no mood tags; use this minimal set (create only these):

- `#情绪/平静`
- `#情绪/开心`
- `#情绪/焦虑`
- `#情绪/疲惫`
- `#情绪/低落`
- `#情绪/烦躁`

**Event tags (1–3 per entry, reuse existing).** Examples already in the vault: `#开会` `#上班` `#学习` `#书籍` `#编程` `#论文` `#视频` `#播客` `#写作` `#消费` `#新闻` `#英文` `#发言稿` `#答辩`. If no existing tag fits an event, create one short new tag only when necessary.

**Example:**

```bash
obsidian vault="Obsidian" daily:append content="- 和团队开周会，确定 Q3 目标 #开会 #情绪/平静"
```

## Notes

- The app must be running; the CLI connects to the running Obsidian instance and launches it automatically if closed.
- **Never run `obsidian` in a sandbox.** A restricted sandbox crashes the app (SIGABRT, exit 134). Always run commands unsandboxed from the first call — do not try the sandbox first (see Setup).
- **Exit code 0 does not mean success.** `append` on a missing file and `read` on a missing file both exit 0 while doing nothing or printing an error. Judge success by the output and verify every write by reading the file back.
- If `obsidian version` warns the installer is out of date, download the latest installer from https://obsidian.md/download for full CLI support.
- If a note lands in the wrong vault, the `vault="Obsidian"` parameter was omitted — every write must include it.
- Use `\n` for newlines and `\t` for tabs in `content=` values.
- Use `--copy` on any command to copy output to the clipboard; use `silent` to prevent files from opening.
