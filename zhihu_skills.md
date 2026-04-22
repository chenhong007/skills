---
name: zhihu-topic-crawler
description: Crawl all answers from a Zhihu question using the logged-in local Chrome session, then export each answer to markdown files with image links. Use when user asks to scrape Zhihu question/topic answers, save to image2, or batch export answers and images.
---

# Zhihu Topic Crawler

## 适用场景

当用户希望抓取知乎某个问题下的全部回答，并按「每条回答一个 Markdown 文件」保存到本地目录（用户请求的目录）时使用本技能。
知乎问题链接由用户提供。

## 核心原则

1. **优先走登录态接口**：通过 `user-chrome-devtools` 在用户已登录 Chrome 会话内执行 `fetch(..., { credentials: 'include' })`。
2. **分页拉全量**：从 `/api/v4/questions/{qid}/answers` 按 `paging.next` 循环，直到 `is_end=true`。
3. **逐条补全详情**：对每个 `answer_id` 再请求 `/api/v4/answers/{id}?include=...content...`，确保正文和图片完整。
4. **统一落盘格式**：每条回答单独 `.md`，并生成 `index.md` 作为索引。

## 执行步骤

### Step 1: 连接并定位到知乎页面

1. 调用 `list_pages` 查看当前 Chrome 标签页。
2. 如果已存在目标问题页，`select_page` 选中；否则 `new_page` 打开问题链接。
3. 不依赖可见 DOM 完整性，不强制滚动加载，直接进入接口抓取。

### Step 2: 在页面上下文抓取回答列表（分页）

用 `evaluate_script` 执行以下逻辑（按需替换 `qid`）：

```javascript
async () => {
  const qid = "2030082882098680763";
  const include = "data[*].id,author.name,url,created_time,updated_time";
  let url = `https://www.zhihu.com/api/v4/questions/${qid}/answers?include=${encodeURIComponent(include)}&limit=20&offset=0&platform=desktop&sort_by=default`;
  const list = [];
  while (url) {
    const res = await fetch(url, { credentials: "include" });
    if (!res.ok) return { ok: false, step: "list", status: res.status, url, fetched: list.length };
    const j = await res.json();
    if (Array.isArray(j.data)) list.push(...j.data);
    url = j?.paging?.is_end ? null : (j?.paging?.next || null);
  }
  return { ok: true, total: list.length, list };
}
```

### Step 3: 在页面上下文抓取每条回答详情

再次用 `evaluate_script`，基于 `answer_id` 请求详情：

```javascript
async () => {
  const qid = "2030082882098680763";
  const include = "data[*].id";
  let url = `https://www.zhihu.com/api/v4/questions/${qid}/answers?include=${encodeURIComponent(include)}&limit=20&offset=0&platform=desktop&sort_by=default`;
  const ids = [];
  while (url) {
    const res = await fetch(url, { credentials: "include" });
    if (!res.ok) return { ok: false, step: "id_list", status: res.status };
    const j = await res.json();
    for (const x of (j.data || [])) ids.push(x.id);
    url = j?.paging?.is_end ? null : (j?.paging?.next || null);
  }

  const details = [];
  for (const id of ids) {
    const dUrl = `https://www.zhihu.com/api/v4/answers/${id}?include=content,excerpt,voteup_count,comment_count,created_time,updated_time,author.url_token,author.name,question.id,url`;
    const r = await fetch(dUrl, { credentials: "include" });
    if (!r.ok) {
      details.push({ id, error: `status_${r.status}` });
      continue;
    }
    const d = await r.json();
    details.push({
      id: d.id,
      author: d.author?.name || "",
      answerUrl: d.url || "",
      createdTime: d.created_time || null,
      updatedTime: d.updated_time || null,
      voteupCount: d.voteup_count ?? null,
      commentCount: d.comment_count ?? null,
      excerpt: d.excerpt || "",
      contentHtml: d.content || ""
    });
  }
  return { ok: true, total: details.length, details };
}
```

## Step 4: 导出为 Markdown（每条回答一个文件）

将 Step 3 的 JSON 保存到本地临时文件后，用 Python 转换并写入：

- 输出目录：`{用户指定目录}`
- 文件命名：`{序号}_answer_{answerId}_{author}.md`
- 索引文件：`{用户指定目录}/index.md`

正文转换规则：

1. `<img>` 转 `![image](url)`，优先取 `data-original`，其次 `data-actualsrc`，最后 `src`。
2. `<a href>` 转 Markdown 链接。
3. 其他 HTML 标签剥离，仅保留文本与合理换行。
4. 图片链接单独放入「## 图片链接」章节并去重。

每条回答建议包含以下头信息：

- 作者
- 回答 ID
- 回答链接
- 赞同数
- 评论数
- 创建时间
- 更新时间

## Step 5: 结果校验

1. `index.md` 的回答数量应与接口返回 `total` 一致。
2. 抽查 1-2 个 `.md`：确认正文和图片链接可读。
3. 若页面显示数量与接口返回不一致，以接口实时数据为准，并在结果说明里注明。

## 常见问题

- **403 / 风控**：通常是没走用户登录态，必须在 `user-chrome-devtools` 的页面上下文中 `fetch + credentials: include`。
- **页面只看到少量回答**：不要依赖滚动抓 DOM，优先用 API 分页抓取。
- **图片链接很多且重复**：在导出阶段按顺序去重，保留原始链接。

## 输出回复模板

完成后对用户简洁说明：

1. 已抓取回答总数
2. 输出目录与索引文件路径
3. 是否存在失败条目（如有，列出 answer_id）
4. 可选下一步（如合并为单文件、按赞同排序）
