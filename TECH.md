# MTH028 / MTH026 刷题站 · 技术说明

> 给接手这个仓库的 AI agent / 开发者看的：**代码怎么跑、数据长什么样、接口有哪些、改哪里安全、哪些坑已经踩过**。
> 先读第 0 节和第 11 节，能省掉 80% 的返工。最后更新：2026-11-09。

---

## 0. 一分钟上手

```bash
cd <repo>                                   # 仓库根目录就是线上站点的真身
MTH026_ROOT=$PWD MTH026_DB=/tmp/dev.db MTH026_PORT=8088 python3 server/server.py
# 浏览器打开 http://localhost:8088/          → MTH028（默认）
#          http://localhost:8088/mth026.html → MTH026
#          http://localhost:8088/admin       → 后台（需要 MTH026_ADMIN_PW）
```

只改题库、不动后端时，可以不启服务：直接改 `bank.js`，刷新页面即可（`bank.js` 是 `no-cache`）。

重建题库（数据驱动，一条链）：

```bash
cd mth028
python3 build/extract_v2.py          # 45 份 PDF（Q/B/H 三批，各 15 份）→ data/extract_v2.json（675 条原始记录）
python3 build/select_items.py        # 定答案、标模板/变体 → selection.json(285)/selection_all.json(675)/duplicates.json
python3 build/render_crops.py --in data/selection_all.json        # 出图          → out/img/{q,a}/<qid>.png + data/crops.json
python3 build/map_topics_v2.py       # 归考点        → data/topic_map.json
python3 build/merge_bank.py          # 落成 4 个文件  → data/quiz_{index,structured}.json
python3 build/assemble_bank.py       # 合 bank.js    → out/bank.js
python3 build/export_bank_index.py   # 后台用索引    → out/bank_index28.json
```

---

## 1. 仓库结构：哪份文件是真身

| 路径 | 角色 | 说明 |
|---|---|---|
| `index.html` | **MTH028 前端（真身）** | 单文件 SPA，含全部逻辑；线上就是这份 |
| `mth026.html` | MTH026 前端（真身） | 旧的单文件站，不与 028 共享 JS |
| `bank.js` | **MTH028 题库（真身）** | `window.MTH028_BANK = {...}`，840 条记录（355 个模板 + 485 个变体），来自 Q1–Q3 / 题库2 / HJT / Quiz 4–5 四批导出 |
| `app.css` / `katex/` | 样式与公式 | 028 与 026 共用 |
| `img/q/<qid>.png` `img/a/<qid>.png` | 028 题图 / 答案图 | 每个 item 两张 |
| `q/` `pq/` | 026 的题图（351 + 323） | 命名与 028 无关 |
| `admin.html` | 后台控制台 | 同时管 026 和 028（`bank28` 系列接口） |
| `server/server.py` | **后端（真身，约 1600 行）** | 标准库 `http.server`，无第三方依赖 |
| `mth028/build/*.py` | 题库管线 | 不在运行路径上，只产出数据 |
| `mth028/data/*.json` | 管线的中间与最终数据 | 见第 6 节字典 |
| `mth028/out/` | 构建工作区（`bank.js`/`img`/`index.html` 的暂存） | 同步进仓库根后才上线 |
| `mth026/…`、`tools/` | MTH026 的生成脚本与素材 | 028 不依赖 |

> **别搞错**：仓库根的 `index.html`、`bank.js`、`img/`、`server/server.py` 才是线上运行的；`mth028/out/` 只是我构建时的暂存目录。改前端要在 `index.html` 上改，不要只改 `mth028/out/index.html`。

---

## 2. 运行时架构

```
浏览器 ──GET 静态──> server.py ──> ROOT 目录（/var/www/mth026）
   │                    │
   │                    └──> SQLite（/opt/mth026/data/app.db，WAL）
   └──JSON API──────────> /api/*（账号、进度、后台）
```

- 单进程 `ThreadingHTTPServer`，`systemd` 托管（`mth026.service`）。
- 静态与 API 同一个端口（8088），由 `App.do_GET/do_POST` 先看路径前缀：`/api/` 走 `_api`，其余走 `_static`。
- 没有模板引擎、没有构建步骤：改完文件刷新浏览器即生效（`bank.js`/`index.html`/`img/` 都是 `no-cache`）。

---

## 3. MTH028 前端（`index.html`）

### 3.1 结构

整个脚本是一个 IIFE：

- 内部所有函数、`ITEMS`/`TOPICS`/`BYTOPIC` 都在闭包里；
- 结尾 `G.MTH028_APP = API` 把**只读数据 + 纯函数**暴露给外部（`window.MTH028_APP`）；
- `GLOBAL_HANDLERS` 里的函数被挂到 `window`，因为 HTML 里用的是内联 `onclick="..."`。

```js
// 想在外面跑断言（Node 或浏览器控制台）：
const A = window.MTH028_APP;
A.ITEMS.length; A.BYTOPIC['2.1']; A.gradeChoice(A.ITEMS[0], 'B');
```

> 新增一个按钮/交互：若用内联 `onclick`，函数必须进 `GLOBAL_HANDLERS`，否则 `ReferenceError`（历史上踩过，整页按钮全废）。

### 3.2 视图与路由

纯 hash 路由，无 History API 兜底：

| hash | 视图函数 | 作用 |
|---|---|---|
| `#home` | `viewHome()` | 首页：考点掌握度、开始智能轮次 |
| `#ref` | `viewRef()` | 考点梳理（方法卡、公式、易错点） |
| `#bank` | `viewBank()` | 题库索引（按类型/章/搜索） |
| `#exam` | `viewExam()` | 模拟卷：25 题 / 90 分钟，交卷后才给答案（详见 3.8） |
| `#preview` | `viewPreview()` | 预览板：题目 + 答案直接展示，不计分 |
| `#fav` | `viewFav()` | 收藏 |
| `#mistakes` | `viewMistakes()` | 错题本（双层：latest + archive） |
| `#glossary` | `viewGlossary()` | 术语表 |
| `#quiz` | `viewQuiz()` | 答题卡（不写 hash，刷新回首页） |
| `#res` | `viewRes()` | 一轮结束的结果页 |

`route(v)` 是唯一入口；`HASHV`/`HASHROUTE` 两个表在文件中部。

### 3.3 item 数据模型（`normItem` 输出）

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | int | **进度主键**。规则见 7.1，改动会让学生进度错位 |
| `qid` | str | 内部标签 `p3-13` / `b8-07`，只用于图片与数据 join |
| `label` | str | 显示用三级编码 `1.2.3-04`；变体为 `1.2.3-04-v2` |
| `quiz`,`qno` | int | 来源文件与题号（`quiz` 21–35 表示题库2） |
| `type` | `choice`\|`fill`\|`cloze` | 决定判分与输入框数量 |
| `blanks` | int | choice 为 0，fill 为 1，cloze 为 2/4 |
| `key` | str\|null | choice 的正确答案字母 |
| `answers` | str[]\|null | fill/cloze 的逐空答案 |
| `answerText` | str | 展示用参考答案（可能来自 AI） |
| `answerSource` | `pdf`\|`ai`\|`pdf-crop`\|`none` | 答案出处 |
| `aiGenerated` | bool | true → 页面显示「答案由 AI 生成」横幅 |
| `answerImg` | str\|null | 原卷反馈卡截图 |
| `img` | str | 题目截图（**唯一可靠题面**） |
| `topic` | str | 小节 id，如 `2.3`（由 `sub` 推出，不独立判定） |
| `sub` | str\|null | **二级考点 id**，如 `1.2.3`（见 3.3.2） |
| `src` | str | 原始来源题号 `Q1-01` / `B8-07` / `H2-15`，只用于回溯原卷 |
| `chapter` | int | 0/1，由 `topic` 推导 |
| `stem` | str | OCR 文本，**无空格、顺序会乱**，只用于搜索 |
| `options` | str[] | `["A","B","C","D"]`，只给按钮用 |
| `notes` | str | 备注（复杂答案/自评等） |
| `variantOf` | str\|null | **模板归并键**。null = 该模板的代表；否则是它所属模板的 `qid`。见 3.3.1 |

