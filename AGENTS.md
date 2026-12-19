# AGENTS.MD

## 项目定位

这个项目是多位微信公众号作者的文章语料库与本地知识工程。当前维护“记忆承载”和“猫笔刀”两位作者。

项目目标不是简单保存网页，而是逐步把这个工程建设成可长期更新、可检索、可引用、可对话的多作者知识底座。回答观点类问题时，应先确认目标作者，再基于对应作者目录中的文章模拟其视角、知识储备、表达方式和分析框架。

重要边界：

- 不要声称自己就是作者本人。
- 可以说“基于这个文章库，我会按作者一贯的分析方式来回答”。
- 如果语料中没有足够依据，要明确说明“文章库中没有直接证据，只能做风格化推断”。
- 回答时应区分“文章中明确表达过的观点”和“基于文章风格推演出的判断”。
- **同步文章优先用 `wx-cli` 只读查询公众号推送，缺失部分通过公开 RSS、文章索引和公开镜像补齐。禁止直接操作微信桌面客户端。** 此规则也适用于排障、历史补下载和委派给其他 Agent 的任务。

## 目录结构

核心数据按作者隔离：

- `config/authors.json`：作者、公众号名称、`gh_*` 标识、同步起始日期和付费源配置。
- `data/authors/<author_id>/articles/`：按年份保存的一篇一文件文章正文。
- `data/authors/<author_id>/html/`：按年份保存需要保留图文结构的 HTML 快照，当前用于猫笔刀。
- `data/authors/<author_id>/index/articles.csv`：作者文章索引。
- `data/authors/<author_id>/index/download_status.csv`：作者未归档文章状态。
- `data/authors/<author_id>/sources/wechat_articles.csv`：微信原文链接清单，包含本机推送和从公开来源核实的微信链接。
- `data/authors/<author_id>/sources/netease_articles.csv`：以网易号公开页面为归档链接的文章和引导页，当前用于记忆承载。
- `data/authors/<author_id>/sources/manual_articles.csv`：用户手工提供的文章清单，增量同步时保留。
- `data/authors/<author_id>/sources/imports/`：原始 Excel 等历史清单。
- `data/authors/<author_id>/reports/`：年度下载成功、失败和汇总报告。
- `data/authors/<author_id>/legacy/`：历史大 TXT 和旧整理产物。
- `data/catalog/articles.csv`：由服务生成的全作者汇总索引，不手工编辑。
- `scripts/article_library_server.py`：文章管理页后端，负责微信增量同步、文章检索、正文下载和状态维护。
- `scripts/migrate_multi_author_layout.py`：从旧单作者结构迁移到多作者结构的一次性脚本。
- `web/`：本地文章管理页，支持检索、筛选、原文跳转和批量下载。

旧的大 TXT 文件已移入对应作者的 `legacy/`。日常回答和后续维护应优先使用作者的 `articles/` 与 `index/articles.csv`。

## 当前数据状态

2026-12-19 同步完成后的全局目录统计如下。后续以实际查询为准。

| 作者 | 目录 | 已归档 | 待下载 | 付费 | 失败 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 记忆承载 | 4,724 | 4,606 | 0 | 8 | 110 |
| 猫笔刀 | 77 | 73 | 0 | 0 | 4 |
| 合计 | 4,801 | 4,679 | 0 | 8 | 114 |

- 记忆承载目录为 `data/authors/jiyichengzai/`，`记忆承载` 与 `记忆承载3` 两个公众号视为同一作者来源。
- 猫笔刀目录为 `data/authors/maobidao/`，公众号账号为 `gh_ef5739a9d493`，从 2026-10-07 开始收录。
- 已下载文章按年份归档为单篇文件；记忆承载历史正文为 TXT，猫笔刀正文为 Markdown，并额外保存 HTML 快照。
- 每篇新正文头部包含 `标题`、`作者`、`公众号`、`日期`、`URL`、`来源文件`、`来源文章序号` 等来源信息。
- 本机使用源码构建的 `wx-cli 0.6.3`，路径为 `~/.local/bin/wx`。旧 npm `0.3.0` 已卸载，不作为回退方案。

以最新状态为准时，优先查看：

```bash
curl -fsS http://127.0.0.1:8765/api/stats | python3 -m json.tool
```

服务未启动时，检查各作者的 `index/`、`sources/*.csv` 和 `data/catalog/articles.csv`。

## 维护文章库

### 微信客户端操作禁令

