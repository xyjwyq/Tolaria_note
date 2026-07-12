---
name: prd-auto-coding
description: 读取 JoySpace 上的 PRD 文档，自动校验标题格式，读取个人配置，通过多维表映射找到对应代码仓库，在行云仓库自动创建/复用分支、修改代码、提交并可选创建 MR。支持 @分支名 / [环境分支] / 自然语言 关联已有分支。完成后京ME双发通知。内置失败复盘闭环——编码出错自动写复盘评论，周日自动汇总成知识库，持续提升编码质量。当用户说「按PRD开发」「prd自动编码」「PRD→代码」「根据这个PRD写代码」「自动化研发」「按需求文档开发」「扫描PRD」「自动研发」「编码监控」时触发。需要 PRD 文档标题格式为 【平台名】PRD描述。
trigger_keywords: ["扫描PRD", "自动研发", "PRD→编码", "prd自动编码", "编码监控", "按PRD开发", "根据PRD写代码", "自动化研发"]
---

# PRD 自动编码技能 v5（全自动流水线）

## 入口 — 每次触发时执行

**不管是手动触发还是 cron 触发，先执行以下检测：**

支持两种部署模式：
- **团队知识库模式**（推荐）：团队空间下的"PRD自动研发"知识库
- **个人空间模式**：用户个人空间（我的文档）下的"PRD自动研发"目录

### 检测逻辑

```yaml
# 1. 优先尝试按名称查找团队知识库
action: joyme_joyspace
  action: joyspace.search_team
  search: "PRD自动研发"

# 2. 团队知识库找到 → 取 team_id，进入 Step 1（正常流程）

# 3. 团队知识库找不到 → 尝试检测个人空间的"PRD自动研发"目录
#    从当前用户 ERP: {ERP} 推导，用 list_folders 列出根目录全部文件夹
#    查找 name == "PRD自动研发" 的 folder（pageType=0，无 parentId）
action: joyme_joyspace
  action: joyspace.list_folders
  team_id: root
  # 在返回结果中搜索 pageId 与 "PRD自动研发" 匹配的条目

# 4. 个人空间目录找到 → 取 team_id=$sfaWL0Fy2PZaqtxVildY（个人空间固定ID）
#    以 folder_id = 该 pageId 进入 Step 1

# 5. 都找不到 → 执行 Step 0（安装检测与自动搭建）
```

> **注意：** 如果用户是手动说「配置一下」「初始化」「setup」「安装」，直接进入 Step 0（强制搭建模式）。
> 其他情况（包括 cron 触发）→ 先检测，缺失时自动搭建。

## 💡 编码引擎概览

本技能支持两种编码引擎：

- **JoyCode CLI（推荐）** — 全自动编码引擎，能一次性读取仓库代码、理解 PRD 需求、修改代码并提交。按项目技术栈分流使用不同模式：
  - **前端/全栈模式**（TECH_STACK 含 vue/react/html/css）：JoyCode 多模态模式，读取设计稿，Claude-Opus-4.7 优先
  - **纯后端模式**（TECH_STACK = java/spring/pure-backend）：JoyCode 代码模式，不含 UI 信息，Kimi-K2.6 优先
- **传统逐文件模式（兜底）** — JoyCode 不可用或失败时回退，逐文件处理

> **一句话：** 装了 JoyCode，编码效率和代码质量都更高；没装也能正常用（回退传统模式）。后端同样推荐安装 JoyCode。

### 安装指引（给用户看，实际由 AI 在用户环境中代为安装）

> ⚠️ JoyCode CLI 需要装在运行 AI 的主机上（macOS / WSL / Linux），自动适配路径。
> **告诉我"帮我装 JoyCode"**，我来在后台装好就能用了。

### 安装执行逻辑（当用户说"帮我装 JoyCode"时触发）

用户说了"帮我装 JoyCode"、"安装 JoyCode"、"装一下 JoyCode"等 → 执行以下步骤：

```yaml
# 0.0 环境检测：适配 macOS / WSL / Linux 路径
action: exec
command: |
  if [ -d /Users/liuliang213/.joyclaw/workspace ]; then
    export WORKSPACE_BASE=/Users/liuliang213/.joyclaw/workspace
  elif [ -d /root/.joyclaw/workspace ]; then
    export WORKSPACE_BASE=${WORKSPACE_BASE:-/root/.joyclaw/workspace}
  fi
  echo "WORKSPACE_BASE=${WORKSPACE_BASE}"

# 0.1 先检测是否已安装
action: exec
command: command -v joycode-cli 2>/dev/null && joycode-cli --version && echo "ALREADY_INSTALLED" || echo "NOT_FOUND"
```

| 结果 | 处理 |
|------|------|
| `ALREADY_INSTALLED` | 回复"已经装好了，版本是 x.x.x" |
| `NOT_FOUND` | 继续执行安装 |

```yaml
# 1. 全局安装
action: exec
command: npm install -g joycode-cli 2>&1
timeout: 120

# 2. 检查 joycode-cli 模型配置是否正确
action: exec
command: |
  MODEL=$(cat ~/.joycode/config.toml 2>/dev/null | grep '^model' | sed 's/model = //; s/"//g')
  echo "CURRENT_MODEL:${MODEL:-default}"

# 3. 检查 joycode-cli 功能是否正常
action: exec
command: joycode-cli exec --help >/dev/null 2>&1 && echo "JOYCODE_READY" || echo "JOYCODE_NOT_READY"

# 4. 检查登录状态
action: exec
command: joycode-cli login status 2>&1
```

| 登录状态 | 处理 |
|----------|------|
| 已登录（Logged in） | 安装完成 ✅ |
| 未登录 | **需要用户协助完成 OAuth 登录**（见下文） |

**OAuth 登录需要用户操作：**

因为 `joycode-cli login` 需要浏览器 OAuth 交互（打开页面扫码/授权），AI 无法自动完成。
需要引导用户在 终端手动完成一步：

```yaml
action: joyme_joychat.send_personal_message
pin: <CURRENT_USER_ERP>
content: |
  JoyCode CLI 已经装好，但还需要一步登录认证。
  
  在终端里跑：
    joycode-cli login
  
  浏览器会弹出扫码/登录页，授权完成后回来跟我说一声就行。
```

**用户授权完成 → 重新检测登录状态 → 回复用户：**

```
✅ JoyCode CLI 装好并登录成功，版本 x.x.x
下次你说「扫描PRD」就会自动使用多模态编码模式了。
```

**安装失败 → 回复用户：**
```
❌ 安装失败了，报错信息：
{错误信息}

可能是因为环境缺少依赖，建议手动排查或联系运维。
```

**补充：当用户反馈"已经登录好了"时，重新检测登录状态然后回复：**

```yaml
action: exec
command: joycode-cli login status 2>&1 && joycode-cli --version 2>&1
# 输出类似 "Logged in using ChatGPT" + 版本号
# → 回复 ✅ 已登录成功
```

```
首选：Claude-Opus-4.7（多模态，前端推荐）
后备：Kimi-K2.6（Claude 无配额时自动切换）
```

joycode-cli 通过 -m 参数指定模型，当前默认 ~/.joycode/config.toml 为 Claude-Opus-4.7。
编码时会根据 TECH_STACK 自动选择合适的模型参数。

---

## 技能概述

从 PRD 文档到可部署的代码分支，全自动完成。包含：

1. **定时扫描** — 周期性扫描 JoySpace「研发中」目录
2. **标题校验** — 校验 PRD 标题 `【平台名】xxx` 格式，不合规的京ME通知产品
3. **个人配置** — 读取用户个人配置（CODING_TOKEN、MR 策略）
4. **映射查询** — 查「平台-代码库」多维表定位仓库；平台不存在时自动补录
5. **生成开发方案** — 编码前先输出开发方案（含业务理解、方案设计、后端接口文档、DDL）
6. **自动编码** — 创建/复用分支 → 按 TECH_STACK 分流：前端走 JoyCode 多模态，后端走 JoyCode 代码模式 → 提交。含增量编译检查和全量编译验证
7. **后端单元测试** — 编译通过后自动执行 `mvn test`
8. **MR 管理** — 可选自动创建 MR（目标分支从个人配置读取）
9. **通知** — 完成后京ME通知用户和产品（含分支名 + 下次如何关联）

---

## 环境适配说明

本技能自动适配 macOS / WSL / Linux 三种环境：
- 所有文件路径通过 `{WORKSPACE_BASE}` 变量引用
- 每次执行前请先运行环境检测脚本确认 `WORKSPACE_BASE` 值
- cron 任务 payload 中为当前用户硬编码了路径，直跑无问题
- 手动调试时，记得先 export WORKSPACE_BASE

---

## Step 0 — 安装检测与自动搭建（仅首次运行执行）

### ⚠️ 绝对规则：团队已存在时，严禁执行本 Step 0 的任何创建操作

**本 Step 0 仅适用于以下场景：**
- 用户首次安装技能（手动/技能市场安装后首次触发）
- 用户说「配置一下」「初始化」「setup」「安装一下」等关键词

**cron 定时触发时，如果团队已存在，严禁执行 Step 0。**

### 检测逻辑

**0.1 检测团队知识库**

```yaml
action: joyme_joyspace
  action: joyspace.search_team
  search: "PRD自动研发"
```

| 结果 | 处理 |
|------|------|
| 存在（count > 0）→ 取第 1 个 team_id | **停止 0.1-0.4 的创建** → 直接跳过 Step 0 进入 Step 1 |
| 不存在 → 创建团队 | 自动创建名为 "PRD自动研发空间【{用户ERP}】" 的知识库 |
| 创建失败 | 京ME通知用户手动创建，结束流程 |

> **🚫 禁止：** 如果团队已存在（search_team 返回结果），不得在根目录创建任何名为 `PRD自动研发空间【{用户ERP}】` 的文档。

**0.2 检测用户文件夹 (ERP 名称)**

```yaml
action: joyme_joyspace
  action: joyspace.list_folders
  team_id: <TEAM_ID>
  # 返回所有一级文件夹 → 匹配 name == 当前用户 ERP
```

| 结果 | 处理 |
|------|------|
| 存在 | 继续 0.3 |
| 不存在→create_folder | 以用户 ERP 名创建文件夹 |

**0.3 检测并创建所需子文件夹**

```yaml
action: joyme_joyspace
  action: joyspace.list_folders
  team_id: <TEAM_ID>
  folder_id: <FOLDER_用户>
```

需要匹配以下子文件夹：

| 文件夹名 | 不存在时的处理 |
|----------|-------------|
| **研发中** | `joyspace.create_folder` →  name="研发中", folder_id=用户文件夹 |
| **研发完成** | 同上 → name="研发完成" |
| **开发方案** | 同上 → name="开发方案" |
| **执行记录** | 同上 → name="执行记录" |

**0.4 检测并创建所需文档**

| 文档名 | 不存在时的处理 |
|--------|-------------|
| **我的个人配置** | `create_doc_routing` → 标题="我的个人配置", 内容=标准模板 |
| **PRD产品-代码仓库映射表** | `create_doc_routing` → doc_type="aitable", 标题="PRD产品-代码仓库映射表", 内容=标准多维表模板 |

**我的个人配置 — 标准模板：**
```
# 我的个人配置

token: <请在此粘贴 CODING_TOKEN>
是否自动创建MR: 是
MR 目标分支: uat
是否自动合并: 否
默认基础分支: master
Relay Cookie: <可选>
maven_profile: <可选，如 dev/test/prod>
skip_tests: <可选，true/false，编译与单元测试是否跳过>
deploy_env: <可选，如 uat/pre/prod>
```

**映射表 — 标准多维表模板：**

```yaml
# 创建工作表1：平台-代码库
action: aitable.createDbSheet
  name: "平台-代码库"
  fields:
    - name: "平台名称", type: "MultiLineText"
    - name: "仓库地址(API路径)", type: "MultiLineText"
    - name: "SSH克隆地址", type: "MultiLineText"
    - name: "技术栈", type: "MultiLineText"
    - name: "基础分支", type: "MultiLineText"
    - name: "数据源", type: "MultiLineText"
    - name: "表前缀", type: "MultiLineText"
  
action: aitable.createDbSheet
  name: "模块-文件路径"
  fields:
    - name: "平台名称", type: "MultiLineText"
    - name: "模块名称", type: "MultiLineText"
    - name: "文件路径", type: "MultiLineText"
    - name: "来源PRD", type: "MultiLineText"

# view 配置
action: aitable.createDbView, name: "默认视图", view_type: "Grid"
```

> **注意：** 创建多维表和添加字段分两步。
> 1) `createDocRouting` + `doc_type="aitable"` 创建空表
> 2) `aitable.getSchema` 查看已有字段
> 3) `aitable.createDbSheet` 创建工作表
> 4) `aitable.createDbFields` 逐个添加字段
> 5) `aitable.createDbView` 创建视图
>
> 创建前**必须**先读取 `joyme-joyspace/references/aitable.md` 确认字段类型和数据结构。
> 创建过程中每一步都要检查返回值，失败则通知用户。