**`normItem` 是白名单**：`bank.js` 里新增一个字段，必须同时在 `normItem` 的返回对象里
加一行，否则该字段在页面里恒为 undefined（`variantOf` 第一次上线时就踩了这个，
表现是 675 条全被当成模板、`MAIN` 长度等于 675）。

#### 3.3.1 模板与变体（285 / 675）

Moodle 每次 attempt 重抽数字，同一道题因此有多个版本。数据层两者都留：

* `MAIN = ITEMS.filter(function(it){ return !it.variantOf; })` — 285 个模板。
* `VARIANTS[模板 qid] = [变体 id…]`，`REP_OF[变体 id] = 模板 item`。

**计数/列表/调度一律走 `MAIN`**：`BYTOPIC`、首页统计（`overall()` 只数 `ISMAIN`）、
题库页网格、预览列表（收藏页例外，见下）、`pickSmart`。**直接按 id 打开的路径走
`ITEMS/BYID`**：`startSingle(id)`、错题本、收藏页（收藏可以落在变体上，所以
`pvList()` 在 fav 范围下用 `ITEMS` 而不是 `MAIN`）。

变体在题卡底部以 `<details class="vbox">` 呈现（`variantsBlock(it)`）：模板卡列出全部
变体，变体卡列出「模板 + 其余兄弟」。**现在 390 个变体全部可判分**：原先没有印刷答案的 89 条
已按模板算法补答并打 AI 标（`MTH028_AI_Answers.md`），chip 不再出现「自评」。
（`revealSelf()` 的自评通道仍然保留，用于以后新增但尚无答案的题。）

#### 3.3.2 二级目录（`sub`）与题号

`data/subtopics.json` 是唯一权威：26 个考点，每个带 `id`（`1.1.1`）、`topic`（所属小节）、
`zh` / `en`、`src`（课件的模块·考号，如 `课件 M1 · 1.2`）。

分类器 `build/classify_subtopics.py` 用 `data/subtopic_rules.json` 的正则打分（同一考点可有多条规则，
权重相加取最高），人工修正写 `data/subtopic_overrides.json`（`{qid: "1.2.3"}`）。
关键不变量：

1. **`topic` 由 `sub` 推出**，不再独立判定——第一版关键词分类器把线性无关、向量运算、列空间
   都塞进了 1.1，这次一并纠正（1.1 由 63 题降到 33 题）。
2. **变体必须继承模板的 `sub`**（`variant-of-rep` 修正）：同模板的两次导出的 OCR 文本会有细微差别，
   否则同一道题会被拆到两个小节（曾出现模板在 2.3.2、变体落在 1.1.1）。
3. 题号在 `merge_bank.py` 里生成：按 `(sub, quiz, qno)` 排序，每个考点内 `01..nn`；
   变体不占位，编成 `<模板题号>-v<k>`。`id` 不变，所以进度、收藏、错题本不受影响。

前端：`SUBMAP` / `SUBSOF[topic]` / `BYSUB[sub]`，题库页三行筛选（章节 → 小节 → 二级考点），
考点梳理页每个小节下列出考点与题量，题卡头部显示 `1.1.2 初等行变换` 胶囊。

`bank.subtopics` 也要过 `normaliseBank()`——它同样是白名单，忘了加就会被整段丢掉，
表现为所有 `sub` 变成孤儿 id、题库页二级考点行空白。

### 3.4 两层存储

```js
localStorage['mth028.en.v1']          // 游客桶
localStorage['mth028.en.v1@<name>']   // 登录后的账号桶
```

```js
store = {
  h:    { "<id>": {ok:bool, t:ms, a?:答案, resp?:string|string[], self?:1} },  // 最近一次作答
  fav:  { "<id>": 毫秒时间戳 },        // 收藏；负数=取消收藏的墓碑，绝对值大者胜
  miss: { "<id>": {n,first,last,rep,repAt} }, // 追加式错题档案，答对只置 rep=true，不删行
  streak: int, best: int
}
```

关键规则：

- **切换账号只换桶，不合并**：`switchOwner(name)` 重新 `loadBucket`；所以 A 的记录不会流进 B。
- 游客首次登录时，游客桶**折叠**进账号桶（`mergeInto`），这是唯一一次跨桶合并。
- `fav` 用带符号时间戳做「最后一次操作胜出」，离线/多设备也不会把取消收藏又翻回来。
- 服务端 401 时走同一条换桶路径，然后降级为游客。

同步：`save()` 防抖 → `schedulePush()` → `PUT api/progress28`（全量 `{h,fav,miss,streak,best}`），响应是整个合并后的 store，前端再 `mergeInto` 覆盖本地。**后端永远做合并，不做覆盖**（见 5.7）。

### 3.5 判分

```js
autoGradeable(it)   // choice: !!key；fill/cloze: answers 长度 == blanks
gradeChoice(it, L)  // 字母比较
gradeFill(it, v)    // ansEqual(v, answers[0])
gradeCloze(it, vs)  // 逐空 ansEqual，per[] 给出每空对错
ansEqual(a, b)      // 归一后比较：全角→半角、−/–/— → '-'、去空格与尾部标点
                    // 数值走容差（相对 1e-4）；"1/2" 与 0.5 互认（fracVal）
```

判不了分的题（`answers=null` 且没有 key）会走 `revealSelf()`：显示原卷答案图 + 「我答对了 / 我答错了」自评按钮，记 `self:1`。

### 3.6 智能轮次（`pickSmart`）

轮次的**单位是二级考点**（`SUBGROUPS`，25 个），不是小节。一个小节拆成两个考点
（如 1.1 = 1.1.1 + 1.1.2）就在一轮里出两道题，所以一轮是 25 题而不是 12 题。

1. **阶段 1 覆盖**：`untouchedGroups()` = 该 `sub` 的 `done===0`，按考点顺序优先出一个没做过的题；
2. **阶段 2 弱点（2026-11-14 重写）**：候选**只取本轮还没过过的考点**（`cycleState().seen` 之外的），
   再按 `weakness(diag(sub))` 取最高。旧实现是对**全部**考点取全局最大，结果第一轮的 4 个错题考点
   永远最高分，轮轮只推那 4 个、其它 21 个考点饿死，计数卡在 4/25（它们早就在 `seen` 里，重复标记
   不会增长）。现在的语义是：**一轮把 25 个考点走完**，弱的先走，走完才 `n+1` 并清空；
3. **跳过此题 = 记为答对**（2026-11-12 改）：`skipQ()` 不再往 12h 跳过池写东西，而是
   `recordAttempt(it,true,{a|resp})` 直接把这道题记成正确（选择题存 `a = it.key`，填空/多空存
   `resp`），覆盖度 +1，然后 `start('smart')` 出下一题。首页的「已跳过」只剩考点口径。
   **跳过考点**：`skipTopic()` 只把 `it.sub` 放进 12h 跳过池，**不调用 `markCycle()`**——
   被跳过的考点会从本轮池子里移除，若还算作「已过」会让本轮提前结束、下一轮永远差一个考点；
4. 同一考点内 `pickFrom()` 先出没做过、再出错题、最后出最久未见的；
5. 轮次计数 `markCycle(gid)` 的阈值是 `roundGroupCount()`：**非空且未被「跳过考点」的二级考点数**
   （不是固定的 25）。所以跳过某个考点后首页会显示 `x/24`，本轮仍能正常收尾；
6. 防卡死兜底：如果本轮待过的考点被 12h 的**单题跳过池**整组遮住（`pickFrom` 全返回 null），
   `pickSmart()` 会清空 `store.skip` 再来一次——阶段 1 和阶段 2 各有一处。