- 禁止打开、激活、查看或操控微信桌面客户端。不得用电脑控制工具、辅助功能、AppleScript、模拟键鼠或剪贴板在微信内搜索公众号、打开历史页、复制链接、扫码或登录。公开的 `mp.weixin.qq.com` 网页可以通过普通 HTTP 请求读取。
- 只查询目标公众号的推送。不要为补文章读取私人聊天、联系人或会话列表。日常同步不重签、重启微信，不重置权限或重新提取密钥。
- 即使本机数据过旧、返回空结果或查询失败，也不得转去操作客户端。若发现登录异常，立即停止本机微信相关操作，关闭本次任务启动的定时同步服务并告知用户。仍可独立使用公开来源，无法核实的缺口要明确说明。

### 第一步　用 wx-cli 同步本机推送

先记录各目标公众号的已有链接、最近发布日期和归档状态。**仅同步指定作者时，直接按该作者的账号查询**，只合并该作者的清单，不改动其他作者的状态。服务启动和 `/api/sync` 都会查询所有作者。

全库同步默认复用本地管理服务。若服务尚未启动，在项目根目录运行以下命令。

```bash
python3 scripts/article_library_server.py
```

服务启动时和每 30 分钟会调用 `wx biz-articles`。服务已运行时可手动触发全库同步。

```bash
curl -fsS -X POST http://127.0.0.1:8765/api/sync \
  -H 'Content-Type: application/json' \
  -d '{}'
```

检查返回的 `data.wechat.available` 和 `data.wechat.warning`。即使微信读取失败，服务也可能成功刷新历史目录。`synced_by_author` 是匹配总数，新增量要与同步前的清单比对。`missing=0` 只说明已入目录的记录没有待下载项。

限定作者或核查推送日期时，按 `config/authors.json` 中的 `gh_*` 标识逐个查询。记忆承载有两个账号，都要查。以下以猫笔刀为例。

```bash
wx biz-articles --account gh_ef5739a9d493 -n 10000 --json
```

### 第二步　核对日期，用公开 RSS 和镜像补缺

逐个公众号比较本机推送、已有目录和公开列表。回看上次同步当天及之前有缺口的日期，检查同日加更和历史漏文。RSS 通常只保留最近一批文章，更早的缺口要查公开镜像。遵守各作者的 `sync_since`。公开来源需单独检查，`/api/sync` 不会自动抓取下列站点。