**0.5 检测并自动创建 cron 定时任务**

**0.5a — PRD 自动编码监控（每 30 分钟）**

```yaml
# 检测已有 cron 任务
action: cron.list
```

```yaml
# 过滤出名称匹配 "PRD自动编码监控" + 用户ERP 的任务
# 匹配规则：name 包含 用户ERP 且 包含 "PRD" 且 包含 "编码" 或 "监控"
```

| 结果 | 处理 |
|------|------|
| 存在 | 跳过（不重复创建） |
| 不存在 | 自动创建 cron job（每 30 分钟）|

**cron job 配置：**

```yaml

```yaml
# 0.5a — PRD 自动编码扫描监控（每 30 分钟，轻量版）
# 只做扫描，不做完整编码。发现新 PRD 后启动独立编码任务。

name: "【{用户ERP}】PRD自动编码监控-扫描"
schedule: { kind: "every", everyMs: 1800000 }  # 每 30 分钟
sessionTarget: "isolated"
delivery:
  mode: none  # 扫描任务轻量化，编码完成后由编码专用任务通知
payload:
  kind: "agentTurn"
  timeoutSeconds: 600  # 扫描用 10 分钟就够
  message: |
    ## {用户ERP} · PRD 自动编码扫描

    这是每 30 分钟的定时扫描任务，**只负责扫描，不做编码**。

    ### 上下文信息
    - 用户:  {用户姓名}, ERP: {用户ERP}
    - 团队ID: {TEAM_ID}
    - **研发中**目录 folder_id: {FOLDER_研发中}
    - **研发完成**目录 folder_id: {FOLDER_研发完成}
    - **开发方案**目录 folder_id: {FOLDER_开发方案}
    - **执行记录**目录 folder_id: {FOLDER_执行记录}
    - 映射表 page_id: {DOC_映射表}, 表1(sheet_id=1)和表2(sheet_id=2)
    - 个人配置 page_id: {DOC_个人配置}
    - CODING_TOKEN 在 \${WORKSPACE_BASE:-/root/.joyclaw/workspace}/memory/coding-token.md
    - 技能目录: \${WORKSPACE_BASE:-/root/.joyclaw/workspace}/skills
    - 记录文件: \${WORKSPACE_BASE:-/root/.joyclaw/workspace}/memory/prd-auto-coding-records.md

    ### 工作模式
    本任务只做扫描和启动编码，不做全量编码：
    - 发现新 PRD → 记录记录文件 ✅
    - 启动一个不设超时的一次性编码 cron 任务 ✅
    - 不在本 session 内编码 ❌

    ### 步骤

    #### 1. 目录验证与扫描
    - 调用 get_page_basic_info 确认研发中目录名称
    - list_doc_by_page 列出该目录下所有文档（分页遍历，不能只取第一页）
    - 读取 prd-auto-coding-records.md 已处理记录列表

    #### 2. 比对并处理 PRD
    - 对每篇文档获取 pageId、更新时间、标题
    - 已在记录中且无更新且状态为 completed → 跳过（已完成的 PRD 不再处理）
    - 已在记录中且无更新但状态为 scanning → **检查编码任务是否存活**
      - 用 cron.list 查看是否存在 name 含 "编码任务-{pageId}" 的 enabled 任务
      - 如果存在 enabled 的编码任务 → 跳过（任务还在跑）
      - 如果没有 enabled 的编码任务 → **视为任务断裂**，进入第 3 步重新启动编码
    - 新文档或内容有更新 → 进入第 3 步

    #### 3. 处理新 PRD
    a. 读取 PRD 内容（get_normal_markdown_content）
    b. 格式检查：标题必须为【平台名】xxx 格式
    c. 更新记录文件，添加新条目并标记状态 "scanning"
    d. 用 cron.run 启动一个一次性编码任务（见下）

    #### 4. 启动全自动编码（通过 cron.run）

    ```yaml
    # 创建一次性编码任务（不设超时）
    action: cron.run
    job:
      name: "【{用户ERP}】编码任务-{PRD_pageId}"
      schedule: { kind: "at", at: "<当前时间 + 1分钟, ISO格式>" }
      sessionTarget: isolated
      payload:
        kind: "agentTurn"
        timeoutSeconds: 0  # 不设超时，跑完为止！
        message: |
          ## {用户ERP} · PRD 编码任务 ← 由扫描任务触发

          这是一个不设超时的完整编码任务，跑完所有步骤才能结束。

          ### 上下文信息
          - 用户: {用户姓名}, ERP: {用户ERP}
          - 团队ID: {TEAM_ID}
          - PRD pageId: <PRD的pageId>
          - PRD 标题: <PRD标题>
          - 研发完成目录 folder_id: {FOLDER_研发完成}
          - 开发方案目录 folder_id: {FOLDER_开发方案}
          - 执行记录目录 folder_id: {FOLDER_执行记录}
          - 映射表 page_id: {DOC_映射表}, 表1(sheet_id=1)和表2(sheet_id=2)
          - 个人配置 page_id: {DOC_个人配置}
          - CODING_TOKEN: 从 \${WORKSPACE_BASE:-/root/.joyclaw/workspace}/memory/coding-token.md 读取

          ### 编码流程（不设超时，逐步骤执行完为止）
          
          1. 读取 PRD 内容和记录文件，更新状态 → "coding"
          2. 读取个人配置（CODING_TOKEN、MR策略、maven_profile等）
          3. 查映射表，平台不在时自动补录
          4. 仓库操作：验证仓库、创建/复用分支
          5. 生成开发方案文档（含：业务理解→方案设计→后端接口文档→DDL模板→风险），放开发方案目录
          6. 自动编码（优先 joycode-cli，按 TECH_STACK 分流）
          7. Java 增量编译 + 全量编译验证
          8. 后端 mvn test 单元测试
          9. 创建 MR（如果个人配置允许）
          10. 更新映射表，创建执行记录文档
          11. 移动 PRD 到研发完成目录
          12. 更新记录文件，标记为 "completed"
          13. 用 joyme_joychat.send_personal_message 通知 liuliang213

          ⚠️ 没有超时限制！跑完为止！
    ```

    #### 5. 继续扫描下一个 PRD（循环）

    ### 注意事项
    - cron 自动触发，无新增 PRD 时静默结束
    - 扫描到新 PRD 后只负责启动编码任务，不参与编码
    - 禁止在空间根目录创建任何文档或目录
## {用户ERP} · 失败复盘周汇总

    这是每周日 10:00 的自动复盘汇总任务。

    你的任务是扫描所有已完成 PRD 的评论区，提取包含 `## 🤖 失败复盘` 标记的评论，
    汇总到 knowledge/ 目录，再推送到 skills-all 仓库的 skill-v4 分支。

    具体执行失败复盘记录器（failure-recorder）SKILL.md 中第 2 节「挖掘器（Miner）」的完整流程：
    1. 查 workspace/knowledge/ 目录，不存在则创建
    2. 查 PRD 自动研发空间 → 研发完成目录的所有 PRD
    3. 对每篇 PRD 用 joyspace.get_normal_markdown_content 看全文
    4. 正则匹配 `## 🤖 失败复盘` 标记
    5. 只提取本周（上周日到本周六）的复盘，去重归类
    6. 按问题类型分组汇总
    7. 生成 knowledge/weekly-YYYY-Www.md（标准格式参考 failure-recorder SKILL.md）
    8. git add -> commit -> push 到 skills-all 仓库 skill-v4 分支
    9. 京ME通知用户「周报已生成」
```

**创建成功 → 通知中追加一行：**
```
7. 复盘周汇总任务（每周日10:00自动汇总复盘记录→知识库）✓
```

> **⚠️ 重要：** 本技能与 failure-recorder 技能配合构成完整闭环。
> - prd-auto-coding（本技能）：编码出错时 Step 12 写复盘评论
> - failure-recorder（配套技能）：每周日汇总复盘评论 → 知识库 → 模型学习
> 两个都装齐了，才能持续提升编码质量。

**创建成功 → 京ME通知：**
```
✅ PRD 自动编码环境搭建完成！
已自动完成：
1. 知识库「PRD自动研发空间」✓
2. 个人文件夹「{ERP}」✓
3. 「研发中」「研发完成」目录 ✓
4. 个人配置文档（待你补充 token）✓
5. PRD-代码仓库映射表（待配置平台）✓
6. PRD扫描任务（每30分钟自动扫描研发中目录）✓
7. 复盘周汇总任务（每周日10:00自动汇总复盘记录→知识库）✓

接下来：
1️⃣ 更新个人配置文档 → 填入 CODING_TOKEN
2️⃣ 配置映射表 → 添加你的平台和仓库
3️⃣ 将 PRD 文档移到「研发中」目录 → 自动开始编码
```

**0.6 京ME通知模板 — 创建失败/权限不足**

```
⚠️ PRD 自动编码环境搭建遇到问题：

{失败具体原因}

请在 JoySpace 中手动创建：
1. 团队知识库 → 搜索或新建「PRD自动研发」
2. 个人配置 → 参考 prd-auto-coding SKILL.md 的前置条件
3. 映射表 → 同上
```

### 0.0 安装检测 — 挂载在所有入口（含去重防护）

**不管是手动触发（「扫描PRD」「自动研发」）还是 cron 定时触发，**
**都先执行一次安装检测：**

```yaml
# 步骤一：按名称查找团队知识库
action: joyme_joyspace
  action: joyspace.search_team
  search: "PRD自动研发"
```

| 结果 | 处理 |
|------|------|
| 存在（count > 0）→ 取第 1 个 team_id | 跳过创建 → 直接进入 Step 1 |
| 不存在 | 执行下方「唯一创建流程」|

> **⚠️ 绝对禁止：** 团队已存在时，严禁再次调用 `search_team` 之外的任何创建操作（包括 create_team、create_doc_routing）。仅 Step 1 正常流程中缺失的资源（映射表、个人配置）才允许按名称搜索后创建。
>
> **⚠️ 首页文档防护：** `search_team` 找到已有团队知识库后，**严禁在空间根目录下创建任何名为`PRD自动研发空间【{用户ERP}】`的文档**。如需介绍文档，仅限在空间目录内（不创建新文档，直接用已有的即可）。

**「唯一创建流程」（仅当团队不存在时执行一次）：**

```yaml
# 创建团队知识库 → JoySpace 会自动生成同名首页文档在根目录
action: joyme_joyspace  # 创建团队（create_team）
# 注意：此步骤会由 JoySpace 自动在根目录生成一篇同名首页说明文档
```

**重复搭建防护：** 检测到团队已存在 → **严格跳过 Step 0 全流程**（包括 0.1-0.4 的创建操作）→ 直接进入 Step 1

---

## 前置条件

### 环境变量（可选）
```bash
export CODING_TOKEN="xxxx"  # coding.jd.com 个人访问令牌
```
如未设置 ENV，技能会自动去 JoySpace 个人配置文档读取 `token:` 字段。
> **注意：** CODING_TOKEN 仅用于 Coding Open API 调用（读文件、写文件、创建分支等）。
> git clone/checkout 等需要 SSH 认证，请确保该 Coding 账号已配置 SSH Key。

### 工作空间

```
prd-auto-coding/           ← 技能目录
  ├── SKILL.md             # 本文件
  ├── references/
  │   └── case.md          # 案例记录
  └── scripts/
      ├── coding_helper.py  # Coding Open API 封装
      ├── config_reader.py  # 个人配置解析
      ├── knowledge_reader.py  # 知识库读取（历史复盘 → 编码约束）
      └── relay_extractor.py  # Relay 设计稿元数据提取（未来）
```

### JoySpace 资源依赖

技能**不写死任何 ID**，所有资源按名称查找，方便他人安装即用。

| 资源 | 查找规则 | 用途 |
|------|---------|------|
| 团队知识库 | 当前用户有权限的、名称含「PRD自动研发」的团队 | 所有资源所在根目录 |
| 用户文件夹 | 知识库根目录下，名称等于当前用户 ERP 的文件夹 | 每人独立配置空间 |
| 个人配置文档 | 用户文件夹下，名称叫「我的个人配置」的文档 | CODING_TOKEN、MR 策略 |
| 映射表（平台-代码库） | 知识库根目录下，名称叫「PRD产品-代码仓库映射表」的多维表，工作表 1 | 平台→git仓库地址 |
| 映射表（模块-文件路径） | 同一多维表，工作表 2 | 模块→源码路径 |
| 研发中目录 | **用户文件夹下**，名称叫「研发中」的文件夹 | PRD 来源 |
| 研发完成目录 | **用户文件夹下**，名称叫「研发完成」的文件夹 | PRD 完成后移入 |

---

## 工作流

### 按名称查找资源（全局前置步骤）

每次任务开始时，先用名称查找所有资源，缓存结果供后续使用。

**查找团队知识库：**

```yaml
action: joyme_joyspace
  action: joyspace.search_team
  search: "PRD自动研发"  # 取名称含此关键词的团队，选第1个
  # 返回: { team_id, name }