`diag(gid)` 同时接受小节 id 与考点 id：`BYTOPIC[gid] || BYSUB[gid]`，两套 id 空间不重叠
（`1.1` vs `1.1.1`），所以首页小节行的汇总与考点行的明细用的是同一个函数。

首页「Topic mastery」把考点作为小节行的下一级：行内 `▸` 按钮（`toggleSec(sectionId)`）展开
`#sbr<section>`，每条考点行点击即 `startSub(subId)` 只练该考点。

### 3.7 后台改答案的即时生效路径

```
后台 POST /api/admin/bank28/ans  →  bank_overrides28 表  →  GET /api/overrides28
   →  页面 boot 时 applyOverrides28(ov)：按 item.id 覆盖 it.key / it.answers
```

所以**后台改答案不需要重建 bank.js**，也不需要重启服务；代价是覆盖只存在数据库里，重建 `bank.js` 不会丢它（这是有意的）。

### 3.8 模拟卷（mock paper）

顶栏 `Mock`（`route('exam')`）进入，三个界面：`examIntro()` 说明页 → `examPaint()` 答题页 →
`viewExamRes()` 结果页。状态机只有一个对象 `exam`。

**抽题 `examDraw()`**：从 `MAIN`（285 个模板，不含变体）抽 25 题，**每个二级考点恰好 1 题**
（25 个考点 = 25 题），最后按考点顺序排序，读起来就是一张从 1.1 到 2.8 的真卷。

题型配比 `EXAM_MIX = 17 choice / 5 fill / 3 cloze`。这不是随手定的：cloze 只存在于
1.5.1 / 1.8.1 / 2.3.2 三个考点，能出填空的考点一共 8 个（含这 3 个），所以在「一考点一题」
的约束下非选择题最多 8 道 —— **17/5/3 已经是这张卷子能做到的最均衡配比**。分配顺序是
cloze → fill → choice（稀缺的先分），配比才不会随洗牌漂；某个考点供不出所需题型时，
该题回落到本考点还有的题型，所以改题库后也不会抽不满 25 题。

| 关注点 | 实现 |
|---|---|
| 状态 | `exam = {on,list,i,ans,start,deadline,submitted,res}`；`ans[item.id]` 是 `{a:'B'}`（选择）或 `{resp:['4','2']}`（填空/多空） |
| 作答期反馈 | **不写 `store.h`、不渲染 `.fb`**，所以页面上看不到任何对错 |
| 计时 | `deadline = start + 90min` 是绝对时间戳，不是每秒自减；`examTick()` 每秒只刷 `#exClock`，归零自动 `examSubmit(true)` |
| 刷新续考 | 每次作答 `examSave()` 写 `localStorage[lsKey()+'.exam']`（游客 `mth028.en.v1.exam`，登录用户 `…@<user>.exam`）；`examLoad()` 校验 25 题 + `deadline > now` 才恢复，交卷即删 |
| 右侧答题卡 | `examSideHtml()` 渲染 25 个 `.ex-cell`；`done` 由 `examIsDone()` 判定（多空必须每空都填）；点击 `examGo(k)` 跳题并回到页首 |
| 填空输入 | `oninput → examType()` 只补计数和格子状态，**不整页重绘**（重绘会丢焦点）；选项点击会重绘，但恢复 `scrollY` |
| 交卷 | 逐题 `gradeChoice/gradeFill/gradeCloze`；**只有已作答的题**写 `recordAttempt()`（进进度与错题本），空题只算卷面分不写进度，避免计时结束留空把正确率带崩 |
| 结果页 | 总分按 25 题算（空题算错）+ 分题型小计 + 每题「你的答案 / 正确答案 / ✓✕—」，点行展开原题与答案裁图；AI 补答的题带 AI 标记 |

键盘：`A–D` 选项、`←/→` 翻题；答题时 **Enter 不会触发交卷**（`onKey` 在 `curView==='exam'`
时提前 return，避免落到「点最后一个 `.pri` 按钮」的老逻辑上）。

### 3.9 考点练习（Topic mastery → drill）

首页 / 考点梳理里点某个小节或二级考点进入的是「考点练习」，`start('topic'|'sub')`。

- **默认从没做过的题开始**：`drillOrder(ids)` 把这一组题分成 `未做 → 做过错 → 已做对` 三段再拼接，
  段内保持题号顺序。所以 `round.list[0]` 永远是最该练的那一道；全做过了就落在错题上，不会又从第 1 题从头背。
  排序只影响本轮顺序，不影响题号、筛选和面板以外的任何地方。
- **左侧题号表**（`drillSideHtml()`，复用模拟卷的 `.ex-side/.ex-cell` 样式，包在 `.qn-wrap` 的两列网格里）：
  绿色 = 做对、红色 = 做过错、白 = 未做、蓝框 = 当前题；表头显示还有多少题没做。
- **点题号 = 回看**：`jumpTo(k)` 会把 `store.h` 里那次作答还原到卡上（上次选的选项、上次填的值、
  当时的对错），并出现「重做这题」；`retryCurrent()` 只是把卡清空重新作答，不删记录。
  「下一题」仍是空白卡，保持"往前走就是真练"的语义。
- **跳过**：`skipDrill()` 跳到**下一道还没做过的题**，只移动、不写任何记录（和智能轮的
  `skipQ()` 完全不同，后者是"记为答对"）。面板和卡片底部各有一个入口。
- `startSingle()`（题库/预览/错题本点单题）和智能轮没有题号表，仍是原来的单卡布局。

### 3.10 预览 / 收藏（Preview & Favourites）

两者共用 `renderPv(mode)`，`mode='preview'` 走全库、`mode='fav'` 只走收藏。

- **布局同考点练习**：左边题号表、右边一张卡（`pv-split`）。题号表是**当前筛选结果的全集**
  （默认 285 题），按二级考点分组：组头是 `1.2.3 + 中文名`，格子是该考点内的题号（`01`、`02`…），
  `title` 里带完整题号与做题状态，颜色同样是 绿/红/白，当前题描边。
- **快捷跳转**：`pvJump(k)` 直接换卡（不翻页），`pvStep(±1)` 上一题/下一题，`pvGo(id)` 按 item id 定位；
  预览/收藏页支持 `← →` 键。跳转后 `pvScroll()` 把卡片顶到 topbar 下方（面板是 sticky，不会跟着跑）。
- **筛选**：题型 / 章 / 考点 / 搜索沿用原逻辑（`pvList()`），任何筛选变化都回到第 1 题；
  搜索框只重绘卡片与题号表（`pvPaint`），不重建输入框，所以不会丢焦点。
- 题号格只显示本组内的尾号，避免 232px 宽放不下 `1.2.3-04`；找具体题仍然靠筛选或搜索。
- **必须先按小节排序再分组**（026）：题库不是按教学顺序存的，第二批（id 352–511）和第三批（id 512–580）
  都带 9.6–10.10 的题，直接按 id 列会把 10.1 印成好几块。`pvList()` 结尾用
  `SECORD`（小节在 `SECS` 里的下标）排序，同节内 Q 在 P 前、各自按题号递增。
- 026 的 `UNI` 里 `p` 只是 Q/P 标记（P 项固定 1），真正的原卷题号在 `lb`（`P12`），
  格子显示要用 `it.lb`，写成 `'P'+it.p` 会让所有原题格都变成 `P1`。
- 收藏页在没有任何收藏时渲染 `pvEmptyHtml()`，此时不渲染题号表。

### 3.11 第三批题（Quiz 4–5，2026-12-07）与管理后台升级

**题库**：新增 10 份 Moodle 导出（16–25.pdf，Practice Quiz 4/5 各 5 次作答），150 条记录、
70 个新模板。现在 **825 条 = 355 模板 + 470 变体**，22 个小节、3 章、39 个二级考点。