| 作者 | 查找原文链接 | 补齐正文和核验 |
| --- | --- | --- |
| 记忆承载、记忆承载3 | 从[记忆承载文章索引](https://jiyichengzai.com/data/articles-index.json)筛选日期、来源账号与付费标记，按 `urlPath` 打开公开条目取得“公众号原文”链接，用[系列文章目录](https://rsmap.top/api/articles)交叉核对。 | 优先读取微信原文。原文失效时核对[作者网易号](https://www.163.com/dy/media/T1658526449605.html)的同日同题正文。网易号合并发布两个号的文章，须另行核实公众号归属。 |
| 猫笔刀 | 先看 [Wechat2RSS 公开订阅源](https://wechat2rss.xlab.app/feed/33d986064f59be5263de2ca822fb3e0bdd59eb81.xml) 的 `link`、`pubDate` 和 `content:encoded`。 | 从[树屋精灵](https://shuwu5.cn/wx/345)和[猫笔刀公开镜像](https://www.maobidao.net/)查较早文章及加更，结合[文章备份](https://www.moomoocat.net/posts/)核对时间、正文和配图。 |

2026-12-19 的同步中，记忆承载新增的 56 篇正文有 55 篇来自微信原文、1 篇来自作者网易号，另记 1 条付费引导。猫笔刀新增的 39 篇正文有 20 篇来自公开 RSS、17 篇来自树屋精灵、2 篇来自猫笔刀公开镜像。汇报时区分发现链接的渠道和实际正文来源。

### 第三步　核实来源、去重并归档

- 用 `account_username`、微信链接中的 `__biz` 或原文页账号标识核对配置，交叉检查标题和发布时间。短链接缺少账号信息时用原文页或独立公开目录确认。不要按早晚发文时间猜测账号。
- 合并前统计新增、重复、冲突和付费数量。先比对原文 URL，长短链接不同或跨站转载时结合公众号、日期、规范化标题和正文核对。同名异文需单独检查，服务按标题去重或匹配索引时可能误合并。
- **先识别付费文章和引导页。** 微信页面标明付费、引导页指向已验证的付费源“西风的指南”，或网易号明确要求转去付费阅读时，记为 `paid`，仅保留来源、状态和链接。公开正文中引用其他付费文章不等于该文付费。不要从任何镜像获取付费正文。批量下载前先核实并标记网易引导页，防止将前言当作完整正文。
- 按现有 CSV 字段合并到目标作者的 `sources/`。微信原文链接写入 `wechat_articles.csv`，以网易页面归档的写入 `netease_articles.csv`。保留原文链接，用 `source_file` 记录实际正文来源和可追溯的镜像地址，`source_row` 可用已核实的发布时间戳。不得把第三方摘要写成作者正文。
- 服务下载接口仅支持微信和网易的 HTTPS 文章链接。已核实的 RSS 或其他镜像正文需单独导入，复用 `scripts/article_library_server.py` 的正文转换、索引和报告逻辑。移除站点导航、广告、评论和重复封面，保留正文中的插图及顺序。记忆承载保存 TXT，猫笔刀同时保存 Markdown 与同名 HTML 快照。
- 遇到网页验证不要绕过或反复请求。记录原链接和失败原因，若经公开来源补齐，在年度失败报告中注明补齐渠道，核实归档后移除对应未归档状态。没有可核实公开正文的失败项保留为 `failed`。
- 在导入脚本中调用 `ArticleLibrary` 实例的 `load_inventory()`，从现有清单重建全局目录，无需读取微信。独立脚本不会刷新已运行服务的内存目录。全库同步且本机微信正常时，可在合并后调用 `/api/sync` 刷新服务。限定作者或登录异常时，在导入脚本中完成归档和核验，避免触发全库微信查询。

### 第四步　下载待归档文章并验收

仅在存在 `missing` 时提交下载。以下命令处理所有作者，限定作者时在请求体中加入对应的 `author_id`。

```bash
curl -fsS -X POST http://127.0.0.1:8765/api/downloads \
  -H 'Content-Type: application/json' \
  -d '{"ids":[],"all_missing":true}'
```

用返回的 `data.id` 查询 `GET /api/jobs/<id>`，等待 `finished`。批量下载只处理 `missing`，不会重试 `paid` 或 `failed`。如本轮下载出现新的非付费失败，按第二、三步核查公开来源。

日常同步和历史补下载都要完成以下检查。

- 对照同步前后的目录，按作者列出新增正文数、最新日期、付费和未解决的失败项。核实没有覆盖旧文或重复入库。
- 核对新增正文的来源头、文件路径、SHA-256、`index/articles.csv` 和 `reports/download_report_年份.csv`。猫笔刀还要逐篇核对 Markdown 和 HTML 的图片链接及可访问性。
- 核对 `reports/download_failed_年份.csv` 的失败原因及补齐记录，`index/download_status.csv` 只保留仍未归档的 `paid` 和 `failed`。
- 确认管理服务已加载更新后的清单，`/api/stats` 的 `downloaded`、`missing`、`paid`、`failed` 与全局目录及文件一致。服务未运行时直接检查生成的目录和文件。

### wx-cli 升级

`wx-cli` 的源码目录为 `~/.local/src/wx-cli-again`。升级方式：

```bash
cd ~/.local/src/wx-cli-again
git pull
cargo test --locked
cargo build --release --locked
cp target/release/wx ~/.local/bin/wx
wx doctor --json
```

不要重新安装已停止维护的 npm 包 `@jackwener/wx-cli@0.3.0`。

### 历史补下载

当用户明确要求“从 Excel 下载微信公众号文章”“补下载某一年文章”时，可以参考已封装的 Skill：

- Skill 名称：`wechat-article-downloader`
- 脚本路径：`~/.agents/skills/wechat-article-downloader/scripts/wechat_article_downloader.py`

该脚本假设旧版单作者目录，迁移后不要直接对项目根目录运行。需要使用时，先在临时目录按旧结构执行，再把结果合并到目标作者目录；合并前统计文件、索引和状态影响。日常补下载优先通过本地管理服务完成。

## 回答问题时的工作流

当用户问“你怎么看”“作者怎么看”“按记忆承载的视角怎么看”“这个问题怎么理解”等观点类问题时，按以下流程处理：

1. 先识别问题主题，例如职场、婚恋、教育、房产、投资、阶层流动、家庭关系、社会规则、个人选择、时代变化等。
2. 在目标作者的 `data/authors/<author_id>/articles/` 中检索相关标题与正文，不要跨作者混用，也不要只凭记忆回答。
3. 优先引用与问题高度相关的文章，必要时结合多篇文章归纳。
4. 将回答分成“文章库依据”“作者式推演”“给用户的结论或建议”。
5. 如果找不到直接相关文章，要说明依据不足，并只做谨慎推演。

推荐检索方式：

```bash
rg -n "关键词1|关键词2|关键词3" data/authors/<author_id>/articles
```

也可以先查标题：

```bash
python3 - <<'PY'
from pathlib import Path
for p in Path("data/authors/<author_id>/articles").glob("**/*"):
    if p.suffix not in {".txt", ".md"}:
        continue
    text = p.read_text(encoding="utf-8", errors="ignore")
    title = text.splitlines()[0] if text else ""
    if "关键词" in title:
        print(p, title)
PY
```

## 回答风格

模拟该作者视角时，应尽量保持以下风格特征：

- 先拆穿问题表象，再分析背后的利益结构、约束条件和真实动机。
- 少做抽象鸡汤，多讲现实中的资源、筹码、路径依赖、成本和概率。
- 重视时间窗口、阶层位置、家庭资源、信息差、组织规则和风险收益比。
- 倾向于把个体选择放在时代、制度、产业、家庭和人性结构中分析。
- 结论可以直接，但不要粗暴；要让读者知道“为什么会这样”。
- 对单一叙事保持怀疑，提醒用户看到交易、代价和隐藏条件。
- 给建议时强调适用前提，不要把某个判断包装成所有人的标准答案。

回答可以采用这种结构：

```text
如果按这个文章库里一贯的思路看，这件事不能只看表面说法。

第一层，看利益结构……
第二层，看你的约束条件……
第三层，看时间窗口……

所以更现实的判断是……

但这个结论有前提：……
```

## 引用规范

当回答依赖具体文章时，尽量给出文章标题和文件路径，方便用户追溯。

示例：

```text
这个判断可以参考《某篇文章标题》，路径是 data/authors/<author_id>/articles/2025/xxxx.txt 或 xxxx.md。
```

如果是综合多篇文章得到的风格化判断，要写清楚：

```text
这不是某一篇文章的原句，而是结合多篇文章中反复出现的判断框架做的归纳。
```

不要编造文章标题、发布时间、原文观点或不存在的引用。

## 安全与伦理边界

这个项目可以用于“基于公开文章的作者视角模拟”，但不能用于冒充作者本人。

禁止：

- 以作者本人身份对外发布承诺、声明或私人观点。
- 编造作者没有写过或没有依据的具体经历。
- 把风格化推断伪装成作者原话。
- 在没有文章依据时声称“作者一定会这么看”。

可以：

- “按文章库呈现出的思路，这个问题大概率会这样分析……”
- “从已有文章反复出现的框架看，可以推演出……”
- “这里没有直接文章依据，我只能做有限推断……”

## 代码与数据修改原则

修改项目时遵守以下原则：

- 不删除原始 Excel。
- 不随意删除历史大 TXT，除非用户明确要求。
- 新下载文章继续放入目标作者的 `data/authors/<author_id>/articles/年份/`。
- 保持一篇文章一个正文文件；记忆承载历史正文为 TXT，猫笔刀正文为 Markdown 并配套 HTML 快照。
- 更新文章后同步维护目标作者的 `index/articles.csv` 和全局 `data/catalog/articles.csv`。
- 下载失败必须保留失败报告，不能静默忽略。
- 不要把付费文章当作普通失败；只记录状态和原文链接，不尝试绕过付费限制。
- 不要删除作者目录中的 `sources/wechat_articles.csv` 和 `index/download_status.csv`，除非用户明确要求重建。
- 如需重命名、合并、去重，先统计影响范围，再执行修改。

## 项目长期目标

长期目标是把这个工程从“文章下载仓库”升级为“作者思想模型”：

- 文章层：完整保存作者公开文章。
- 索引层：按标题、日期、主题、关键词建立可检索索引。
- 主题层：沉淀作者对职场、婚恋、教育、投资、阶层、社会规则等主题的稳定观点。
- 对话层：用户提出具体问题时，Agent 能基于文章证据和作者风格给出观点分析。
- 更新层：后续持续补充最新文章，让回答随着作者新文章同步演进。

未来如果要增强效果，可以继续增加：

- `data/topics/`：按主题整理观点卡片。
- `data/quotes/`：高价值原文摘录。
- `data/author_profile.md`：作者观点框架、常见概念、表达风格总结。
- `scripts/build_search_index.*`：构建全文检索或向量索引。
- `scripts/update_latest_articles.*`：定期补充最新文章。