```

**查找知识库根目录下文件夹/文档：**

```yaml
action: joyme_joyspace
  action: joyspace.list_folders
  team_id: <上一步得到的 team_id>
  # 返回所有一级文件夹 → 匹配出：用户文件夹（name==当前ERP）
```

```yaml
action: joyme_joyspace
  action: joyspace.list_doc_by_page
  team_id: <team_id>
  # 返回所有一级文档 → 匹配出：映射表（name=="PRD产品-代码仓库映射表"）
```

**查找用户文件夹内部结构：**

```yaml
action: joyme_joyspace
  action: joyspace.list_folders
  team_id: <TEAM_ID>
  folder_id: <FOLDER_用户>
  # 返回子文件夹 → 匹配出：研发中、研发完成、开发方案、执行记录
```

```yaml
action: joyme_joyspace
  action: joyspace.list_doc_by_page
  team_id: <TEAM_ID>
  folder_id: <FOLDER_用户>
  # 返回子文档 → 匹配出：我的个人配置
```

**缓存结构（后续步骤直接用名称引用）：**

```
TEAM_ID          = search_team 结果
FOLDER_用户       = 根目录下 name == 当前用户ERP 的文件夹 id
FOLDER_研发中     = 用户文件夹下 name == "研发中" 的文件夹 id
FOLDER_研发完成   = 用户文件夹下 name == "研发完成" 的文件夹 id
FOLDER_开发方案   = 用户文件夹下 name == "开发方案" 的文件夹 id
FOLDER_执行记录   = 用户文件夹下 name == "执行记录" 的文件夹 id
DOC_个人配置      = 用户文件夹下 name == "我的个人配置" 的 pageId
DOC_映射表       = 根目录下 name == "PRD产品-代码仓库映射表" 的 pageId
```

若目录/文档不存在 → 结束流程并京ME通知用户：「未找到 {资源名}，请先在知识库创建」

```yaml
# 获取当前用户 ERP（用于后续通知和查找个人文件夹）
action: joyme_joywork
  action: get_user_profile
# 返回: { emplAccount, ddAppId, userId, ... }
# 缓存为变量: CURRENT_USER_ERP
```

```yaml
action: read file
file: \${WORKSPACE_BASE:-/root/.joyclaw/workspace}/memory/prd-auto-coding-records.md
fallback: 文件不存在 → 空列表
```

记录格式（YAML）：

```yaml
processed:
  - id: "xxx"          # PRD 文档 pageId
    title: "【天策平台】xxx"
    platform: "天策平台"
    branch: "feat/xxx"
    mr_url: "https://..."   # 可选
    time: "2026-05-11 18:00"      # 首次处理时间
    updated_at: "2026-05-11 18:00" # 最新一次修改时间（与文档 updatedAt 对比）
```

---

### Step 2 — 扫描「研发中」目录

```yaml
action: joyme_joyspace
  action: joyspace.list_doc_by_page
  team_id: <TEAM_ID>
  folder_id: <FOLDER_研发中>
```

比对已处理 ID 列表，分两类处理。

**提取以下信息供后续使用：**
```yaml
# 每个 page 对象中提取：
- pageId         # 文档 ID
- title          # 标题（含平台名、分支关联信息）
- createdByErp   # PRD 创建者 ERP（通知产品时需要）
- updatedAt      # 文档最后更新时间（用于 2B 判断）
```

### 2A — 新增 PRD（pageId 未处理过）
按完整流程：Step 3 → Step 6（创建新分支）

### 2B — 已处理 PRD 的更新（pageId 已存在记录中）
产品修改同一篇 PRD 文档后重新放进「研发中」→ 直接更新已有分支的代码。

处理方式：
1. **不创建新分支**，直接从记录中读取上次的 branch 名
2. **不验证标题格式**（已有分支不需要重新校验）
3. **重新读取 PRD 最新内容**（Step 6.1），同时注意 PRD 更新是否改变了平台名
4. **跳过 6.3-6.4**（基线分支和创建分支步骤）
5. **直接执行修改代码 + 提交**（Step 6.5）
6. **不需要移动文档**（已经处理过的 PRD 不需要移入研发完成）

### 2B5 — 断裂任务修复（scanning 状态但编码任务不存在）

如果 PRD 在已处理记录中，状态为 `scanning` 但对应的编码 cron 任务已不存在或失效，
说明编码任务创建后因超时/异常断裂了。这种情况按以下方式处理：

**检测条件：**
1. 记录中状态 = `scanning`
2. 调用 cron.list，不存在 name 含 `编码任务-{pageId}` 的 enabled 任务

**处理方式：**
1. 更新记录中的扫描时间戳，保持状态为 `scanning`
2. 按 Step 3 的逻辑**重新启动一次编码 cron 任务**（同发现新 PRD 的启动逻辑）
3. 不需要重新校验标题格式（之前已校验过）
4. 不需要重新读取 PRD 内容（编码任务启动后会自己读）
5. 静默启动，不需要通知用户

### 2C — 已标记"需人工评估"的 PRD 重新评估（重要！）
如果 PRD 在已处理记录中，但状态为「需人工评估」「已通知人工处理」「需求梳理文档」等标记，
**每次扫描都应重新评估其内容**（因为产品可能已更新 PRD 内容使其具备编码条件）。

处理方式：
1. **重新读取 PRD 内容**，按 Step 3（标题校验）+ Step 3.5（Relay 检测）标准执行
2. 若内容已更新到可编码 → 按 2A（新需求）处理（创建新分支、移动文档到研发完成）
3. 若仍不可编码 → 更新记录中的评估时间戳，跳过（不重复通知用户）

> ⚠️ 注意：2C 流程中必须执行 Step 3.5（检测 Relay 链接），否则含有 Relay 设计稿的 PRD
> 即使后来更新了内容也不会被检测到 relay 链接，导致不会因为 cookie 过期而通知用户。

**判断依据：** 比对「研发中」目录的文档 ID 与已处理记录中的 id 字段。
- 不在记录中 → 2A（新需求）
- 在记录中，状态含「需人工评估」「人工处理」「需求梳理」等关键词 → **走 2C（重新评估）**
- 在记录中，状态不含上述关键词，且文档更新时间 `updatedAt` 比记录中的 `time` 更新 → 2B（更新需求）
  - **⚠️ 注意：** 此时还需检查标题中的 `【平台名】` 是否与历史记录一致。
    - 平台名没变 → 正常走 2B 流程
    - 平台名变了 → 视为新需求（原分支已不适用），按 2A 处理
- 在记录中且未更新 → 跳过

**无新增也无更新** → 回复「本次扫描无新增 PRD」（仅在手动执行时输出；如 cron 触发的扫描，无新增时静默结束）

---

### Step 3 — 读取个人配置

```yaml
action: joyme_joyspace
  action: joyspace.get_normal_markdown_content
  page_id: <DOC_个人配置>
```

手动解析 markdown 内容中的：
- `token:` → CODING_TOKEN
- `是否自动创建MR:` → auto_mr (是/否)
- `MR 目标分支:` → mr_target_branch (如 uat)
- `是否自动合并:` → auto_merge (是/否)
- `默认基础分支:` → default_base_branch (如 master)
- `Relay Cookie:` → relay_cookie (可选，用于 Relay 原型解析)

**注意：CODING_TOKEN 和 relay_cookie 不要明文写入记忆文件**

---

### Step 3.5 — 检测 PRD 中的 Relay 原型链接（新增）

**3.5.1 获取 PRD 完整 JSON 内容**

```yaml
action: joyme_joyspace
  action: get_normal_json_content
  page_id: <PRD pageId>
```

**3.5.2 搜索 Relay 链接**

遍历 JSON 中的 text、link 字段，用正则匹配：
- `relay\.jd\.com/file/design\?id=(\d+)`
- `l-api\.jd\.com/codesign/design/(\d+)`

```python
import re

# 方式 1：正则搜索 text/link 字段中的 design 链接
design_ids = re.findall(r'(?:relay\.jd\.com/file/design\?id=|l-api\.jd\.com/codesign/design/)(\d+)', json_str)

# 🔍 方式 2：递归遍历 JSON 所有节点，寻找 embed-iframe 类型的 Relay 组件
# 这些在 PRD JSON 中表现为 bizCode: "Relay"，url 参数含 id=xxxxx
def find_relay_design_ids(data, results=None):
    if results is None:
        results = []
    if isinstance(data, dict):
        # 检测 embed-iframe 类型的 Relay 卡片
        if data.get('type') == 'embed-iframe' or (data.get('cardType') == 'inline' and data.get('type') == 'embed-iframe'):
            val = data.get('value', {})
            if isinstance(val, dict) and val.get('bizCode') == 'Relay':
                url = val.get('url', '') or val.get('pasteUrl', '')
                id_match = re.search(r'[?&]id=(\d+)', url)
                if id_match:
                    results.append(id_match.group(1))
        for v in data.values():
            find_relay_design_ids(v, results)
    elif isinstance(data, list):
        for item in data:
            find_relay_design_ids(item, results)
    return results

embed_design_ids = find_relay_design_ids(json.loads(json_str))

# 合并去重
design_ids = list(set(design_ids + embed_design_ids))
```

**找到链接 → 提取 design_id → 继续 3.5.3**
**未找到链接 → 跳过（不影响后续编码）**

**3.5.3 检查 Relay Cookie 配置**

从个人配置中读取 `relay_cookie` 字段：

```python
relay_cookie = personal_config.get("relay_cookie", "")
```

| 情况 | 处理 |
|------|------|
| relay_cookie 为空 | 京ME通知用户配置，标记 PRD 并继续编码（不阻塞） |
| relay_cookie 存在 | 跳到 3.5.4 调用 API |
| API 返回 401/403 | 京ME通知 cookie 过期，标记 PRD 并继续编码 |

**3.5.4 调用 API 获取设计稿元数据**

```bash
python3 {workspace}/skills/prd-auto-coding/scripts/relay_extractor.py <design_id> "<relay_cookie>"
```

**输出保存：**
```yaml
action: write
file: \${WORKSPACE_BASE:-/root/.joyclaw/workspace}/memory/prd-{pageId}-design.json
content: <relay_extractor.py 输出的 JSON>
```

**3.5.5 编码时注入设计稿信息**

在 Step 6.4 编码循环中，如果 design_cache 存在：

```python
# 伪代码
design_cache = read_json(f"memory/prd-{pageId}-design.json")
if design_cache and design_cache.get("success"):
  design_info = {
    "页面名称": design_cache.get("design_title"),
    "Tab页": design_cache.get("tabs", []),
    "组件/功能点": design_cache.get("components", []),
    "迭代记录": design_cache.get("iterations", []),
    "关联代码文件": design_cache.get("code_files", [])
  }
  # 注入到编码 prompt
```

---

### Step 4 — 查映射表

查「平台-代码库」表（映射表工作表 1）：

```yaml
action: joyme_joyspace
  action: aitable.listRecordsByPage
  page_id: <DOC_映射表>
  sheet_id: 1
```

> ⚠️ **注意：listRecordsByPage 返回的记录中，fields 字段包含「技术栈」列的值。**
> **必须从结果中提取当前平台匹配的「技术栈」值，缓存为变量 TECH_STACK 供 Step 6.5 编码时使用。**
> 如果映射表中当前平台的技术栈列为空 → 默认值 `"未知"`（编码时提醒但不用强制限制）。

查「模块-文件路径」表（映射表工作表 2）：

```yaml
action: joyme_joyspace
  action: aitable.listRecordsByPage
  page_id: <DOC_映射表>
  sheet_id: 2
```

构建：
- **平台名称列表** — 用于标题校验
- **平台→仓库信息** — 用于编码
- **平台→模块路径** — 用于确定改动文件
- **平台→技术栈** — 缓存为 `TECH_STACK` 变量，编码时注入约束（如 `less` / `scss` / `vue` 等）

**4.1 — 自动补录平台（当前平台不在映射表时）**

如果 Step 5 及后续步骤确认了 PRD 标题合法（平台名有值），但该平台不在工作表1中：

```yaml
action: joyme_joyspace
  action: aitable.createRecords
  page_id: <DOC_映射表>
  sheet_id: 1
  records:
    - fields:
        "平台名称": "<当前平台名>"
        "技术栈": "java"
        "基础分支": "master"
