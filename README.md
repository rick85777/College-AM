# College-AM

[![CI](https://github.com/rick85777/College-AM/actions/workflows/ci.yml/badge.svg)](https://github.com/rick85777/College-AM/actions/workflows/ci.yml)
[![部署](https://github.com/rick85777/College-AM/actions/workflows/pages.yml/badge.svg)](https://github.com/rick85777/College-AM/actions/workflows/pages.yml)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-1f6f5c.svg)](LICENSE)

**在线站点：<https://rick85777.github.io/College-AM/>**

> 把散落在 6 个官网里的四六级、计算机等级、教资、软考、数模、国创赛关键日期，收进一份可以订阅的日历。
> 每条都标注**来源链接 / 抓取时间 / 可信等级**。不写"预计"，不猜日期——官方没公布就显示"未公布"。
>
> 首页导航第二项是 `search.html`：**五个快速检索栏目**（关键词 / 时间 / 省份 / 标签 / 方向），一条索引覆盖 10 个条目 + 64 个省级窗口 + 109 个 AI 入口，查询在浏览器本地跑、不经过服务器。
>
> 另有一个 `ai.html`：**109 个 AI 相关入口**（赛事 / 岗位 / 学习路径 / 工具链 / 免费额度 / 信息源），每条写明"谁该用、什么时候别用"、能否直连、最后验证日期。做聚合，不做推荐。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/home-dark.png">
  <img src="docs/images/home-light.png" alt="College-AM 首页：即将到期的考试节点、各省报名起点差 67 天、按职业出口分类的条目" width="100%">
</picture>

<sub>首页 · 深色模式下自动换成另一张 · 下面所有截图都是真实渲染，不是设计稿</sub>

---

## 这个项目做什么

一个**信息索引**，不是内容站：

| 做 | 不做 |
|---|---|
| 结构化报名/考试/开赛日期，导出 `.ics` 订阅 | ❌ 不转载公告全文 |
| 每条标注来源链接 + 抓取时间 + 可信等级 | ❌ 不镜像 PDF 大纲/职位表 |
| 按**职业出口**划分频道（不是按学院） | ❌ 不做报名代理、不代收费用 |
| **逐省**列出报名时间窗口（信息差的核心） | ❌ 不做站内投递、不接收简历 |
| 招聘**只做外链跳转**，页面上不存在站内申请表单 | ❌ 不代收职位、不做付费发岗、不撮合 |
| 官方原文一键跳转 | ❌ 不做站内投递、不接收简历 |
| 过期条目降级为"已结束"，保留 URL | ❌ 不做 AI 生成正文、不做个性化推荐 |
| AI 板块：109 个入口，每条 9 个必填字段（含 `fit`） | ❌ 不做"猜你喜欢"、不做算法排序、不收返佣 |

### 页面清单（28 页）

```
index.html        首页            search.html      快速检索
calendar.html     日历            certs.html       考证
contests.html     竞赛
ai.html           AI 板块         majors.html      专业频道
zhaopin.html      招聘跳转        provinces.html   省级窗口
sources.html      数据来源        about.html       关于
p/*.html          10 个条目详情页
m/*.html          7 个职业出口频道
```

每个**有未来节点**的条目、每个频道、以及全部/报名截止两个维度都有 `.ics` 订阅文件。

> `.ics` 数量会随日期变化：某个届次的最后一个节点过去 30 天后，该条目的订阅文件就不再生成（例如软考 2026 下半年考完后，10 月 25 日至今已超 30 天）。这不是 bug——订阅一个全是过去日期的日历没有意义。

---

## 为什么做这个

同一个问题——"我这个专业，未来三个月有哪些证和比赛要报名"——现在要跳 6 个互不相通的官网。

而更隐蔽的痛点是：**"全国统一考试"的报名时间从来不是全国统一的。**

```
2026 年 9 月 全国计算机等级考试（NCRE）
  天津   2026-06-25 09:00 开始报名
  上海   2026-08-31 10:00 才开始报名      ← 相差 67 天
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/prov-dark.png">
  <img src="docs/images/prov-light.png" alt="省级报名时间页：NCRE 31 个省级窗口逐条列出，天津 2026-06-25 最早、上海 2026-08-31 最晚" width="100%">
</picture>

只看全国通知，等于什么都没看。这就是本项目把「省级窗口」做成一等公民的原因。

---

## 两个特色页

### `search.html` — 五条入口，不是一个搜索框

关键词（跨条目 / 省级窗口 / AI 入口一起搜）、按时间（7 / 30 / 90 天内）、按省份（直接跳到省级表格那一行）、按标签（保研加分 / 团队赛 / 含金量高 / 免费……28 个）、按方向（7 个职业出口）。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/search-dark.png">
  <img src="docs/images/search-light.png" alt="快速检索页：栏目跳转条、关键词输入、按时间分档、按省份胶囊" width="100%">
</picture>

索引是构建期产物 `dist/search-index.json`（183 条 = 10 个条目 + 64 个省级窗口 + 109 个 AI 入口），查询在浏览器本地跑完——**你搜了什么，服务器不知道，因为这站没有服务器**。归一化规则（全角折半角、去标点、大小写）在构建期和浏览器端是同一份实现，测试里逐条比对，避免"搜得到但点不进去"。

### `ai.html` — 109 个 AI 入口，做聚合不做推荐

赛事 / 岗位 / 学习路径 / 工具链 / 免费额度 / 信息源，6 组 21 节。每条九个必填字段，其中三个是关键：`fit`（谁该用、什么时候别用）、能否不用代理直连、最后验证日期。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/ai-dark.png">
  <img src="docs/images/ai-light.png" alt="AI 板块：六个分区导航、109 条入口，需代理的条目单独标出" width="100%">
</picture>

**没有排序、没有推荐、没有"猜你喜欢"**——顺序是固定的人工排序。109 条里需代理 2 条（1.8%，单独标出并可一键隐藏），第三方整理的 10 条也标了出处。外链由 `scripts/check-ai-links.mjs` 每周实测一次并回写验证日期；打不开的不删、只是让它自然变旧、被标成"待复验"。

> 上面所有截图都是 1280px（手机为 390px）无头浏览器真实渲染的产物，深色版用 `prefers-color-scheme` 模拟，没有设计稿、没有后期美颜。

---

## 快速开始

> 需要 Node.js ≥ 20。**零运行时依赖**——不需要 `npm install`。

```bash
node scripts/validate.mjs    # 校验 data/ 下的所有 JSON
node scripts/test.mjs        # 跑测试（48 个断言）
node scripts/build.mjs       # 生成静态站到 dist/
node scripts/dev.mjs 4173    # 本地预览 http://127.0.0.1:4173

node scripts/fetch.mjs       # 抓取官方源，产出候选变更到 data/review-queue.json
node scripts/audit.mjs       # 审计产物：断链 / .ics / sitemap / PWA / 分享卡片 / AI 板块 / 检索索引 / 390px 溢出
node scripts/check-ai-links.mjs  # 实测 109 个 AI 外链，回写验证日期（--dry-run 只看不写）

npm run check                # 一条命令跑完全部（校验 + 测试 + 构建 + 审计）
```

---

## 部署

仓库自带 [`.github/workflows/pages.yml`](.github/workflows/pages.yml)：push 到 `main` 就跑 校验 → 测试 → 构建，然后把 `dist/` 发到 GitHub Pages。

首次启用只需在仓库 **Settings → Pages → Build and deployment → Source** 里选 **GitHub Actions**，之后每次 push 自动上线：

```
https://<你的用户名>.github.io/College-AM/
```

站点根地址在 `scripts/build.mjs` 里由 `SITE_ORIGIN` 决定，默认按上面的仓库子路径生成 `sitemap.xml` 与 `robots.txt`。改用自定义域名时用环境变量覆盖，不用改代码：

```bash
# 本地构建时指定
SITE_ORIGIN=https://am.example.com node scripts/build.mjs

# GitHub Actions 里：Settings → Variables 加 SITE_ORIGIN，
# 再在 pages.yml 的「校验 + 测试 + 构建」步骤上加 env: SITE_ORIGIN: ${{ vars.SITE_ORIGIN }}
```

> 产物是**纯相对路径**的静态文件，所以扔在域名根、仓库子路径、还是直接双击 `dist/index.html` 都能跑——这也是它能同时当 PWA 和「本地桌面快捷方式」的原因。

每个页面也都带 `og:image`（`site/assets/og.png`，1200×630），分享到微信 / Discord / X 时用的是这张卡片。**仓库首页的社交预览图需要手动设一次**：Settings → Social preview → 上传 `docs/images/social-preview-1280x640.png`（这一项 GitHub 没有 API，只能点）。

---

## 手机端

响应式是第一层，PWA 是第二层——**不做 App 壳，也不上应用商店**。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/mobile-dark.png">
  <img src="docs/images/mobile.png" alt="手机端三屏：首页、快速检索、AI 板块，390px 宽" width="100%">
</picture>

<sub>390px 宽（iPhone 14 视口）· 左起：首页 / 快速检索 / AI 板块</sub>

| 层 | 做了什么 |
|---|---|
| 响应式 | 移动优先；390px 下 28 个页面**零横向溢出**（`npm run audit` 用无头 Edge 逐页实测） |
| 顶栏 | ≤560px 自动换行：品牌名不折行，导航独立成行并做右侧渐隐提示可滑动 |
| 可安装 | `manifest.webmanifest` + 满版品牌绿图标（192/512，`maskable`）→ 可「添加到主屏幕」，独立窗口打开 |
| 离线 | `sw.js` stale-while-revalidate：先读缓存再后台更新；断网时首页/日历/省级窗口仍可打开 |
| 日期订阅 | 每个条目/频道/全省份都有 `.ics`，iOS 日历、Android、Outlook 均可直接订阅 |

> 为什么不做 App：一个一年只需要打开 ≤40 天的工具，装 App 是纯负担。PWA 让"加到桌面"的成本降到一次点击，也不占用户存储。

### 关于桌面端

**不做 Electron/Tauri 封装**，但产物本身可以直接双击打开——`dist/` 是全相对路径的纯静态文件，不依赖服务器。

想把它固定到桌面：

```powershell
# Windows：在桌面建一个快捷方式，指向 dist/index.html
$s = (New-Object -ComObject WScript.Shell).CreateShortcut("$env:USERPROFILE\Desktop\College-AM.lnk")
$s.TargetPath = "$PWD\dist\index.html"
$s.Save()
```

用浏览器的「创建应用快捷方式」（Chrome/Edge 均支持），得到的是一个无地址栏的独立窗口，效果与装一个桌面应用接近，但**包体是你已经下载的这几个 KB 的 HTML**，不是 150MB 的 Chromium。

> 为什么不打包：Tauri/Electron 的成本是现在的 2 倍以上，包体 5–150MB，Windows/macOS 还要签名，而这个产品的使用场景是"手机上查截止日"——桌面端连第二入口都算不上。PWA + 快捷方式已经覆盖"想在电脑上常驻"的那一小部分需求。

---

## 目录结构

```
data/
  majors.json                 # 职业出口频道定义（不是学院）
  programs/*.json             # 每个条目一个文件（考证/竞赛/招聘）
  ai.json                     # AI 板块 109 条外链索引（6 组 / 21 节）
  province-signup.json        # 省级报名时间窗口（信息差核心）
  review-queue.json           # 抓取器产出的候选变更（等人工审核）
  schema/program.schema.json  # JSON Schema 契约
lib/
  schema.mjs                  # 零依赖校验器（含 manual_only 字段清单）
  load.mjs                    # 数据加载 + 关键节点提取
  ics.mjs                     # RFC 5545 .ics 生成器
  province.mjs                # 省级数据校验器
  ai.mjs                      # AI 板块校验器（fit 长度 / verified 过期 / 代理占比）
  ai-page.mjs                 # AI 板块渲染器
  search.mjs                  # 检索索引：归一化 / 建索引 / 打分（构建期与测试共用）
  search-page.mjs             # 快速检索页渲染器（五栏）
scripts/
  validate.mjs                # 校验 + 频道覆盖检查
  fetch.mjs                   # 抓取器（静态优先，产出候选变更）
  build.mjs                   # 静态站生成
  dev.mjs                     # 本地静态服务器
  test.mjs                    # 零依赖测试
  audit.mjs                   # 产物审计（断链/.ics/sitemap/PWA/分享卡片/AI板块/检索索引/390px 溢出）
  check-ai-links.mjs          # 外链存活检查，回写 verified（唯一能写这一列的入口）
.github/workflows/ci.yml      # 每次 push：校验 + 测试 + 构建 + 审计
.github/workflows/check-links.yml  # 每周一：实测外链，失效的开 issue
.github/workflows/pages.yml     # push 到 main 自动构建并发布到 GitHub Pages
site/assets/style.css         # 设计系统（移动优先 + 深色模式）
site/assets/quick.js          # 浏览器端检索（约 4.8KB，XHR 拉索引后本地匹配）
site/assets/og.png            # 分享卡片（1200x630），构建时拷进 dist/assets/
dist/sw.js                    # Service Worker（构建时生成）
dist/manifest.webmanifest     # PWA 清单（构建时生成）
dist/                         # 构建产物（.gitignore 掉的）
docs/                         # 可行性分析报告 + 研究笔记
docs/images/                  # README 用的站点截图（深浅两套 + 手机三屏 + 分享卡）
```

---

## 数据模型（三条硬规则）

### 1. 一个 Program 可以有多个 Edition

```json
{
  "id": "cet",
  "editions": [
    { "id": "cet-2026-h1", "year": 2026, "round": "h1", ... },
    { "id": "cet-2026-h2", "year": 2026, "round": "h2", ... }
  ]
}
```

`round` **必须是 `h1 / h2 / annual / special`**，不能用 `main`——四六级、NCRE、教资都是一年两轮，用 `main` 会导致唯一键冲突（这是红队评审抓出的 M6）。

### 2. 日期用 `milestones`，不是四个扁平字段

一个届次往往有多个节点（口试/笔试/准考证打印/报名开始）：

```json
"milestones": [
  { "label": "笔试报名开始", "date": "2026-09-02", "kind": "signup" },
  { "label": "笔试 CET",     "date": "2026-12-12", "kind": "event" }
]
```

- `kind`: `signup`（报名相关）/ `event`（考试/比赛）/ `other`（准考证打印等）
- 日期必须是 `YYYY-MM-DD`，**"预计 3 月"这类模糊值会被校验器拒绝**
- 官方没公布就**不写**，UI 显示"未公布"——绝不推算

### 3. 有些字段永远不能自动发布

`lib/schema.mjs` 里的 `MANUAL_ONLY_FIELDS`：

```js
signupStart, signupEnd, eventStart, eventEnd, feeCny, feeNote
```

这些字段**只能人工确认后写入**，与置信度分数完全解耦。原因见 `docs/College-AM-可行性分析报告.md` §4.3。

---

## 可信等级（L1–L4）

| 等级 | 定义 | 能不能单独定案 |
|---|---|---|
| **L1 官方** | 主办方/主管部委一手发布口 | ✅ 唯一可以直接支撑"报名时间/费用/考试日期"的层级 |
| **L2 半官方** | 高校教务处、省级考试院 | ❌ 只能佐证，必须回链 L1 |
| **L3 媒体** | 可信媒体报道 | ❌ 仅作线索 |
| **L4 投稿** | 用户纠错 | ❌ **永不作为唯一来源**，且不得直接发布（校验器会报错） |

`reviewState` 四态：`pending` / `auto_published` / `human_approved` / `rejected`。
**只有 `human_approved` 和 `auto_published` 会出现在站点上。**

---

## 当前数据覆盖（诚实版）

| 条目 | 状态 | 说明 |
|---|---|---|
| 四六级 CET | ✅ 已核实 | 2026 上/下半年笔试、口试、准考证打印日期，均来自 NEEA 原文 |
| 计算机等级 NCRE | ✅ 已核实 | 2026 年 3 月、9 月考试日期 |
| 教师资格 NTCE | ✅ 已核实 | 2026 上/下半年笔试、面试日期 |
| 软考 | ⚠️ 部分 | 下半年已核实（10/24-25 机考）；上半年官方用图片发布，待人工 |
| 数学建模 | ✅ 已核实 | 2026 赛题发布 9/10 18:00 |
| 国创赛 | ⏳ 待核实 | 官网 JS 渲染，日期未确认 |
| 初级会计 | ⏳ 待核实 | 需当年公告原文 |
| 蓝桥杯 | ⏳ 待核实 | 官网是 1,437 字节的 SPA 壳 |
| 天池 / Kaggle | ⏳ 待核实 | 平台型赛事，无统一截止日 |

**省级报名窗口**：NCRE 31 省 + 软考 33 个考区，逐条来自官方表格，全部 `human_approved`。抓取器已验证：线上页面 33 行全部命中、0 处差异。

**招聘**：只做 7 个外部平台的跳转（国家大学生就业服务平台、国聘、研招网 + 前程无忧/BOSS直聘/实习僧/应届生）。为什么不做投递闭环：见 `docs/research/02-source-reliability.md` §4.3——《网络招聘服务管理规定》下，做投递/简历/撮合需要人力资源服务许可证。

> **这份表就是项目的可信度声明。** 已核实的 8 个届次，每一条都能点回官方原文；待核实的 6 个，一个日期都没有编。

---

## 已知限制

1. **覆盖不完整**：挑战杯、雅思、托福、CPA 报名系统、研招目录这些要么 robots 全站禁抓，要么是 SPA/需登录。**这类源只能人工录入，且会持续滞后。**
2. **自动抓取只有 1 个源**：`scripts/fetch.mjs` 支持 bm.ruankao.org.cn（静态表格）。其余源仍是人工。抓取器**只产出候选变更，不改主数据**——报名时间属于 `manual_only` 字段。
3. **报告里说"80 元/月"是抓取管道的估算成本**，当前版本成本为 0（纯静态站）。

---

## 路线图

- **M0（当前，已完成）**：10 个条目 / 8 个已核实届次 / 7 个职业出口频道 / 28 个页面 / 11 个 .ics / 109 个 AI 入口 / 五栏快速检索 / PWA 可安装 / 390px 零溢出 / 48 个测试
- **M1**：30 个条目、5 个频道满负荷、自动抓取 1 个源（bm.ruankao.org.cn 省级表格）、订阅邮件
- **M2**：开放投稿、共建人制度、schema v1.0 冻结

**验证红线**：8 周内 200 人主动订阅 → 继续；不到 100 人 → 停。

---

## 协议

- 代码：**AGPL-3.0**
- 数据：**CC BY-SA 4.0**

> 第三方可以自由使用数据，但必须署名并以相同协议共享。

---

## 免责声明

本站只做信息索引与原文跳转，**不转载公告全文、不提供报名代理、不接收简历、不参与任何招聘流程**。
所有报名时间、费用、报考资格均以官方原文与本校通知为准。

发现错误请提交 Issue（带官方链接），我们 24 小时内响应。