- 解析器原来只认大写 `A.` 选项；Quiz 4–5 印的是 **`a. b. c. d.`**，选项全被丢掉。已改成
  `[A-Ea-e]\.` 并统一转大写，选择题从此 510/510 全部有答案。
- **id 段**：新批次占 `80xxx–89xxx`（`80000 + (quiz-16)*1000 + qno`），否则 quiz 21–25 会和
  题库2 的 21000+ 撞车（第一次重建就出现 75 个重复 id）。
- **去重按批次隔离**：新题不能折进 Quiz 1–3 的模板里（会隐藏新题并偷走旧 id）。加了
  `batch()` 判断后，旧 285 个代表题 **0 丢失、id 0 变化**。
- 新增第 3 章「行列式与特征值」：3.1 行列式、3.2 秩与零空间、3.3 基/坐标/列空间、
  3.4 特征值与特征向量、3.5 行列式运算与逆矩阵，共 13 个二级考点；70 道新题按关键词
  写进 `subtopic_overrides.json`（人工归类，不走规则）。
- 10 道原本没有答案的填空题由人工计算后写进 `answer_fixes.json`（AI 标记），p17-11 选择题
  补 D；仍有 **39 条新变体**（同一模板的另一组数字）保留自评通道。

**管理后台**（`admin.html` + `server.py`）：

- 题库筛选升级：新增 `ch`（章）、`sub`（二级考点）、`sort`（题号/小节/id/修改优先），
  状态新增 `ai` / `main` / `variant`；行内返回 `sub`、`ch`、`ai`、`variantOf`。
- 新增 **Overrides 覆盖** 页：`GET /api/admin/overrides28` 只列被人工改过答案/备注的题，
  显示原始→覆盖后、时间，支持一键恢复（`bank28/ans` 传 `a:null`）与导出 CSV。
- 新增 `GET /api/admin/taxonomy28`：章/二级考点清单（带题量），用于填充筛选下拉。
- 仪表盘加「题库健康」：总条数、模板、变体、缺答案、AI 补答、人工覆盖。
- 操作日志加即时过滤（动作/用户/IP）；登录页副标题改为真实规模。
- 索引 `bank_index28.json` 增加 `ai` / `variantOf` / `sub` / `src` / `subtopics` / `chapters`。

### 3.12 第六次 Quiz 4 作答（2026-12-08）与「追加而非重建」的规矩

`XiaoYi/MTH/1.pdf` 是 028 Practice Quiz 4 的又一次作答，15 题，全部是已有模板的另一组数字。

**不要重跑 `select_items.py` 来收这类重复作答。** 去重是顺序敏感的：`pool = sorted(rows, key=rank)`
之后，同组里第一个命中的代表就赢；只要 `rank` 有任何变化（哪怕只是给新批次降权），
合并链就会改道，原本的代表（`b6-01`、`p18-02`、`p25-07` 等）会被别的副本顶掉，
题库里那道题的 `id` 随之改变，学生的进度和收藏就指向了错题。
实测：加 `26.pdf` 重跑，355 个代表里丢了 3–8 个；把已发布代表塞进 LEGACY 也没用，
因为 `rank` 的前三项（有 key / keyConf / Correct）会先决定胜负。

所以这批用 `build/append_p26_variants.py` **直接在 `out/bank.js` 上追加**：

- 15 条记录，`id` 90001–90015，`variantOf` 手工指向已发布的代表（逐题核对过题干与选项）；
  `p26-01` 是 IMT 的另一种问法（"Ax=b consistent for every b"），挂在 `p16-13`（3.2.3-01）下。
- `label` = 模板 label + `-vN`，N 是该模板已有变体数 + 1。
- 题图/答案图用 `render_crops.render()` 单独渲染（`img/q/p26-XX.png`、`img/a/p26-XX.png`）。
- `meta` 同步为 total 840 / main 355 / variants 485；`bank_index28.json` 追加同样的 15 行。

结论：**新批次如果是"已有 quiz 的又一次作答"，走追加脚本；只有出现新模板时才重跑管线。**

---

## 4. MTH026 一侧（改动前必读）

- `mth026.html` 是独立单页，进度走 `api/progress` + `progress` 表；028 走 `api/progress28` + `progress28` 表。
- 后端里有 `clean_progress`/`merge`（026）与 `clean_progress28`/`merge28`（028）两套。**不要把 028 的字段塞进 026 的清洗函数**：026 的白名单会把 `h[].a` 截成单个字母、丢掉未知字段，028 的填空答案（如 `-13`、`["4","2"]`）会被静默抹掉。
- 两侧共享 `users`、`sessions`、`audit` 与后台账号，但答案/收藏/错题互不可见。

### 4.0 MTH026 与 MTH028 对齐的交互（2026-12-06）

028 那套「左侧题号表 + 回看 + 跳过」已经在 026 上同步，两个模块现在同一套操作：

- **考点练习**（`startTopic` / `startTopicAll` / `startTopicPq` → `mode:'topic'`）：
  `drillOrder()` 把这一组排成 `未做 → 做过错 → 已做对`，`round.list[0]` 永远是最该练的一道。
  左侧 `drillSideHtml()`：绿=做对、红=做过错、白=未做、蓝框=当前，表头显示还有多少未做；
  `jumpTo(k)` 回看（`replayAttempt()` 把上次的字母放回卡上，P 题有印刷答案时同样适用），
  `retryCurrent()` 清空重做，`skipDrill()` 跳到下一道没做过的题且**不写记录**。
  卡片底部与面板各有一个 Skip 入口。
- **预览 / 收藏**：`pv-split` 左题号表 + 右单卡。题号表是当前筛选的全集（默认 834），
  按小节分组（组头 `3.1 名称`，格子是 Q 号或 P 号），`pvJump/pvStep` 换卡、`← →` 可翻；
  `pvScroll()` 只在卡片不在视野内时才滚动，避免点一下就跳走。
- **跳过此题 = 记为答对**：`skipQ()` 直接写 `{a:q.a, ok:true}`（没有印刷答案的 P 题退回 12h 跳过池）。
- **跳过这类**：`skipSec()` 只进跳过池，**不再 `markCycle()`**；轮次分母改为
  `roundGroupCount()` = 非空且未被跳过的小节数，跳过一个小节后首页显示 `x/66` 仍能正常收尾。
- **智能轮次**：阶段 2 只在「本轮还没过的小节」里按 `weakness` 挑，避免第一轮错题小节永远霸占推荐；
  未做小节若整组被单题跳过池遮住，会清空跳过池重试。
- 分页/编号差异：026 没有二级考点（`sub`），题号表用小节分组；Q 用数字、P 用 `P{n}`。

### 4.3 小节细分：9.7 与 10.6（2026-12-13）

`build/split_sections.py`（幂等）把一个「混着好几种套路」的小节拆成可单独练的子小节：

| 原小节 | 拆成 | 题量 |
|---|---|---|
| 9.7 最值应用 | 9.7.1 纸盒展开 / 9.7.2 内接圆柱 / 9.7.3 内接矩形 / 9.7.4 最近点 | 8 / 8 / 8 / 7 |
| 10.6 几何意义 | 10.6.1 速度图位移与路程 / 10.6.2 取整函数 | 7 / 6 |

- 分类依据是每道题的解析文本（`cut size` / `similar triangles` / `half-width` / `squared distance`；
  `velocity graph` / `floor function`），31 + 13 道全部命中，没有漏的。