```

> 自动补录后：继续编码流程（不阻塞），京ME通知用户「已自动补录平台 {名称} 到映射表，请补充仓库地址信息」。
>
> **技术栈默认值规则：** 如果无法确定平台的技术栈，默认 `"java"`（京东后端项目主流）。
> 本次编码使用默认值，后续用户可自行修改映射表。

---

### Step 5 — 标题校验

PRD 文档标题 **必须** 格式：`【平台名称】PRD描述`

**校验逻辑：**

| 条件 | 处理 |
|------|------|
| 标题不含 `【】` | 京ME通知 PRD 创建人/张云，附完整平台列表 **同时记录到阻塞 PRD 列表** |
| 含 `【】` 但平台名不在映射表 | 京ME通知 PRD 创建人/张云，附完整平台列表 **同时记录到阻塞 PRD 列表** |
| `【平台名】xxx` 合法 | 继续下一步 |

**关于阻塞 PRD 的自动重扫：**

当标题校验失败时，该 PRD 被记录到 `{workspace}/memory/prd-blocked-records.md`。
下次 cron 扫描时，系统会检查阻塞列表中的 PRD 文档是否有**内容更新**。
如果产品已经修复了标题但仍在「研发中」目录，下次扫描会重新尝试编码，
不会因为一次校验失败就永久放弃。

```yaml
# 阻塞 PRD 记录格式 (memory/prd-blocked-records.md)
- id: "xwlHwn8LkrDoRkt9gQAv"
  title: "不合规标题"
  reason: "标题缺少【平台名】"
  created_at: "2026-05-26 10:30:00"
  updated_at: "2026-05-26 10:30:00"  # PRD 文档最新更新时间
  notified: true
```

**自动重扫判断逻辑：**
1. Step 2 扫描「研发中」时，检查 pageId 是否在阻塞列表中
2. 如果在阻塞列表中，对比文档 `updatedAt` 与记录中的 `updated_at`
3. 如果文档已更新（产品修了标题），走完整的 Step 5 重新校验
4. 如果校验通过 → 从阻塞列表移除 → 继续编码
5. 如果校验仍失败 → 更新阻塞记录的 `updated_at` -> 跳过
6. 如果阻塞 PRD 已从「研发中」移走（废弃该需求）→ 从阻塞列表清理

> **⚠️ 没通知过 → 发通知。通知过的 → 下次扫描自动检查文档是否更新，不重复通知。**

**通知模板（京ME）：**

**a）PRD 标题规范提醒**

```
【PRD标题规范提醒】

PRD「{标题}」标题格式不正确，请按下述规范修改标题：

=== 支持的平台列表（复制对应行修改标题即可）===

- 【天策平台】请在这里填写PRD描述
- 【×××平台】请在这里填写PRD描述
...

=====

示例正确标题：【天策平台】权限校验优化
```

**b）Relay Cookie 未配置提醒**（PRD 含 Relay 链接但个人配置无 relay_cookie）

```
【Relay 原型配置提醒】

PRD「{PRD标题}」包含 Relay 原型链接，需配置 Cookie 才能获取设计详情。

配置方式（一次配置长期使用，过期后重新操作）：
1. 电脑打开 Chrome → 登录 Relay → F12 → Network 标签
2. 刷新页面 → 找到 codesign/design/.../detail 请求
3. 右键 → Copy as cURL
4. 提取 -b "..." 后面的完整 cookie 值
5. 更新 JoySpace 个人配置文档，添加：
   relay_cookie: <粘贴完整的cookie字符串>

（不影响本次编码，但后续扫描时会自动解析设计稿）
```

**c）Relay Cookie 过期提醒**（API 返回 401/403）

```
【Relay Cookie 过期提醒】

Relay Cookie 已过期，PRD「{PRD标题}」的设计稿信息无法获取。

请重新按 F12 → Network → Copy cURL 的操作更新个人配置中的
relay_cookie 字段。
```

**发送方式：** `joyme_joychat.send_personal_message`
- 如果能获取 PRD 创建者 ERP → 发给他
- 如果不能 → 发给当前用户（`CURRENT_USER_ERP`）

---

### Step 5.5 — 生成开发方案（含后端接口文档）

在编码之前，先在 JoySpace 指定目录下生成开发方案文档，确保实现方案和接口定义先行确定。

**5.5.1 创建开发方案文档**

⚠️ **必须严格按下方 5.5.2 的内容结构生成开发方案，不得省略任何章节，特别是 `## 0. PRD 链接与分支信息` 必须包含完整的 PRD 链接和开发分支名。**

```yaml
action: joyme_joyspace
  action: create_doc_routing
  title: "{PRD标题}-开发方案"
  team_id: <TEAM_ID>  # 与 PRD 在同一知识库
  folder_id: <FOLDER_开发方案>  # 用户文件夹下新建/查找「开发方案」目录
  content: <markdown 格式的开发方案内容，严格按 5.5.2 模板生成，缺一不可>
```

> ⚠️ **特别注意：** PRD 链接必须使用 `get_page_basic_info` 获取的 link 字段（格式如 `https://joyspace.jd.com/pages/{pageId}`），开发分支名必须使用本次编码实际创建的分支名。**禁止使用其他 PRD 或历史分支的链接和分支名。**

> 如果用户文件夹下还没有「开发方案」目录，先创建：
> ```yaml
> action: joyme_joyspace
>   action: joyspace.create_folder
>   name: "开发方案"
>   team_id: <TEAM_ID>
>   folder_id: <FOLDER_用户>
> ```

**5.5.2 开发方案内容结构**

开发方案文档必须包含以下章节：

```markdown
# {PRD标题}-开发方案

## 0. PRD 链接与分支信息

- **PRD 链接：** {PRD文档的 JoySpace 链接}
- **开发分支：** {本次开发使用的分支名}
- **基础分支：** {目标合并分支，从个人配置读取}

---

## 1. 业务理解
{对 PRD 需求的核心业务理解，提炼出需要实现的关键功能点}

## 2. 方案设计
{整体技术方案，包含：架构调整、核心逻辑流程、涉及的前后端改动范围等}

## 3. 后端接口文档
{后端 API 变更清单，格式如下：}

### 3.1 新增接口

#### POST /api/xxx/xxx
- **功能说明：** {接口功能描述}
- **请求参数：**
  | 参数名 | 类型 | 必填 | 说明 |
  |--------|------|------|------|
  | field1 | String | 是 | xxx |
  | field2 | Integer | 否 | xxx |
- **响应示例：**
  ```json
  { "code": 200, "data": { ... }, "msg": "成功" }
  ```

#### PUT /api/xxx/xxx
{同上格式}

### 3.2 修改接口

#### GET /api/xxx/xxx
- **变更说明：** {具体变更内容}
- **新增/修改字段：**
  | 参数名 | 变更类型 | 说明 |
  |--------|---------|------|
  | xxx | 新增 | xxx |
- **兼容性：** 是否向前兼容

### 3.3 字段变更
{数据库/领域模型字段的新增、修改、删除}

## 4. 数据库变更
{DDL 语句或数据库变更说明，参考以下标准模板：}

### 4.1 新增字段
```sql
ALTER TABLE `{表名}` ADD COLUMN `{字段名}` varchar(32) NOT NULL DEFAULT '' COMMENT '{字段说明}';
ALTER TABLE `{表名}` ADD COLUMN `{字段名}` tinyint(4) NOT NULL DEFAULT 0 COMMENT '{字段说明}';
ALTER TABLE `{表名}` ADD COLUMN `{字段名}` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '{字段说明}';
```

### 4.2 修改字段
```sql
ALTER TABLE `{表名}` MODIFY COLUMN `{字段名}` varchar(64) NOT NULL DEFAULT '' COMMENT '{变更后说明}';
```

### 4.3 新增表
```sql
CREATE TABLE `{表名}` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `{字段1}` varchar(32) NOT NULL DEFAULT '' COMMENT '{说明}',
  `{字段2}` tinyint(4) NOT NULL DEFAULT 0 COMMENT '{说明}',
  `create_user` varchar(50) DEFAULT '' COMMENT '创建人',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_user` varchar(50) DEFAULT NULL COMMENT '修改人',
  `update_time` datetime DEFAULT NULL COMMENT '修改时间',
  `yn` tinyint(4) unsigned NOT NULL DEFAULT '1' COMMENT '是否存在',
  `ts` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '系统时间戳',
  PRIMARY KEY (`id`),
  KEY `idx_{字段1}` (`{字段1}`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='{表说明}';
```

### 4.4 索引变更
```sql
ALTER TABLE `{表名}` ADD INDEX `idx_{字段1}` (`{字段1}`);
```

> 如果不涉及数据库变更，标注「无数据库变更」。

## 5. 注意风险
{可能的风险点、兼容性问题、回滚方案等}

## 5. 注意风险
{可能的风险点、兼容性问题、回滚方案等}
```

**5.5.3 接口文档格式说明**

- 每个接口必须包含：HTTP 方法、路径、功能说明、请求参数表、响应示例
- 修改接口必须标注：变更说明、兼容性
- 如果是前端需求不涉及后端接口变更 → 标注「无后端接口变更，纯前端改动」

**5.5.4 记录开发方案文档 ID**

```yaml
action: write（追加）
file: \${WORKSPACE_BASE:-/root/.joyclaw/workspace}/memory/prd-auto-coding-records.md
content: |
  开发方案 pageId: {新创建的开发方案文档的 pageId}
```

> 该 pageId 后续会写入执行记录文档中，形成「PRD → 开发方案 → 代码 → 执行记录」的完整链路。

---

### Step 6 — 自动编码（标题合法的 PRD）

**6.1 读取 PRD 内容**

```yaml
action: joyme_joyspace
  action: joyspace.get_normal_markdown_content
  page_id: <PRD.getNormalPageInfo.page.id>
```

**6.2 设置 CODING_TOKEN + 健康检查**

优先从个人配置解析 result 中取 `token` 值，其次检查 ENV。

**获取 Token 后立即执行一次健康检查（无副作用）：**

```bash
python3 {workspace}/skills/prd-auto-coding/scripts/coding_helper.py verify-token
```

**健康检查结果处理：**

| 退出码 | 输出 | 处理 |
|--------|------|------|
| 0 | ✅ Token 有效：用户 xxx | 继续编码流程 |
| 1 | ❌ Token 无效：... | 京ME通知用户更新 Token，**跳过本次编码**，记录到阻塞列表 |
| 2 | TOKEN_EXPIRED\|... | 同上处理 |

**Token 无效时的通知：**

```
【CODING_TOKEN 过期提醒】

PRD「{PRD标题}」因 CODING_TOKEN 已过期无法编码。
请更新个人配置文档中的 token 字段：

1. 登录 https://coding.jd.com
2. 右上角 个人设置 → 访问令牌 → 新建令牌
3. 权限勾选 project:file（读取和写入）、project:repository（推送分支）
4. 复制令牌，更新到 JoySpace 个人配置文档：
   token: <粘贴新令牌>

更新完成后，系统将在下次扫描时自动继续处理。
（无需重新提交 PRD，不影响阻塞队列中的其他需求）
```

**阻塞 PRD 记录格式（与 Step 5 共享同一文件）：**

```yaml
# memory/prd-blocked-records.md 追加
- id: "xwlHwn8LkrDoRkt9gQAv"
  title: "【天策平台】xxx"
  reason: "CODING_TOKEN 过期"
  created_at: "2026-05-26 10:30:00"
  updated_at: "2026-05-26 10:30:00"
  notified: true
```

> **Token 修复后自动重试：** 下次 cron 扫描时，阻塞列表中的 PRD 会重新执行健康检查。
> Token 有效 → 从阻塞列表移除 → 继续编码。
> Token 仍无效 → 更新 `updated_at` 时间戳 → 跳过（不重复发通知）。

---

### Step 6.2.5 — 读取历史复盘知识库（编码质量约束注入）

在开始编码前，读取近期知识库文件，提取与当前 PRD 平台相关的高频问题，注入到编码 prompt 中。

**目的：** 让 AI 在编码时知道这个平台之前哪些地方容易翻车，避免重蹈覆辙。

**执行逻辑：**

```yaml
1. 确定知识库路径: {workspace}/knowledge/
2. 读取最近 N 份知识库文件（按文件名倒序取最近的）:
   - knowledge/prd-quality-YYYY-MM.md（最近 3 个月的质量报告）
   - knowledge/monthly-YYYY-MM.md（最近 3 个月失败复盘月报）
   - knowledge/weekly-YYYY-*.md（最近 4 周的周报）
3. 过滤出当前 PRD 所在平台相关的内容
   例：PRD 平台 = "天策平台" → 只提取包含 "天策" 的复盘条目
4. 按问题类型聚合统计频次
5. 生成约束提示语字符串
6. 缓存为变量 HISTORICAL_CONTEXT 供 Step 6.5 编码时注入
```

**找不到知识库文件（目录为空或不存在）→ 按 TECH_STACK 选择默认约束集：**

**前端/全栈项目默认约束：**
```
== 📋 基础编码约束（前端·兜底规则）==
1. 修改 Element UI 等第三方组件样式时，必须用父级 class 包裹（less 嵌套），禁止全局选择器
2. 编码后需验证 diff 有效性（additions + deletions > 0）
3. JavaScript 模板字面量（反引号字符串）必须成对匹配，不得混用 `'` 或 `"` 结尾
```

**纯后端项目默认约束：**
```
== 📋 基础编码约束（后端·兜底规则）==
1. 所有 SQL 必须使用 MyBatis LambdaQueryWrapper 或参数化，禁止字符串拼接
2. 远程调用（HTTP/JSF）必须处理超时和异常，禁止裸调用
3. 新增字段必须设置默认值或空安全处理，禁止 nullable 遗漏
4. 新增接口必须记录日志（入参 + 出参）
5. 不允许 Controller 直接调用 Mapper，确保分层调用
6. DTO/VO 分离，对外暴露的接口使用独立 DTO，禁止直接用 Entity 做入参
7. 新增/修改的 API 必须标注 @Valid 参数校验
```

**约束提示语生成示例：**

```
如果聚合后发现高频问题，生成如下格式注入 prompt：

== 📋 历史复盘参考（近3个月）==
该平台（天策平台）曾出现以下高频问题，本次编码请特别注意规避：

1. 【PRD遗漏边界条件】×3 — 未处理超时/空数据/并发场景
2. 【分页遗漏】×2 — 列表接口未添加翻页参数
3. 【字段遗漏】×2 — 后端新增字段但前端未展示

针对性检查项：
✅ 所有列表接口确认分页参数（pageNo/pageSize）
✅ 非必填字段的空状态处理（null/undefined 兜底）
✅ 对照 PRD 字段列表逐项检查是否有遗漏
✅ 涉及接口联调时确认异常返回的处理

如果聚合后问题较少或不存在高频问题，生成简版提示：

== 📋 历史复盘参考 ==
该平台（天策平台）近期无高频问题，但仍请注意：
- 先 GET 再修改，不要盲写
- 不要改动 PRD 范围外的文件
```

**脚本支持：**

```python
# {workspace}/skills/prd-auto-coding/scripts/knowledge_reader.py
# 用法：python3 knowledge_reader.py --platform "天策平台" --knowledge-dir {workspace}/knowledge/
# 输出 stdout: 约束提示语字符串（空字符串表示无相关内容）
```

---

**6.3 确定基线分支 / 复用已有分支（重要！）**

按以下优先级确定本次编码应该基于哪个分支：

| 优先级 | 来源 | 示例 |
|--------|------|------|
| 1（最高） | **PRD 标题末尾 `@分支名`** | `【天策平台】补充修改 @feat/tongleixingcang-duibi` |
|   | > ⚠️ @分支匹配策略：去掉@后做**模糊匹配**。精确匹配 > 忽略大小写 > 前缀归一（feat/feature互转）> 包含匹配。先获取全部分支列表（per_page=100，若返≥100条遍历多页），按匹配度排序取最佳。详情见下方"@分支模糊匹配说明"。 | |
| 2 | **PRD 内容自然语言** | PRD 中有"这是对 feat/xxx 的补充修改"等语义 |
| 3 | **PRD 标题末尾 `[分支名]`** | `【天策平台】同类型仓对比 [uat]` |
| 4 | **映射表「基础分支」字段** | 多维表里每个平台配的基础分支 |
| 5（兜底） | **个人配置「默认基础分支」** | 默认 master |

**处理逻辑：**

```
如果命中优先级 1 或 2：
  → 已有分支模式
  → 检查该分支是否在 coding 仓库存在
  → 存在：直接复用（不创建新分支，跳创建分支步骤）
  → 不存在：降级为兜底（按优先级 4/5 处理）

如果命中优先级 3（分支名如 uat/pre）：
  → 环境分支模式，不是已有开发分支
  → 从该环境分支拉新分支（正常创建）

如果命中优先级 4/5：
  → 新需求，正常从基础分支拉新分支
```

**正则：**
- 标题 `@分支名`：`@([a-zA-Z0-9_\/\.-]+)$`
- 标题 `[分支名]`：`\[([a-zA-Z0-9_\/-]+)\]$`
- 内容自然语言：`这是对\s*(feat\|fix\|hotfix)\/[a-zA-Z0-9_\/\.-]+\s*的补充修改`

> **@分支模糊匹配说明**
>
> 从标题提取 `@分支名`（去掉 @ 后为 `expected`），对仓库全部分支列表做模糊匹配：
>
> 1. **获取全部分支（⚠️ 注意分页！）**
>    - `coding_helper.list_branches()` 默认只返回 **20 条**，如果仓库分支超过 20 条（很多仓库上百条），后面的分支会被漏掉！
>    - **必须**直接用 Coding API 调 `GET /api/v4/projects/{path}/repository/branches?per_page=100`
>    - 如果返回结果数量 ≥ 100，继续翻页（page=2, page=3...），直到该页返回不足 100 条
>    - 将所有页的分支名合并到一个列表中做匹配
> 2. 匹配优先级（从高到低）：
>    - **精确匹配**：`expected == 分支名`
>    - **忽略大小写**：`expected.lower() == 分支名.lower()`
>    - **前缀归一**：尝试 `feat/` → `feature/`、`feature/` → `feat/` 等互相转换后匹配
>    - **包含匹配**：`expected` 被分支名包含，或分支名被 `expected` 包含，且含 `agent`/`config` 等关键词
> 3. 同分时：`feature/` 优先于 `feat/`，首字母大写优先于全小写
> 4. 均未匹配 → 新建分支

**6.4 创建分支（仅新需求 + 环境分支模式需要）**

条件：6.3 命中优先级 3/4/5，或命中 1/2 但分支在仓库中不存在

```bash
python3 {workspace}/skills/prd-auto-coding/scripts/coding_helper.py create-branch <repo-path> <branch> <base-branch>
```

- **分支命名：** `feat/{PRD描述简短拼音/英文}`
- **基础分支：** 按 6.3 优先级确定
- **仓库：** 映射表匹配结果（如 `lnp-sys/lnp-portal-front`，用于 Coding API 调用）
- **完整 git URL：** 通过 Coding API 获取完整的 git clone 地址备用
  ```bash
  export CODING_TOKEN=<从个人配置读取>
  # 获取 http_url_to_repo（如 https://coding.jd.com/lnp-sys/lnp-portal-front.git）
  python3 -c "
  import json, urllib.request
  token = '${CODING_TOKEN}'
  proj_path = urllib.parse.quote('<repo-path>', safe='')
  req = urllib.request.Request(f'https://coding.jd.com/api/v4/projects/{proj_path}',
    headers={'Authorization': f'Bearer {token}'})
  data = json.loads(urllib.request.urlopen(req).read())
  print(data['http_url_to_repo'])
  "
  ```
  > SSH clone 地址也可用：`git@coding.jd.com:<repo-path>.git`

> 注：若 6.3 命中优先级 1/2 且分支已存在 → 跳过创建步骤，直接进入 6.5 修改代码

**6.5 自动编码（JoyCode CLI 优先 → 传统模式兜底）**

采用**双通道编码策略**，按 TECH_STACK 分流选择 JoyCode 模式。

### 策略概览

```
第0步：检查 JoyCode CLI 是否安装
  ├─ 已安装 → 进入第1步
  └─ 未安装 → 向用户展示安装指引，等待安装

第1步：按 TECH_STACK 分流确定 JoyCode 模式
  ├─ TECH_STACK 含 vue/react/html/css → 前端/全栈模式（JoyCode 多模态）
  ├─ TECH_STACK = java/spring/pure-backend/未知 → 纯后端模式（JoyCode 代码模式）
  └─ 调用 joycode-auto-push → 成功 ✅ → 跳到 6.6
                              └─ 失败 → ⬇

第2步：回退到传统逐文件处理（coding_helper.py）
  └─ 按 TECH_STACK 使用不同的编码 prompt
```

### 第0步：检查 JoyCode CLI 可用性

```yaml
action: exec
command: command -v joycode-cli 2>/dev/null && joycode-cli exec --help >/dev/null 2>&1 && echo "JOYCODE_READY" || echo "JOYCODE_NOT_FOUND"
```

| 结果 | 处理 |
|------|------|
| `JOYCODE_READY` | 继续第1步 |
| `JOYCODE_NOT_FOUND` | 如手动触发，通知用户说"帮我装 JoyCode"；cron 静默回退到第2步 |

### 第1步：JoyCode CLI 全自动编码

**第1a步 — 确定 JoyCode 模式（按 TECH_STACK 分流）：**

| TECH_STACK 值 | 模式 | 说明 |
|--------------|------|------|
| 含 `vue` / `react` / `html` / `css` | `multi-modal` | 前端/全栈模式，含设计稿 + UI 信息 |
| 其他（`java` / `spring` / 空/未知） | `code-only` | 纯后端模式，不含 UI 信息，喂入开发方案 |

**第1b步 — 准备 JoyCode 输入文件（按模式差异化）：**

```bash
# 前端/全栈模式（现有逻辑，不动）
# 包含：PRD内容 + 技术约束 + 设计稿Relay信息 + UI原型
# 与原有逻辑一致：包含映射表技术栈约束 + PRD内容 + Relay设计稿缓存（如有）

# 纯后端模式（新增）
# 包含：PRD内容 + 开发方案（含接口文档） + 技术约束（Java规范） + 历史复盘约束
# 不包含：Relay设计稿、UI截图、页面布局描述
cat > /tmp/prd-{pageId}-backend.md << 'JOYCODE_INPUT'
{PRD内容}

## 开发方案
{Step 5.5 生成的开发方案全文}

## 技术约束
- 项目技术栈：{TECH_STACK}（Java / Spring Boot / MyBatis 等）
- 遵循 references/java-coding-rules.md 中的规范
- 严禁下划线命名，一律使用驼峰格式
- DTO/VO 分离，Controller 不写业务逻辑
- 所有 SQL 必须使用 MyBatis LambdaQueryWrapper 或参数化，禁止字符串拼接
- 远程调用必须处理超时和异常
- 新增字段必须设置默认值或空安全处理
- 新增接口必须记录日志（入参 + 出参）

{历史复盘约束 — 如果 HISTORICAL_CONTEXT 非空，直接追加此处}
JOYCODE_INPUT
```

**第1c步 — 调用 JoyCode CLI：**

```bash
# 通用调用，模式由输入文件内容决定
# 基于 TECH_STACK 选择模型
# TECH_STACK 含 vue/react/html/css → 前端多模态模型
# 其他（java/spring等）→ 后端代码模型
MODEL="Claude-Opus-4.7"  # 前端/全栈默认
if echo "{TECH_STACK}" | grep -qiE "java|spring|mybatis|backend"; then
  MODEL="Kimi-K2.6"  # 后端代码生成推荐
fi

# 直接调用 joycode-cli exec，传入输入文件
cat /tmp/prd-{pageId}.md | joycode-cli exec -m "$MODEL" -- - 2>&1

# 退出码 0 → 成功，跳到 6.6
# 非 0 → 回退到传统逐文件模式（第2步）
```

**JoyCode CLI 使用的模型策略：**

| 模式 | 默认模型 | 后备模型 | 说明 |
|------|---------|---------|------|
| 前端/全栈（multi-modal） | Claude-Opus-4.7 | Kimi-K2.6 | 多模态强，前端推荐 |
| 纯后端（code-only） | Kimi-K2.6 | Claude-Opus-4.7 | Java 代码生成稳定，结构化输出 |

joycode-cli 通过 -m 参数指定模型，当前默认 ~/.joycode/config.toml 为 Claude-Opus-4.7。
编码时会根据 TECH_STACK 自动选择合适的模型参数。

**注意：** JoyCode CLI 是本地安装的 CLI 工具，当前已在 macOS 上 `joycode login` 完成认证。登录态持久化在 `~/.joycode/` 中，对所有子 agent 和 cron 任务可共享访问。

### 第2步：传统逐文件处理（兜底）

当 JoyCode CLI 不可用或失败时，退回到传统的逐文件模式。

**按 TECH_STACK 选择编码 prompt 模板：**

对 PRD 改动矩阵中的每个文件：

```bash
# Step 1: get-file 获取原文件（确认内容，不能盲写）
python3 coding_helper.py get-file <repo-path> <file-path> <branch>

# Step 2: 分析内容 + PRD 描述 + 历史复盘约束 → 生成修改后的内容
#   注：编码 prompt 根据 TECH_STACK 按以下规则选择