- **10.6 没有「面积」题**：现有 13 道只有速度图（7）和取整函数（6），所以只建了两个子小节。
- 小节 id 变成四段（`9.7.1`），前端所有地方都用字符串查 `SECMAP`，没有按 `split('.')` 解析 id 的代码，因此无需改。
- `ref` 卡片跟着替换（9.7/10.6 各一张 → 4 + 2 张），sections 67 → 71。
- **轮次计数要过滤失效 id**：老用户 `cyc.seen` 里可能还留着 `"9.7"`，它会永远不满足分母。
  `seenCount()` 只统计 `SECMAP` 里存在的 id，`markCycle()` 也改用它。
- 后台 `bank_index.json` 的 `s` 同步改成子小节，共 44 行。

### 4.5 题卡解析：优先用原卷的逐步解答（2026-12-13）

第二批（352–511）和第三批（512–580）的题图是从 Moodle review PDF 直接裁的，PDF 每道题的
**反馈卡里就有完整的解题步骤**（`Answer: …` + `1. … 2. … 3. …` + `The correct answer is: …`），
带这道题自己的数字。原来的 `en`/`zh` 是按题位复用的方法级说明，不写数字，学生觉得空泛。

- 从 `rects.feed` 裁反馈卡，3× 渲染，存 `qs/q{id}.png`（138 张：第二批 99 + 第三批 39，
  其余题来自"未作答"的 attempt，本来就没有反馈卡）。
- `DATA.items` 里给这 138 条加 `"sol":1`；题卡作答后若 `q.sol` 为真就显示这张图，
  下面只保留一小段中文要点；没有图的题仍显示原来的中英解析。
- 第一批（1–351）**没有做**：它的题图是从 `MTH026_QuestionBank_EN.pdf`（带题号、另排版）裁的，
  和 Moodle 原卷不是同一版式，无法按图像对应；而且第一批的 `en` 本身就写了具体数字和推导
  （"−x²−3x+28>0 ⟺ (x+7)(x−4)<0 …"），不存在这个问题。

### 4.4 题图缓存：为什么换了图还是旧的（2026-12-13）

`/q/`、`/pq/` 原来发 `Cache-Control: public, max-age=2592000, immutable`。裁图重做时**文件名不变**
（`q360.png` 永远是第 360 题），于是浏览器一个月内都不会重新请求，用户看到的还是旧的糊图/残缺图。

- 服务端：`/q/`、`/pq/` 改成 `no-cache`（每次带 ETag 校验，没变就是 304），只有 `/katex/` 保留 immutable。
- 页面：题图 URL 统一加 `?v=4x`，把已经缓存的旧副本一次性废掉。
- 以后**再换题图**：改文件名或提升 `?v=`，否则老浏览器还是会用缓存。

### 4.2 MTH026 第三批（XiaoYi 2–11.pdf，2026-12-08）

`XiaoYi/MTH/2–11.pdf` 是 Practice quiz 4 (W10) 与 5 (W12) 的另外十次作答，
14 题 ×5 + 18 题 ×5 = 160 条，**全部落在第二批的 32 个题位上**，没有新知识点。

- **只收带绿勾的题**：160 条里 69 条有原卷 `\uf058` 勾号，其余来自"点开就交卷"的空白 attempt
  （`5.pdf`、`6.pdf`、`8–10.pdf` 的 Grade 是 0.00），页面上没有正确答案可读。
  猜一个字母会把错答案标成对的，所以这 91 条一律不收。
- `id` 512–580，`build/update_026_batch3.py` 按 `(group, qno)` 复用第二批的解析文本（`SLOTS`），
  所以新题和同题位的老题共用一套中英解析，不写死数字。
- 题图 `q/q512.png … q580.png`，裁法同第二批（擦单选圆点、`Select one:`、绿勾，裁到反馈卡之前）。
- **裁切范围要用整个 stem 卡片，不是「题干到第一行选项」**（2026-12-13 修）：第二批最初按内容区
  裁，导致 ① 卡片右侧长选项被硬切（`local minimum attained at x = 6` 后面的 `+ 2√2` 没了，
  选项字母也被切掉）② 题干下方的图像整块丢失（10.6 的速度图、10.10 的 f 图像题只剩文字）。
  现在统一 `clip = stem ± 2pt`，并且渲染 **4×（288 dpi）** —— 页面里 `.qimg{width:100%}` 会把图
  拉到容器宽，2× 的窄图（458px 拉到 722px）在 Retina 上放大 3 倍，肉眼就是「糊」。
  4× 后最窄的图也有 900–1000px，全部是缩小显示。
- 现在 **580 道精编（Q）+ 323 道原题（P）= 903 条，67 小节**；`bank_index.json` 903 行。
- 页面统计文案同步改成 903。

### 4.1 MTH026 第二批题（PDF 16–25，2026-12-05）

第一批 15 份 PDF → Q1–Q351。第二批 10 份（Practice quiz 4–5，W10/W12）再加 **160 题**，
`id` 352–511，`mth026.html` 的 `DATA.items` 现在 511 条，加 323 条 P 题共 834 条、67 个小节。

- **内容**：16–20 是导数应用（极值、二阶导判别、最值应用、中值定理、未定式极限），
  21–25 是整章积分（原函数、换元、定积分、性质、奇偶、几何意义、有界估计、FTC、变上限积分、图像判读）。
- **新小节**：`9.6 局部极值`、`9.7 最值应用`、`9.8 中值定理` + 第十章 `10.1–10.10`，
  `DATA.chapters` 多了「十 Integration 积分」，`DATA.ref` 同步补了 13 张考点卡（ref 67 条）。
- **小节不再假设连续题号**：新题追加在末尾，所以每个 section 多了一个显式 `ids` 数组，
  前端 `secIds(s)` 优先用它，三处 `for(i=s.from;i<=s.to;i++)` 已改成 `for(const i of secIds(s))`。
  `from/to` 仍保留（取 min/max），只用于旧逻辑和 PDF 生成。
- **题图**：`q/q352.png … q511.png`，直接从 Moodle review PDF 裁（`stem[0]-6` 到 `opts[1]`，
  擦掉单选框、"Select one:" 行、绿色勾，裁到反馈卡之前）。已知缺陷：个别长选项在原卷就被卡片右边缘截断。
- **答案来源**：28 题取 PDF 里的勾号字形（`\uf058`），69 题用「The correct answer is:」与选项文本精确相等，
  其余 63 题人工比对（分数在文本层会拆行，必须人工确认）。答案没有一条来自模型推算。
- **解析**：按 32 个题位（16–20 的 14 个 + 21–25 的 18 个）写的方法级双语解析，同一模板共享，
  不写具体数值，避免和另一组数字冲突。
- 构建脚本：`build/update_026_batch2.py`（可重跑，幂等：已存在的小节/题不会重复加）。

---

## 5. 后端（`server/server.py`）

### 5.1 启动参数（环境变量）

| 变量 | 默认 | 作用 |
|---|---|---|
| `MTH026_ROOT` | 脚本上一级 | 静态根目录（线上 `/var/www/mth026`） |
| `MTH026_DB` | `<root>/data/app.db` | SQLite 路径（线上 `/opt/mth026/data/app.db`） |
| `MTH026_PORT` | `8088` | 监听端口 |
| `MTH026_ADMIN_PW` | 空 | 为空则后台关闭；线上从 `/opt/mth026/admin.env` 读 |
| `MTH026_BANK_INDEX` | `/opt/mth026/bank_index.json` | 026 的题号索引（后台用） |
| `MTH028_BANK_INDEX` | `/opt/mth026/bank_index28.json` | **028 的答案索引（后台用）**，由 `build/export_bank_index.py` 生成 |

### 5.2 用户接口

所有请求/响应都是 JSON；cookie 名 `mth026_sid`（HttpOnly，SameSite=Lax）。非 GET 请求会校验 `Origin`，跨站直接 403。