#     TECH_STACK 含 vue/react/html/css → 前端 prompt（包含：模板字面量、less嵌套、Element UI 等约束）
#     TECH_STACK = java/spring/其他 → 后端 prompt（包含：Java命名规范、参数化SQL、异常处理、DTO/VO分离等约束）

# Step 3: 本地写入临时文件
# Step 4: auto-push 自动推送（含重试 + 冲突恢复）
# ⚠️ commit-msg 必须用中文，格式示例：feat: 仓库管理新增温层多选功能
python3 coding_helper.py auto-push <repo-path> <file-path> <branch> "<commit-msg>" <tmpfile>
```

**auto-push 策略（不允许任何 git rebase 操作）：**

```yaml
1. 尝试 update-file（Coding API 原子修改）
   ├─ 成功 → 继续下一个文件。如果文件是 Java 源码（.java 结尾），在 auto-push 后立即执行增量编译检查
   └─ 失败（HTTP 409 冲突 / 网络错误）→ ⬇

2. ❌ 禁止 git rebase / pull / fetch / merge / force-push
   直接记录冲突复盘：
   - 跳过该文件的修改（不影响 PRD 其他文件）
   - 记录冲突文件路径到失败复盘
   - 通知用户「{分支名} 上文件 {文件路径} 推送冲突，需人工处理」

3. 继续处理 PRD 的下一个文件
```

> 📌 **增量编译检查说明：** Java 文件 auto-push 成功后，立即在仓库根目录执行：
> ```bash
> mvn compile -pl {改动模块} -am -q -DskipTests 2>&1 | tail -20
> ```
> 编译失败 → 记录错误信息，继续处理其他文件（不阻塞），全量编译时统一处理。
> 编译成功 → 静默通过。

**第2步编码 prompt 结构（按 TECH_STACK 选择约束集）：**

```
[系统角色]
你是一个资深前端/后端工程师，根据 PRD 需求修改指定文件。

[当前文件]
文件路径：{file_path}
原始内容：{get_file 返回的原始内容}

[PRD 需求]
{Step 6.1 读取的 PRD 内容}

[约束条件]
- 只修改 PRD 范围内的功能，不要改动无关代码
- 技术栈：{映射表「技术栈」}

{按 TECH_STACK 选择以下某组约束：}

{如果 TECH_STACK 含 vue/react/html/css — 前端约束：}
- 修改 Element UI 等第三方组件样式时，必须用父级 class 包裹（less 嵌套），禁止全局选择器
- 编码后需验证 diff 有效性（additions + deletions > 0）
- JavaScript 模板字面量（反引号字符串）必须成对匹配，不得混用 `'` 或 `"` 结尾
- 样式文件必须使用 {TECH_STACK} 语法，禁止混用其他预处理器语法

{如果 TECH_STACK = java/spring/其他 — 后端约束：}
- 所有 SQL 必须使用 MyBatis LambdaQueryWrapper 或参数化，禁止字符串拼接
- 远程调用（HTTP/JSF）必须处理超时和异常，禁止裸调用
- 新增字段必须设置默认值或空安全处理，禁止 nullable 遗漏
- 新增接口必须记录日志（入参 + 出参）
- 不允许 Controller 直接调用 Mapper，确保分层调用
- DTO/VO 分离，对外暴露的接口使用独立 DTO，禁止直接用 Entity 做入参
- 新增/修改的 API 必须标注 @Valid 参数校验，DTO 字段标注 @NotNull/@Size/@Min 等注解

{历史复盘约束 — 如果 HISTORICAL_CONTEXT 非空，直接追加此处}

[输出要求]
输出完整的文件内容（仅代码，不要额外解释）
```

**6.5.5 — 增量编译检查**

在 auto-push 成功提交代码后，针对每个 Java 源文件立即执行增量编译检查，提前暴露编译问题。

**触发条件：** 推送的文件扩展名为 `.java`，且仓库根目录存在 `pom.xml`。

**执行方式：**

```bash
# 找到包含 pom.xml 的父目录
BASE_DIR=$(dirname $(find /tmp -type d -name ".git" -exec dirname {} \; 2>/dev/null | head -1))

# 如果仓库是多模块项目，先确定改动文件所属的模块路径
# mvn compile -pl {模块相对路径} -am 只编译依赖树中受影响的模块
if [ -f "$BASE_DIR/pom.xml" ]; then
  cd "$BASE_DIR"
  mvn compile -pl {改动模块相对路径} -am -q -DskipTests 2>&1 | tail -20
fi
```

**结果处理：**

| 结果 | 处理 |
|------|------|
| 编译通过 | 静默通过，不输出 |
| 编译失败 | 记录错误摘要，附加到当前 PRD 的处理记录中，全量编译时一并修复 |
| Maven 未安装或无 pom.xml | 静默跳过（无 Maven 项目） |

> **注意：** 增量编译不影响 auto-push 的执行流程（不阻塞后续文件处理）。
> 编译问题会在全量编译（Step 6.6）时统一修复。

**6.6 参考编码规范**
- 技术栈：映射表 config 字段 `技术栈`
- 编码约束：PRD 文档中的「技术约束」段落
- **不要改动非 PRD 范围内的文件**

---

### Step 6.7 — 自动化测试

根据项目技术栈和已安装的技能，执行对应的自动化测试。

**6.7.0 — 技术栈分流：**

| TECH_STACK | 测试类型 | 前提条件 |
|-----------|---------|---------|
| 含 vue/react/html/css | Playwright 前端测试 | test-automation skill 已安装 |
| java/spring/其他 | Maven 单元测试 | 仓库存在 pom.xml，个人配置 skip_tests != true |

---

### 前端测试（Playwright）

前提条件（任一不符合则跳过）：
1. `test-automation` skill 已安装在 `{workspace}/skills/test-automation/` 目录
2. 当前 PRD 涉及前端页面变更（新增/修改表头、页面文本等可见元素）
3. repo 已完成 git clone（有本地副本）

**6.7.a — 获取正确的 git clone URL（⚠️ 必须用 API 获取，严禁手拼）**

```bash
export CODING_TOKEN=$(grep 'token:' {workspace}/memory/personal-config.md | awk '{print $2}')
python3 -c "
import json, urllib.parse, urllib.request
import os
proj_path = urllib.parse.quote('<repo-path>', safe='')
req = urllib.request.Request(f'https://coding.jd.com/api/v4/projects/{proj_path}',
  headers={'Authorization': f'Bearer {os.environ["CODING_TOKEN"]}'})
data = json.load(urllib.request.urlopen(req).read())
# 输出 SSH git URL（优先级最高，因为 SSH 不需要 token 认证）
ssh_url = data['ssh_url_to_repo']
print(f'SSH_URL:{ssh_url}')
# 同时输出正确的 HTTP URL 供参考
http_url = data['http_url_to_repo']
print(f'HTTP_URL:{http_url}')
"
# 输出示例：
#   SSH_URL:git@coding.jd.com:lnp-sys/lnp-portal-front.git
#   HTTP_URL:https://coding.jd.com/lnp-sys/lnp-portal-front.git
```

> ⚠️ **不要**自己拼 URL！`http_url_to_repo` 是 `https://coding.jd.com/{repo-path}.git`（没有 `/p/` 前缀）。
> ❌ 错误的拼法：`https://coding.jd.com/p/lnp-sys/...`（会 404）
> ❌ 也不要用 HTTPS+token 做 git 操作（Token 对 git over HTTPS 认证可能失败）

**6.7.b — 同步代码到本地（使用 SSH，默认已有 SSH Key）**

``bash
CODE_DIR="{workspace}/repos/{平台名}"
if [ -d "$CODE_DIR/.git" ]; then
  cd "$CODE_DIR"
  # �⚠️ 检查并修正 remote URL（必须用 SSH，不能用 HTTPS+token）
  CURRENT_URL=$(git remote get-url origin)
  EXPECTED_SSH="git@coding.jd.com:<repo-path>.git"
  if [[ "$CURRENT_URL" != "$EXPECTED_SSH" ]]; then
    git remote set-url origin "$EXPECTED_SSH"
  fi
  # �⚠️ 禁止 git fetch / pull / rebase！分支代码已在编码步骤通过 API push 完成
else
  # 首次 clone 用 SSH URL（不需要 token 认证）
  git clone git@coding.jd.com:<repo-path>.git "$CODE_DIR"
fi
cd "$CODE_DIR" && git checkout {branch}
# �⚠️ 禁止 git pull / fetch！分支代码已在编码步骤通过 API push 完成
```

> **为什么要用 SSH 而不是 HTTPS+token？** 该 CODING_TOKEN 仅对 Coding Open API 有效，git over HTTPS 认证会失败。SSH Key 已验证可正常访问。

**6.7.c — 运行 Playwright 测试**

``bash
node {workspace}/skills/test-automation/scripts/run-pipeline-test.js   --config '{{"url":"http://127.0.0.1:{DEV_PORT}","textChecks":[...动态生成...]}}'   --output /tmp/test-result-{PRD_pageId}.json   --screenshot /tmp/test-shot-{PRD_pageId}.png   --timeout 30000
```

测试结果会生成 JSON 报告，后续步骤（通知）可引用。
若测试完全崩溃（dev server 启动失败等），静默忽略。

**⚠️⚠️ 关键：投递 cron 测试任务时，payload 指令必须包含以下收尾步骤（必须真正执行，不能只是 echo 占位）**

```
### 11. 生成 HTML 测试报告
node \${WORKSPACE_BASE:-/root/.joyclaw/workspace}/skills/test-automation/scripts/generate-report.js   --input /tmp/test-result-{PRD_pageId}.json   --title "PRD自动化测试报告：{PRD标题}"   --output /tmp/test-report-{PRD_pageId}.html

### 12. 上传报告到 PRD 评论区
用 file_upload 工具上传 /tmp/test-report-{PRD_pageId}.html 到 JD Cloud，拿到分享 URL。
然后调用 joyme_joyspace.publish_comment：
  page_id = {PRD_pageId}
  content = markdown 格式，包含测试结果摘要（通过数/失败数/总计）+ HTML 报告链接
  格式示例：
  【PRD自动化测试结果】
  状态：✅ 全部通过（或 ❌ 失败 X/Y）
  通过：X | 失败：Y | 总计：Z
  报告：[点击查看](报告分享URL)

### 13. 发送京ME通知
用 joyme_joychat.send_personal_message 发送给 zhangyun256
内容模板：
【PRD自动化测试完成】
PRD：{PRD标题}
结果：✅ 全部通过（或 ❌ 失败 X/Y）
报告已上传到 PRD 文档评论区
```

> **必须执行步骤：** #11（生成报告）、#12（上传评论区）、#13（京ME通知）三步缺一不可。
> 即便测试全部失败也要执行这三步。
> 通知中的通过/失败数从 `/tmp/test-result-{PRD_pageId}.json` 的 `passed` / `failed` / `total` 字段读取。

---

### 后端单元测试（Maven test）

在编译通过后自动执行 Maven 单元测试，验证后端逻辑正确性。

**前提条件：**
1. 仓库根目录存在 `pom.xml`（Maven 项目）
2. 个人配置中 `skip_tests` 不为 `true`
3. `mvn clean compile` 已通过（全量编译验证）

**6.7.d — 运行单元测试：**

```bash
CODE_DIR="{workspace}/repos/{平台名}"
cd "$CODE_DIR"

# 执行 mvn test（静默模式，只输出失败用例和摘要）
mvn test -q 2>&1

# 退出码 0 → 全部通过
# 退出码 1 → 存在失败用例
```

**6.7.e — 测试结果处理：**

| 退出码 | 处理 |
|--------|------|
| 0（全部通过） | 静默通过，不做额外动作 |
| 1（有失败用例） | 在 PRD 评论区写入失败复盘，**不阻塞流程** |
| 非0且非1（如 Maven 环境问题） | 静默跳过，在编译验证注释中记录 |

**单元测试复盘模板：**

```markdown
## 🤖 失败复盘

- **问题编号：** {自动递增}
- **发生步骤：** Step 6.7（后端单元测试）
- **问题类型：** 单元测试未通过
- **错误描述：** mvn test 执行后有 {失败数} 个测试用例未通过
- **失败用例：**
  {逐条列出失败用例的类名和方法名}
- **根因：** {AI 分析的可能原因}
- **修复方案：** {具体修复方法}
```

> **关键原则：** 后端单元测试失败**不阻塞**编码流程的继续执行。
> 编译验证（保证代码可构建）是硬性要求，单元测试（验证逻辑正确性）是可选的反馈环节。

---

### Step 7 — 创建 MR（可选）

```yaml
condition: 个人配置 auto_mr = 是
action: 使用 Coding Open API 创建 Merge Request
  source_branch: <开发分支>
  target_branch: <mr_target_branch>  # 从个人配置读取
  title: "【{平台}】{PRD描述}"
  condition: auto_merge = 是 → 自动合并
```

---

### Step 8 — 更新映射表

**8.1 更新模块-文件路径映射表（工作表2）**

```yaml
action: joyme_joyspace
  action: aitable.createRecords
  page_id: <DOC_映射表>
  sheet_id: 2
```

记录本次改动的「模块」「文件路径」「来源PRD」。

**8.2 自动补录平台-代码库映射表（工作表1）**

在 Step 4.1 中检查过平台是否已在映射表中。如果当时不在且已自动补录，此步骤不做额外操作。
如果编码过程中发现该平台的仓库地址仍然为空（自动补录时未写入仓库地址），追加京ME通知：

```
【映射表补充提醒】

已完成编码，但平台「{平台名}」的映射表记录缺少仓库地址。
请更新「PRD产品-代码仓库映射表」-「平台-代码库」表，补充「仓库地址(API路径)」字段。
```

---

### Step 9 — 移动 PRD 到「研发完成」

```yaml
condition: 仅 2A（新增 PRD）执行此步骤
action: joyme_joyspace
  action: joyspace.move_to
  page_ids: [<PRD pageId>]
  folder_ids: [<FOLDER_研发完成>]
  team_id: <TEAM_ID>
  biz_type: 4
```

> 注：2B（已处理 PRD 的更新）不需要移动文档，仍留在原目录。

---

### Step 10 — 更新已处理记录

```yaml
action: write
file: \${WORKSPACE_BASE:-/root/.joyclaw/workspace}/memory/prd-auto-coding-records.md
content: YAML 格式，追加本次处理记录
```

---

### Step 11 — 京ME通知（双发）

**通知给：** 当前用户（你）+ PRD 创建者（产品）

> ⚠️ **关键：** PRD_CREATOR_ERP 从 Step 2 扫描结果的 `author.username` 字段获取。
> `joyspace.list_doc_by_page` 返回的每个 page 对象包含 `author.username`（ERP 账号），
> 用此字段作为产品通知的 pin。
> 
> **如果 author.username 为空：**
> 1. 尝试从 PRD 文档内容中查找创建者信息（get_normal_markdown_content）
> 2. 还为空 → 只发给当前用户
> 3. 不要跳过通知步骤

**2A（新增 PRD）：**
```yaml
# 发给当前用户（你，开发者）
action: joyme_joychat
  action: send_personal_message
  pin: <CURRENT_USER_ERP>
  content: "✅ 已处理新需求：【{PRD标题}】\n分支：{branch}\n"
```

```yaml
# 发给 PRD 创建者（产品），告知分支信息
action: joyme_joychat
  action: send_personal_message
  pin: <PRD_CREATOR_ERP>  # 从 PRD 文档元信息中获取 createdByErp
  content: "✅ 【{PRD标题}】已完成研发\n
开发分支：{branch}\n
如需对本次需求做补充修改，请新建 PRD 文档，标题末尾添加 @{branch}\n
例如：【天策平台】补充修改 @{branch}\n
我会自动在原分支上继续编码。"
```

> 注：PRD_CREATOR_ERP 从 Step 2 扫描结果中取 `author.username` 字段（每个 page 对象包含此字段）。
> 如果获取失败（字段为空），尝试 get_normal_markdown_content 补充获取，仍为空则只发给当前用户。

**2B（已处理 PRD 更新）：**
```yaml
action: joyme_joychat
  action: send_personal_message
  pin: <CURRENT_USER_ERP>
  content: "🔄 PRD 已更新：【{PRD标题}】\n已在原有分支 {branch} 上提交了修改\n变动记录：{改动简述}"
```

**如果 Step 3.5 检测到 Relay 链接但 cookie 未配置或过期：**

```yaml
# cookie 未配置：
action: joyme_joychat
  action: send_personal_message
  pin: <CURRENT_USER_ERP>
  content: <Relay Cookie 未配置提醒模板>
```

```yaml
# cookie 过期（API 401/403）：
action: joyme_joychat
  action: send_personal_message
  pin: <CURRENT_USER_ERP>
  content: <Relay Cookie 过期提醒模板>
```

> **注意：** 此通知在 Step 3.5 阶段即可发送，不等待编码流程结束。
> **静默规则：** cron 触发的扫描中，Relay 解析失败（如网络超时、格式异常）不发通知，避免刷屏。

---

### Step 12 — 错误自动复盘（异常拦截 + 复盘评论）

### 触发时机

**任何中间步骤发生非预期失败时（编码失败、推送冲突、测试超时等），**
**自动在 PRD 评论区写入复盘评论。用户不需要手动写复盘。**

> **不要**把复盘当成 Step 11 通知的前置条件。
> 即使复盘写入失败，Step 11 通知仍需正常发送。
> 复盘是事后看板的补充信息，不应阻塞主流程。

### 写入方式

```yaml
action: joyme_joyspace
  action: publish_comment
  page_id: <PRD 文档 pageId>
  content: <按以下模板生成的 markdown 内容>
```

### 复盘标准模板

```markdown
## 🤖 失败复盘

- **问题编号：** {自动递增编号（参考 PRD 评论区已有复盘的数量）}
- **发生步骤：** Step 6.5（编码推送） / Step 6.7（自动化测试）/ Step 7（MR创建）
- **问题类型：** {自动判定}
  - 错误的文件修改 — 改错了文件路径
  - 编码不符合预期 — 语法/功能错误
  - 推送冲突 — HTTP 409 分支冲突
  - 测试超时 — 测试任务因超时未完成
  - Token 过期 — CODING_TOKEN 401
  - 映射缺失 — 平台/模块未在映射表注册
  - 其他
- **错误描述：** {具体发生了什么，200 字内}
- **根因：** {AI 分析的可能原因，100 字内}
- **修复方案：** {如何修复，100 字内}
```

### 自动增量的逻辑

```yaml
1. 读取 PRD 文档的现有评论（通过 get_normal_markdown_content 获取全文）
2. 正则匹配 `## 🤖 失败复盘` 的评论数量
3. 编号 = 已存在复盘数 + 1
4. 如果同一个 PRD 被多次扫描（2B 更新需求），每次失败都追加新的复盘评论
```

### 关键规则

1. **只写机器能自动判断的复盘** — 如错误类型不明确，写"未知错误，需人工查看日志"
2. **不要机器人复读** — 每个复盘突出不同的根因，不要完全相同的文案
3. **不能阻塞主流程** — 复盘写入失败不影响 Step 11 通知发送
4. **只在异常时写入** — 正常结束的 PRD 不写复盘

---

### Step 13 — 编码评分（手动触发）

当用户说「给 XX PRD 打一下分」「评一下 XX 需求的代码」时触发。**对比初版代码与最终版本的逻辑差异**，在 PRD 评论区写下评分和分析。

### 13.1 评分标准

评分以**业务需求理解**为核心，占比 80%；代码质量占比 20%。

| 分数段 | 规则 |
|--------|------|
| **1-3 分** | 需求理解跑偏，初版代码与业务要求差距较大，基本不可用 |
| **4-6 分** | 需求理解部分偏差，有偏离但大致方向还在 |
| **7-10 分** | 需求理解基本准确，初版与最终业务要求几乎一致，改动很少 |

### 13.1.5 评分原因中的需求质量归因

评分时**必须分析需求本身的描述质量对编码偏差的影响**，并在评分评论中体现。

如果初版代码跑偏的部分原因是需求本身描述不充分（如缺少边界条件、未说明集成方式、没有交代业务"潜规则"等），需在评分理由中明确说明。

**分类方式：**

| 需求问题类型 | 示例 | 评分影响 |
|-------------|------|---------|
| 需求缺失关键上下文 | PRD 只说"加一个表"，但没说是嵌入已有流程还是独立管理 | 减分权重降低（非开发者全责） |
| 需求缺少边界条件 | 没说并发/权限/异常场景怎么处理 | 减分权重降低 |
| 需求描述有歧义 | 一句话可拆解出多种实现方式 | 减分权重降低 |
| 需求未说明关联系统 | 涉及外部系统但 PRD 只字未提 | 减分权重降低 |
| 需求本身完整清晰 | 字段、规则、流程、边界都写了 | 偏差全部归因于开发者 |

**评分评论中必须增加一行：**
```
**需求质量归因：** （如）PRD 原文仅用一句话描述表格需求，未说明需嵌入已有 ProjectPlanController 接口，也未交代多人协同场景。初版代码理解偏差部分源于需求本身描述不充分。
```

### 13.2 前置条件

- 用户明确告知 PRD（口述标题或发链接）
- 该 PRD 必须是已通过本技能自动编码完成的需求（`prd-auto-coding-records.md` 中有记录）
- 开发分支为技能创建的同一条分支（用户后续修改也在该分支上提交）

### 13.3 执行流程

**① 查记录，找分支**

```yaml
# 从已处理记录中查找 PRD 的 pageId 和 branch 名
action: read
file: /root/.joyclaw/workspace/memory/prd-auto-coding-records.md
# 匹配 title 或 id 找到对应记录
# 获取：pageId, branch, platform, title
```

**② 获取分支 commit 历史**

```bash
# 通过 Coding API 获取分支前 N 条 commit
git log origin/<branch> --oneline
# 识别出：
# - 初版 commit（本技能第一次编码提交）
# - refactor commit（如果用户要求后做的修改）
# - 最终修整 commit（用户自己推的最新修改）
```

**③ 对比分析**

对比初版 commit 与最终 commit 的差异，评估以下维度：

| 评估维度 | 分析方式 |
|----------|----------|
| 核心业务理解 | 初版对 PRD 需求的归结方式是否正确（独立模块 / 嵌入已有接口 / 复用逻辑） |
| 代码质量 | 初版代码的命名规范、分层合理性 |
| 架构集成 | 是否优先复用 Controller 已有接口，有没有考虑协同编辑等场景 |
| 最终改动量 | 从初版到最终版需要改多少个文件、增删多少行代码 |
| 可复用部分 | 初版代码中有多少可以直接保留，多少需要重写 |

**④ 写入评分评论**

```yaml
action: joyme_joyspace
  action: publish_comment
  page_id: <PRD pageId>
  content: |
    ## 🤖 编码评分

    **PRD：** {PRD标题}
    **开发分支：** {branch}
    **评分：{X}/10**

    ---

    ### 评分依据

    #### 评分规则
    评分以**业务需求理解**为核心，占比 80%；代码质量占比 20%。

    | 分数段 | 规则 |
    |--------|------|
    | 1-3 分 | 需求理解跑偏，初版代码与业务要求差距较大，基本不可用 |
    | 4-6 分 | 需求理解部分偏差，有偏离但大致方向还在 |
    | 7-10 分 | 需求理解基本准确，初版与业务要求几乎一致，改动很少 |

    #### 本次分析

    （对比初版 commit 与最终 commit 的差异分析）

    **需求质量归因：**（分析 PRD 原文的完整性，是否因需求描述不充分导致编码偏差）

    | 评估维度 | 评价 |
    |----------|------|
    | 核心业务理解 | ✅ / ❌ / ⏳ |
    | 代码质量 | ✅ / ❌ / ⏳ |
    | 架构集成 | ✅ / ❌ / ⏳ |
    | 最终改动量 | ✅ / ❌ / ⏳ |
    | 可用复用部分 | ✅ / ❌ / ⏳ |

    **结论：** {总结性描述}
```

**⑤ 记录到复盘数据**

```yaml
# 将评分记录追加到周报数据中，供周日复盘周汇总使用
action: exec
command: |
  SCORE_FILE="/root/.joyclaw/workspace/memory/prd-scores.json"
  SCORE_ENTRY='{
    "prd_id": "<pageId>",
    "prd_title": "<PRD标题>",
    "platform": "<平台>",
    "branch": "<branch>",
    "score": <X>,
    "date": "<YYYY-MM-DD>",
    "summary": "<简短的评分理由摘要>"
  }'
  # 如果文件不存在则创建，存在则追加
  if [ ! -f "$SCORE_FILE" ]; then
    echo "[$SCORE_ENTRY]" > "$SCORE_FILE"
  else
    # 读取现有内容，追加新条目
    python3 -c "
import json
with open('$SCORE_FILE', 'r') as f:
    data = json.load(f)
data.append(json.loads('$SCORE_ENTRY'))
with open('$SCORE_FILE', 'w') as f:
    json.dump(data, f, ensure_ascii=False, indent=2)
"
  fi
```

### 13.4 使用示例

```
用户：给【时效审批系统】投决流程-分拣-方案补充信息-增加-分流方案-固化表格 这个PRD打分
AI：好的，查询记录 → 找到分支 feature/diversion-scheme-table_0609
    → 对比初版 commit 477c3774 与最终 commit 46ca7c5
    → 分析差异 → 在 PRD 评论区写下评分 2/10