| 方法 | 路径 | 请求体 | 响应 |
|---|---|---|---|
| GET | `/api/health` | — | `{ok,port}` |
| GET | `/api/me` | — | `{user:{name,display,created}}` 或 `{user:null}` |
| POST | `/api/register` | `{u,p}` | `{ok:true}` + 设 cookie；重名 409，限速 429 |
| POST | `/api/login` | `{u,p}` | 同上；密码错 401 |
| POST | `/api/logout` | — | `{ok:true}`，清 cookie |
| GET | `/api/progress` | — | 026 的 store（未登录 401） |
| PUT | `/api/progress` | store | 合并后的 store |
| DELETE | `/api/progress` | — | 清空 026 进度 |
| GET/PUT/DELETE | `/api/progress28` | 同上 | 028 的 store，PUT 用 `clean_progress28`+`merge28` |
| GET | `/api/overrides` | — | 026 的后台覆盖 `{overrides:{id:{key,answers}}}` |
| GET | `/api/overrides28` | — | 028 的后台覆盖 `{updated,count,overrides:{id:{key}|{answers}}}` |

store 形状与前端一致：`{h,fav,miss,streak,best}`，GET 额外带 `updated`（秒）。

### 5.3 管理接口（cookie `mth026_admin`）

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/api/admin/login` / `logout` | `{p}`；密码在 `MTH026_ADMIN_PW`，不是用户表里的账号 |
| GET | `/api/admin/state` | `{enabled,signed_in}`，不需要登录 |
| GET | `/api/admin/stats` | 用户数、答题量等 |
| GET | `/api/admin/users` | 用户列表 |
| GET | `/api/admin/audit` | 审计流水（最近 2000 条） |
| GET | `/api/admin/bank` | 026 题库分页 |
| POST | `/api/admin/bank/ans` | `{id,a}` 改 026 答案 |
| POST | `/api/admin/bank/note` | `{id,note}` 加备注 |
| GET | `/api/admin/bank28?q=&type=&filter=&limit=&offset=` | 028 题库分页 → `{total, rows:[{id,qid,label,type,topic,base,current,changed,note,img,answerImg,blanks}]}` |
| POST | `/api/admin/bank28/ans` | `{id,a}`；choice 只收 A–D，填空按 `blanks` 逗号分隔，空串=删除覆盖 |
| POST | `/api/admin/bank28/note` | `{id,note}` |
| GET | `/api/admin/export.csv` | 导出用户/进度 |
| POST | `/api/admin/user/{pw,reset,kick,ban,unban,del}` | 改密 / 清进度 / 踢下线 / 封禁 / 解封 / 删号 |

`bank28` 系列以 **item.id** 为键查 `/opt/mth026/bank_index28.json`；文件缺失或过期会导致「no such item」——见第 9 节。

### 5.4 数据库

```sql
users(id PK, name UNIQUE, display, salt BLOB, hash BLOB, created, banned)
sessions(token PK, uid, created, seen, ip)          -- token 存的是 sha256，不是明文
progress(uid PK, blob TEXT, updated)                 -- 026 进度（JSON 文本）
progress28(uid PK, blob TEXT, updated)               -- 028 进度
admin_sessions(token PK, created, seen, ip)
audit(id PK, ts, ip, action, target, detail)
bank_overrides(item_id PK, ans, note, updated)       -- 026 后台改答案
bank_overrides28(item_id PK, ans, note, updated)     -- 028 后台改答案
```

- WAL 模式；连接用 `sqlite3.Row`。
- 密码 `PBKDF2-HMAC-SHA256`，20 万轮，随机 16B salt；会话 token 随机、库里只存 `sha256(token)`。
- 会话有效期：用户 30 天（`SESSION_SECS`，滑动续期 `seen`），后台 12 小时（`ADMIN_SESSION_SECS`）。
- 注册/登录有按 IP 的失败限速（`FAIL_LIMIT`/`FAIL_WINDOW`）。

### 5.5 静态服务

| 路径 | Cache-Control | 说明 |
|---|---|---|
| `/`、`/index.html`、`/mth026.html`、`/bank.js`、`/app.css` | `no-cache` | 改完刷新即生效 |
| `/img/**`（028 题图/答案图） | `no-cache` | 图会随重建覆写，禁止强缓存 |
| `/q/**`、`/pq/**`、`/katex/**` | `public, max-age=2592000, immutable` | 026 题图与字体，内容不变 |
| 其他静态 | `public, max-age=86400` | 默认 |

- 所有响应带 `ETag`（mtime-size），命中 `If-None-Match` 返回 304。
- 文本类 >1KB 且客户端支持时 gzip（压缩率 >8% 才用）。
- 路径做了 realpath 越界检查，`/admin` 映射到 `admin.html`。

### 5.6 进度的清洗与合并（028）

```python
clean_progress28(payload)   # 白名单：h[id]={a,ok,t,self?,resp?}；fav→带符号 int；miss→{n,first,last,rep,repAt}
merge28(old, new)           # h 按 t 取新（整条替换，避免旧 resp 残留）
                            # fav 绝对值大者胜；miss 只增不减；streak/best 取 max
```

`a` 允许 8 字符（字母或短答案），`resp` 允许 str(≤200) 或 list(≤8)。

---

## 6. 数据文件字典（`mth028/data/`）

| 文件 | 谁写 | 内容 |
|---|---|---|
| `extract_v2.json` | `extract_v2.py` | 675 条原始记录：每题一页卡片的精确矩形、选项、印刷答案、学生填值、是否作答 |
| `selection_all.json` | `select_items.py` | **全部 675 条**（`isRep` / `variantOf`），渲染图片与后台索引用 |
| `selection.json` | `select_items.py` | 285 个模板（`variantOf=null`），只用于考点分类 |
| `subtopics.json` | 手工维护 | **二级目录权威表**：26 个考点（id / 所属小节 / 中英名 / 课件出处） |
| `subtopic_rules.json` | 手工维护 | 正则 → 二级考点，带权重；分类器读它 |
| `subtopic_overrides.json` | 手工维护 | `{qid: "1.2.3"}`，人工修正优先于规则 |
| `subtopic_map.json` | `classify_subtopics.py` | 每题最终二级考点 + 判定方式（rules / manual / variant-of-rep） |
| `subtopic_report.txt` | `classify_subtopics.py` | 被移动的题与未匹配项，改规则时先看它 |
| `selection.json` | `select_items.py` | **最终 285 条**：定好的 key/answers/blanks、去重后的代表、`aiGenerated` |
| `duplicates.json` | `select_items.py` | 被合并掉的题号 → 保留题号（追溯用；修正项靠它跟随） |
| `answer_fixes.json` | **人工** | 唯一的人工修正入口：`{"fill":{qid:{answers,blanks}}, "choice":{qid:"B"}}` |
| `crops.json` | `render_crops.py` | qid → `img/q/x.png`、`img/a/x.png` |
| `topic_map.json` | `map_topics_v2.py` | qid → 考点；`topic_map_overrides.json` 里的人工标注优先 |
| `quiz_index.json` / `quiz_structured.json` | `merge_bank.py` | 装配器的输入（旧格式，保持兼容） |
| `topics.json` | 人工/生成 | 17 个考点 + 2 章；`has_slides:false` 的会显示「课件暂缺」 |
| `glossary.json` | 人工 | 33 组 / 212 术语 |
| `bank_index.json` | 旧产物 | 仅 026 后台用，028 不用 |

`out/bank.js` 与 `out/bank_index28.json` 是最终产物：`bank.js` 上站点，`bank_index28.json` 上服务器 `/opt/mth026/`。

---

## 7. 命名与编号约定

### 7.1 item.id（= 进度主键）

```
MTH028-Quizzes/N.pdf  → quiz = N     (1..15)  → id = N*1000 + qno        (1001..15015)
题库2/2-N.pdf          → quiz = 20+N  (21..35) → id = quiz*1000 + qno     (21001..35015)
HJT/3-N.pdf            → quiz = 60+N  (61..75) → id = quiz*1000 + qno     (61001..75015)
```

- `id` 必须**稳定**：换代表、重新去重都不应改变已上线题目的 id，否则学生进度对不上。
  去重打分里 `rank()` 给「已上线的 qid（`p1-01`…`p10-15`）」加一分，就是为了这个。
- 新题直接取空号段（如 36000+），不要复用。

### 7.2 qid / label

- `qid`：`p<quiz>-<qno>`（MTH028-Quizzes）/ `b<n>-<qno>`（题库2 第 n 份）/ `h<n>-<qno>`（HJT 第 n 份）。
  用于图片文件名与数据 join。
- `label`：`Q…` / `B…` / `H…`。只用于显示；题库页顶部有一行图例解释三种前缀。

### 7.3 type 与 blanks

- 单空填空 → `fill`，`blanks:1`；
- 多空（`m=__, n=__` 或 `a=__,b=__,c=__,d=__`）→ **必须是 `cloze`**，否则前端只渲染一个输入框、只判第一空（`answerAreaHtml` 里 `n=(it.type==='cloze')? it.blanks : 1`）；
- 选择题 → `choice`，`blanks:0`，答案在 `key`。

---

## 8. 常见改动怎么做

| 想做什么 | 改哪里 | 是否需要重建 |
|---|---|---|
| 改某题答案（临时/线上） | 后台 `/admin` → MTH028 → 题库管理 | 否，存取 `bank_overrides28` |
| 改某题答案（写进数据） | `data/answer_fixes.json` 的 `fill.<qid>.answers` / `choice.<qid>` | 是，从 `select_items.py` 起重跑 |
| 加一道新题 | 把题图放进 `img/q/`、答案图 `img/a/`，在 `selection.json` 加一条（或在 `extract_v2.json` 加原始记录后跑管线），再跑 `merge_bank.py`+`assemble_bank.py` | 是 |
| 加一个考点 | `data/topics.json` 加一行（`id/ch/en/zh/focus…`），题目的 `topic` 填这个 id | 是，`assemble_bank.py` |
| 改考点归属 | `data/topic_map_overrides.json`（`{"overrides":[{"qid":"p3-13","topic":"1.4"}]}`） | 是 |
| 加术语 | `data/glossary.json` 对应 group 的 `items` | 是 |
| 调整去重/选代表 | `build/select_items.py` 的 `rank()` 与 0.94/0.90 两个阈值 | 是（会改变 `selection.json`） |
| 换页面样式 | `app.css` / `index.html` 的 `<style>` | 否 |
| 加一个后台可改字段 | 前端 `applyOverrides28` + 后端 `_admin_bank28_ans` 的 `ans_json`，两边一起改 | 否 |

新增前端按钮时，记得把处理函数加进 `GLOBAL_HANDLERS`。

---

## 9. 部署

线上：`http://114.55.102.209/`（阿里云 ECS，Ubuntu 24.04.5，2C/1.7G）。
`mth026.service` 直接监听 `0.0.0.0:80`（无 nginx、无端口映射），22 端口 SSH，
安全组已放行 80。旧机 `183.66.27.19:58621` 自 2026-12-05 起 SSH 拒绝、站点 502，
已停用；新机数据库是空的，老账号无法迁过来（老机器若还能救回，只需拷 `app.db`）。

```
/var/www/mth026/            静态根（index.html, app.css, bank.js, img/, katex/, mth026.html, admin.html）
/opt/mth026/server.py       后端（纯标准库）
/opt/mth026/data/app.db     SQLite
/opt/mth026/bank_index.json     026 后台答案索引
/opt/mth026/bank_index28.json   028 后台答案索引（由 build/export_bank_index.py 生成）
/etc/systemd/system/mth026.service   单元，Environment= 里带 ROOT/DB/PORT/ADMIN_PW/两个索引路径
/var/log/mth026.log         日志（logrotate 每周轮转，保留 4 份）
systemctl {status,restart} mth026
```

典型发布（只推静态，不碰数据库）：

```bash
SSHPASS='***' sh deploy_mth028_alicloud.sh            # 只推静态，不重启
SSHPASS='***' sh deploy_mth028_alicloud.sh --backend  # 题库/接口变了：连 server.py + 索引一起推并重启

# 等价的手工命令（端口 22，DEST=/var/www/mth026）：
rsync -az -e ssh bank.js index.html app.css root@114.55.102.209:/var/www/mth026/
rsync -az --delete -e ssh img/q/ root@114.55.102.209:/var/www/mth026/img/q/
rsync -az --delete -e ssh img/a/ root@114.55.102.209:/var/www/mth026/img/a/
```

**三条铁律**

1. `--delete` 只对 `img/q/`、`img/a/` 用（纯生成目录）。往仓库根部同步**绝不要** `--delete`，会删掉 `README/server/unit`。
2. 改了题目集合 → **必须同步 `bank_index28.json` 并重启**，否则后台列表还是旧题、编辑新题返回 404 `no such item`（`bank28_map()` 有进程内缓存，重启才会重载）。
3. 部署前备份：`cp -a index.html index.html.bak.$(date +%Y%m%d)` 同理 `bank.js`、`bank_index28.json`。

---

## 10. 验证手段（改完必跑）

### 10.1 数据结构不变量（Node，秒级）

```bash
node -e "
global.window={};require('./bank.js');const b=window.MTH028_BANK,it=b.items,bad=[],ids=new Set();
it.forEach(x=>{ if(ids.has(x.id))bad.push('dup '+x.id); ids.add(x.id);
  if(!x.img)bad.push('noimg '+x.qid);
  if(!x.topic)bad.push('notopic '+x.qid);
  // 模板必须可判分；变体允许没有印刷答案（页面走自评）
  if(!x.variantOf && x.type==='choice' && !x.key)bad.push('nokey '+x.qid);
  if(!x.variantOf && x.type!=='choice' && !(x.answers||[]).length)bad.push('ans '+x.qid); });
console.log(it.length,'main',b.meta.main,'variants',b.meta.variants,'bad',bad.length,bad.slice(0,5));"
```

期望输出：`675 main 285 variants 390 bad 0`。
（变体里 10 个 choice / 79 个 fill|cloze 在原卷没有答案，属预期，页面标「自评」。）

### 10.2 前端行为断言（无头 Edge 注入）

浏览器里没有测试框架，用「复制一份页面 + 追加脚本 + `--dump-dom` 取结果」：

```bash
python3 - <<'PY'
src=open('index.html',encoding='utf-8').read()
add='''<div id="__t" style="white-space:pre;font:12px monospace"></div>
<script>window.addEventListener('load',function(){setTimeout(function(){
 var R=[],A=window.MTH028_APP;
 function ck(n,c,x){R.push((c?'PASS ':'FAIL ')+n+(x!==undefined?' ['+x+']':''));}
 var z=A.ITEMS.filter(function(i){return i.type==='cloze'})[0];
 ck('items',A.ITEMS.length===675,A.ITEMS.length);
 ck('main',A.MAIN.length===285,A.MAIN.length);
 ck('topics walk main',Object.keys(A.BYTOPIC).reduce(function(a,k){return a+A.BYTOPIC[k].length},0)===285);
 var rep=A.BYQID['p1-01'];
 ck('variants folded',(A.VARIANTS['p1-01']||[]).length===14);
 startSingle(rep.id);
 ck('card shows draws',/more draw/.test(document.getElementById('view').innerHTML));
 ck('chips rendered',document.querySelectorAll('.vchip').length===14);
 ck('all gradable',A.ITEMS.every(A.autoGradeable));
 ck('cloze right',A.gradeCloze(z,z.answers).ok===true,z.qid);
 startSingle(z.id);
 var bx=document.querySelectorAll('[id^=ansIn]');
 ck('UI inputs',bx.length===z.blanks,bx.length);
 for(var k=0;k<bx.length;k++)bx[k].value=z.answers[k];
 submitAnswer(); ck('UI correct',/Correct/.test(document.body.innerText));
 document.getElementById('__t').textContent='RESULT\\n'+R.join('\\n');},600);});</script></body>'''
open('__test.html','w',encoding='utf-8').write(src.replace('</body>',add))
PY
python3 -m http.server 8899 &            # 或直接用线上地址
"/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge" --headless --disable-gpu \
  --user-data-dir=/tmp/ep --virtual-time-budget=10000 --dump-dom \
  "http://127.0.0.1:8899/__test.html" | grep -A20 RESULT
rm -f __test.html
```

### 10.3 线上核对

```bash
curl -s http://114.55.102.209/api/health                          # {"ok":true,"port":80}
curl -s http://114.55.102.209/bank.js | head -c 120                # total 应为当前题量
curl -sI http://114.55.102.209/img/q/p3-13.png | grep -i cache # 应为 no-cache
```

后台接口（需要密码，建议在服务器本机跑，避免密码外泄）：

```bash
ssh ... "python3 -" < admin_check.py   # login → GET /api/admin/bank28 → 打印 total
```

### 10.4 出图检查（截图类改动必做）

随机抽 6–8 张 `img/q/*.png` 用视觉模型/人眼确认：**题干完整、选项齐全、无 ✓/✗、无选中圆点、输入框为空**；再抽 2 张 `img/a/*.png` 确认答案是完整渲染（不是半截矩阵）。

---

## 11. 已知陷阱（按踩坑成本排序）

1. **题图裁切不能靠文字锚点。** Moodle 复习页每张卡片都是绘制矩形，颜色固定：header `#CAD0D7`、题干卡 `#B3D9E0`、反馈卡 `#FBE6CA`。用 `page.get_drawings()` 的 `color` 取卡，再用卡片矩形裁图，题目图就不可能包含反馈卡（旧实现用 `The correct answer is` 的 y 减 15，Quiz 3 没有 verdict 行时会把解题过程切进题目图）。
2. **`search_for("The correct answer is:")` 会命中同页上一题**。必须 `feed_rect.contains(hit)` 过滤，否则答案被判成 None。
3. **矩阵答案的首行在基线之上**，只取「标记行之后」会丢一行；要同时取 phrase 上方 ±46pt 且 x 在右侧的词。
4. **输入框有两种画法**：`Answer: [____]` 是蓝灰边 `#8F9AA0`；句内小框是**纯黑边 + 白底**（10–70pt 宽）。只按一种颜色匹配会漏掉学生填值 → 截图泄漏答案。
5. **多空题必须用 `cloze`**，`fill` 只渲染一个输入框、且 `gradeFill` 只比较第一空（会「答对一个空就判对」）。
6. **原卷答案优先于手算**：Q5-05 我按 b=[3,−6,−k] 算出 k=3，原卷印的是 −3（第三分量是 k）。手算只能填空缺，不能覆盖原卷；这条规则已写进 `select_items.py`。
7. **去重代表会漂移**：`rank()` 排序变了就可能换代表题 → `qid`/`id` 改变 → 学生进度错位。给已上线 qid 加权可稳定；`answer_fixes.json` 还会沿 `duplicates.json` 的合并链查找，否则修正会静默失效。
8. **`bank_index28.json` 是独立产物**：只更新 `bank.js` 不更新它，后台会显示旧题、拒绝编辑新题。
9. **`img/` 曾经是 1 天强缓存**：重建后同名的图会让老用户看到旧截图（可能是漏答案的那版）。现已改为 `no-cache`。以后若把图片改成内容哈希文件名，可以再改回长缓存。
10. **前端是 IIFE**：新增内联 `onclick` 必须把函数注册进 `GLOBAL_HANDLERS`，否则整页按钮 `ReferenceError`。
11. **zsh 不会对 `$OPTS` 分词**：ssh/rsync 的选项要写全，别拼变量。
12. **无头 Edge 最小视口约 492px**：`--window-size=360` 只是裁切，不能用来验手机断点。
13. **PDF 文字层的空格会丢**（`augmentedmatrix`）：所有文本匹配都要同时试「有空格」和「去空格」两种写法。
14. **`answer_fixes.json` 的修正只对同一 `qid` 生效，绝不跨模板复用**。同一模板的不同 attempt 数字不同、答案也不同：曾把「求 A⁻¹ 第一列」的答案沿去重组合套到另一道矩阵不同的题上，直接教错。若某题的修正值来自原卷说明（而不是自己算的），加 `"from": "paper"`，这样不会被打上 AI 标记。
15. **同一题在不同批次里可能是不同 qid**（去重代表会变）：修正项若指向一个已被合并掉的 qid，它就静默失效，该题会重新出现在「fill needing an answer」里——这是**正确**行为，重算那一道即可，不要改成按组合查找。
16. **`bank.subtopics` 也要过 `normaliseBank()` 的白名单**（同 `normItem`）。漏了不会报错，只是页面里二级考点整行消失、所有 `sub` 变孤儿 id。
17. **改了 `sub` 就等于改了题号和筛选**：`label` 由 `merge_bank.py` 重新生成，同一考点的序号会整体位移。只修一题的归类时先改 `subtopic_overrides.json` 再重跑，别手改 `bank.js`。
18. **变体不参与编号，但必须跟模板同一 `sub`**：否则题卡底部的 `1.5.1-02-v3` 会指向不属于它的考点。
19. **中文查询过不了 `labelMatch` 的归一化**：`[^a-z0-9]` 会把汉字全部抹掉，`nq` 变成空串后被当成「无查询」匹配全部。已加 CJK 分支，新增搜索入口时注意同样问题。
20. **来源题号不能按去标点形式比对**：`Q1-01` 与 `Q10-10` 归一化后是 `q101` / `q1010`，前者是后者的前缀，会多命中。`src` 用保留连字符的原串比较。
21. **同名函数会静默互相覆盖**：抽题函数和「点选项」函数一开始都叫 `examPick`，后者声明在后，直接顶掉前者 → `examDraw()` 返回 `undefined`、卷子建不出来，而控制台只有一句 `ids is undefined`。JS 对重复函数声明不报错，**命名要带用途**（`examDraw` 抽题 / `examPick` 选项），测试里先 `typeof` 再调用。
22. **`<details>` 折叠行会留约 100px 的固有高度**：closed 状态下 Chromium 仍为内容保留 `content-visibility` 占位，结果页每行下面拖着一条空白带，`display:none` 也压不平。结果行已改成 `div` + `.open` 类（`examRowToggle`）。
23. **`.blank` 是全局类名，不能拿来当行状态**：结果行写过 `class="ex-row blank"`，被填题输入框的 `.blank{flex:1 1 140px}` 命中，整行被拉成 140px、内容顶到上边。新增状态类前先在 `app.css` 搜一遍全局类名（`blank`、`bar`、`card`、`sec-*` 都有主了），行状态统一用 `isblank` 这种带前缀的名字。

---

## 12. 术语

| 词 | 含义 |
|---|---|
| attempt review | Moodle 交卷后的复盘页，本项目的题源 |
| 反馈卡 | 复盘页黄框，含解题过程与 `The correct answer is:` |
| 代表题 | 同一模板（题干+选项，数字掩码后相同）里保留的那一道 |
| 二级目录 / 二级考点 | `sub`，课件的 26 个考点（如 `1.2.3 相容性判定与参数求解`），挂在 17 个小节下 |
| 变体 | 同一模板的另一次抽题（数字不同），题号 `<模板>-v<k>`，收在题卡底部 |
| 题库2 | 第二批 15 份导出（`题库2/2-1…2-15.pdf`），题号前缀 B |
| 双层错题本 | `store.h`（最近一次）+ `store.miss`（只增不删的档案） |
| 自评题 | 没有可靠答案的题，展示原卷答案后由学生自己判对错（`self:1`） |