```

---

## Step 14 — PRD 质量评分（独立触发）

当用户说「给 PRD 打分」「评一下需求文档」「这个 PRD 质量怎么样」时触发。**注意与 Step 13 编码评分的区别：**
- **Step 13（编码评分）：** 编码完成后，对比初版代码与最终版的差异，评价**开发质量**
- **Step 14（PRD 质量评分）：** 读取 PRD 文档内容，评价**需求文档本身的质量**——AI 能否靠它一次正确编码

### 14.1 触发条件

- 用户手动说"给这个 PRD 打一下分"、"评一下需求质量"、"这个 PRD 写得怎么样"
- 用户发给了一个 PRD 链接并说"评一下"
- 用户说"给 **XX 需求**的 PRD 打分"（从已处理记录匹配标题或 pageId）

### 14.2 评分标准（10分制）

评分以"AI 能靠这份 PRD **一次正确编码、不需要返工**"为唯一核心目标。满分 10 分。

**核心原则：任何会导致开发者理解跑偏的缺陷都是严重扣分项。** 字段结构再清晰，如果"业务归属"或"需求上下文"缺失导致代码集成错位置，评分不能高于 5 分。

| 分数段 | 含义 | 典型表现 |
|--------|------|---------|
| **9-10 分** 优秀 | 读一遍就能写出准确代码，零返工 | 业务归属、字段结构、交互逻辑、边界条件全部说明到位 |
| **7-8 分** 良好 | 一次编码基本正确，仅次要细节需对齐 | 主要逻辑清楚，部分非核心字段/命名需推断 |
| **5-6 分** 及格 | 核心方向正确，但需要一次沟通确认才能定稿 | 需求核心清楚，但归属/边界/字段有遗漏 |
| **3-4 分** 较差 | 需要多次沟通才能写出正确代码 | 存在 1-2 个严重缺陷（归属不明 / 致命歧义 / 重要字段缺失） |
| **1-2 分** 很差 | 写出偏离的代码，必须返工重写 | 多个严重缺陷叠加，初版代码基本不可用 |

**一票否决原则：** 如果 PRD 存在以下任一问题，**总分不得超过 6 分**：
- 需求归属不明确（没说清楚嵌在哪个业务节点的哪个位置）
- 多人协同场景未说明（谁操作、数据是否共享、隔离策略）
- 致命歧义（"类似XX"类比与实际情况差异巨大，导致 AI 直接跑偏）
- 关键字段结构完全缺失（没有字段定义，全靠猜）

### 14.3 评分维度

| 维度 | 权重 | 评估点 | 扣分项示例 | 一票否决触发条件 |
|------|:----:|--------|-----------|:--------------:|
| **需求归属与范围** | 25% | 需求所属业务节点是否明确、集成位置是否清晰、是新功能还是修改已有功能 | 不说清楚是投决流程哪个节点的补充信息；没说清楚扩已有表还是新建表 | 归属不明确且无任何上下文说明 → 总分≤6 |
| **字段与数据结构** | 20% | 字段名、类型、含义、表名、DDL 是否给出；新表 vs 扩表是否明确 | 只说"加存量字段"没说是 int 还是 varchar；没给 DDL；字段名全靠编 | 关键字段完全缺失且无补充说明 → 总分≤6 |
| **业务逻辑与交互** | 20% | 触发时机、操作方式（手动/自动/推送）、前后置条件、使用场景是否清晰 | "粘贴上传"没说是手动输入还是批量粘贴；没说是单次提交还是可编辑 | — |
| **歧义与误导** | 20% | 是否存在容易偏离的类比、描述是否与实际情况一致、截图是否自洽 | "类似干支卡位"实际只需要一个 int 字段；截图标注区域与实际需求不一致 | 存在致命歧义且无更正说明 → 总分≤6 |
| **协同与边界** | 15% | 多人操作场景、数据隔离/共享、审批流程、权限控制是否说明 | 没说是每人填一份还是共用一份；多人同时编辑怎么办；数据源是单用户还是跨用户 | 多人协同场景完全缺失且必要 → 总分≤6 |

### 14.4 评分执行流程

**① 获取 PRD 内容**

```yaml
# 先拿基本信息
action: joyme_joyspace
  action: get_page_basic_info
  page_id: <pageId>

# 再拿 markdown 正文
action: joyme_joyspace
  action: joyspace.get_normal_markdown_content
  page_id: <pageId>
```

**② 逐维度评分 + 一票否决检查**

先检查是否触发一票否决条件。如果触发，直接锁定总分上限 ≤ 6 分，然后在对应维度扣分。

检查清单：

```
## 检查清单

### 需求归属与范围（/10）[权重 25%]
- 需求属于哪个业务节点/模块/页面？
- 是独立功能还是嵌入已有的组件/流程？
- 是新增、修改还是替换？
- 如果是流程图/审批流的一部分，具体在哪个环节触发？
- ...

### 字段与数据结构（/10）[权重 20%]
- 字段名是否明确（中英文均可）？
- 字段类型是否说明（int、varchar、decimal）？
- 是新表还是扩旧表？表名是否给出？
- DDL/表结构是否给出？
- 如果没给，是否有参考对象能唯一确定字段定义？
- ...

### 业务逻辑与交互（/10）[权重 20%]
- 触发时机和操作方式是否明确？
- 前置条件/后置条件是否说明？
- 用户如何操作（手动填写 / 上传 / 自动计算）？
- 异常场景是否提及？
- ...

### 歧义与误导（/10）[权重 20%]
- 是否有容易让人误解的表述？
- 是否有拿来主义类比（"类似XX"、"和XX一样"）但实际差异很大？
- 截图中的标注是否与实际需求自洽？
- 是否有两种不同的合理解读方式？
- ...

### 协同与边界（/10）[权重 15%]
- 多人同时使用时数据是否共享？
- 每人一份还是共用一份？
- 编辑后是否需要审批？
- 数据源是否跨用户？
- 权限控制（谁可读、谁可写）是否说明？
- ...
```

**③ 加权计算总分**

```
总分 = 归属 × 25% + 字段 × 20% + 逻辑 × 20% + 歧义 × 20% + 协同 × 15%
```

**⚠️ 一票否决：** 如果任一触发条件命中，总分取 `min(加权总分, 6.0)`。最终评分不可高于 6 分。

**④ 写评分评论到 PRD 文档**

```yaml
action: joyme_joyspace
  action: publish_comment
  page_id: <pageId>
  content: |
    ## 📋 PRD 质量评分

    **评分：{总分}/10**
    ${触发一票否决 ? "⚠️ 触发一票否决（具体原因）" : ""}

    ---

    ### 各维度得分

    | 维度 | 得分 | 说明 |
    |------|:----:|------|
    | 需求归属与范围 | {X}/10 | {说明} |
    | 字段与数据结构 | {X}/10 | {说明} |
    | 业务逻辑与交互 | {X}/10 | {说明} |
    | 歧义与误导 | {X}/10 | {说明} |
    | 协同与边界 | {X}/10 | {说明} |

    **加权总分：{总分}/10**

    ### 关键问题

    - **一票否决：** {如有} {具体触发原因}
    - **扣分点1：** {影响最大的扣分项}
    - **扣分点2：** {次要扣分项}
    - **扣分点3：** {更次要扣分项}

    ### 改进建议

    1. {建议1}
    2. {建议2}
    3. {建议3}

    ### 评估总结

    {一句话总结，例如：此 PRD 字段定义不错，但需求归属不明确导致 AI 初版代码跑偏，触发一票否决。补充业务归属节点和多人协同策略后可达 8 分以上}
```

### 14.5 使用示例

#### 示例1：字段缺失 + 歧义（存量线路需求）

```
用户：https://joyspace.jd.com/pages/fGvVpXuUwdbOvETyC6mU 这个PRD评一下
AI：→ 触发一票否决（"类似干支卡位"致命歧义）
→ 归属 6/10（归属投决流程卡位板块但没说在哪）
→ 字段 3/10（没给字段定义）
→ 逻辑 6/10（取数逻辑清楚但查询规则缺失）
→ 歧义 2/10（"类似干支卡位"导致完全跑偏）
→ 协同 5/10（没说多人场景但单人场景影响较小）
→ 加权：6×25% + 3×20% + 6×20% + 2×20% + 5×15% = 4.45
→ 一票否决总分 ≤ 6，实际 → 4.4/10
```

#### 示例2：归属不明 + 协同缺失（分流方案表格需求）

```
用户：https://joyspace.jd.com/pages/KVeqM0NR61chnGur1xTS 这个PRD评一下
AI：→ 触发一票否决（归属不明 + 协同缺失双重触发）
→ 归属 4/10（没说投决流程哪个节点的补充信息）
→ 字段 9/10（表格结构完美）
→ 逻辑 5/10（"粘贴上传"有歧义）
→ 歧义 5/10（归属不明导致易集成错位置）
→ 协同 2/10（完全没提多人场景）
→ 加权：4×25% + 9×20% + 5×20% + 5×20% + 2×15% = 4.8
→ 一票否决总分 ≤ 6，实际 → 4.8/10
```

---

## 安装与首次启动

### 自动化安装（推荐）

技能在首次被触发时会自动执行 **Step 0 — 安装检测**，自动搭建所需环境和定时任务。

**触发方式：**
- 首次手动说「扫描PRD」「自动研发」「帮我按PRD开发」
- 或者说「配置一下」「初始化」「setup」
- cron 定时触发也会触发安装检测（但无修正配置的操作空间）

### 手动安装（如自动化安装失败/用户偏好手动）

```yaml
# 1. 创建 JoySpace 知识库
团队知识库名称: "PRD自动研发空间{您的ERP}"
个人文件夹: 您的 ERP（如 zhangyun256）
子文件夹: "研发中"、"研发完成"
个人配置: "我的个人配置"（markdown 文档）
映射表: "PRD产品-代码仓库映射表"（多维表，含 2 个工作表）

# 2. 配置定时任务
参考下面的"定时任务配置参考"
```

### 定时任务配置参考

技能 **不自带 cron 任务**（避免误配置），但 Step 0 安装检测会自动创建。

如需手动创建，参考以下配置：

- **名称：** 【您的ERP】PRD自动编码监控
- **频率：** 每 30 分钟（建议，可按需调整）
- **sessionTarget：** isolated
- **payload:** 包含从 "Step 1 — 读已处理记录" 到 "Step 12 — 错误自动复盘" 的所有步骤描述

技能仅在用户主动说「扫描PRD」「自动研发」时运行，**不内置定时任务**。

如需定时自动扫描，用户自行添加 cron job，参考配置：

- **名称：** PRD自动编码监控
- **频率：** 按需设定（建议每 30~60 分钟）
- **sessionTarget：** isolated
- **payload agentTurn message：** 即本文全部 Step 的执行指令

---

## 🚨 安全红线（必须遵守）

### 1. 🚫 禁止任何 git rebase / 变基操作

**任何情况下都不允许执行 git rebase、git merge、git pull（含 git pull --rebase）、git fetch 或 git push --force / --force-with-lease。**

📌 **血的教训：** 上次 `git pull --rebase` 导致开发分支和 uat 分支历史意外合并，差点影响生产。

### 2. ✅ 冲突处理方式

Coding Open API 的 `update-file` 接口是原子文件修改，不需要本地 git 操作。
如果推送遇到 HTTP 409 冲突（其他人在同一分支有新提交），按照以下规则处理：

| 场景 | 处理方式 |
|------|---------|
| 编码推送冲突 | **报错 + 记录失败复盘**。不重试，不 rebase，不 force push。记录冲突文件路径到复盘，通知用户「{分支名} 上文件 {路径} 推送冲突，需人工处理」。不影响本次 PRD 其他文件的处理。 |
| 测试同步冲突 | **跳过测试步骤**。不需要 pull 代码，仓库代码在编码时已经通过 API push 完成。直接 `git checkout {branch}` 就行，不需要任何远程同步操作。 |

### 3. ✅ 安全代码同步方式

测试时需要切换分支，只有以下操作是允许的：

```bash
# ✅ 正确做法
git checkout {branch}
# 不需要 pull / fetch / rebase！
# 分支代码在编码步骤已经通过 Coding API push 完成
```

---

## 重要规则

1. **CODING_TOKEN 安全** — 不得以明文写入 memory 文件
2. **先 GET 再修改** — 编码前必须先 get-file 确认原文件内容
3. **范围限定** — 不要改动 PRD 范围外的文件
4. **映射缺失** — 映射表中找不到平台的 PRD 跳过并通知
5. **标题不规范** — 不发编码，改发京ME通知
6. **通知先行** — 使用京ME前先读 `joyme-shared` 和 `joyme-msg` 的 SKILL.md
7. **cron 静默** — cron 触发的扫描，无新增或失败时不发输出，只发成功通知；手动执行时正常输出