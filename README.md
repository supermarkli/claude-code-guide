# Claude Code Guide

> lzh

## 我用过的 AI Tools

- **Cursor**：VSCODE 魔改的 IDE 个人认为是这类 IDE 中做的最好的; 可以闲鱼收试用号 大概10元可以买到10刀的额度，但是有时间限制 
- **Copilot**：VSCODE 插件 可以用 claude 最新模型 但是感觉不如 Cursor 顺滑；有免费额度（学生认证） 
- **Gemini Web**：大部分时间靠谱，但是由于是 Web 所以很多功能受限，比如管理本地仓库 写论文强推；闲鱼有成品号
- **Claude Code + GLM 4.7**
  - Claude Code：命令行工具 一个大Agent 好用
  - GLM 4.7：智谱公司的开源模型 做简单任务还是没什么问题，但是幻觉有点严重，尽量给出精确的指令；可以用实验室的 API 或者 闲鱼 Max 拼车

## 安装 Claude Code

提前设置好代理

参考[智谱官网的指南](https://docs.bigmodel.cn/cn/coding-plan/tool/claude)

配置环境变量这个步骤用方式一，个人实测另外的方式无法跳过claude登录

```bash
# 进入命令行界面，执行如下运行 Coding Tool Helper
npx @z_ai/coding-helper
```
状态栏可以参考 (可选)

[CCometixLine](https://github.com/Haleclipse/CCometixLine)

## 背景知识

### 大模型 (LLM)

**大模型**

简单理解：
- 本质是个「文字接龙」 — 你给它上半句，它猜下半句
- 因为读得多，所以能写代码、聊天、翻译、做数学题

**缺点**：会「一本正经地胡说八道」（幻觉问题）

---

### MCP

**MCP** 就像给 LLM 接上了「USB 接口」，让它能访问外面的世界

没有 MCP：LLM 只能跟你聊天，看不见你的文件
有了 MCP：
- 能读你电脑里的文件
- 能查数据库
- 能调用各种 API

通俗比喻：MCP 就像是 LLM 的 **USB 接口** —— 统一标准，谁都能造配件插上来用

#### 我在用的 MCP 服务器

| MCP | 功能 |
|-----|------|
| `filesystem` | 文件系统操作（读写、目录树、搜索） |
| `fetch` | 网页抓取 + 图片优化 |
| `thinking` | 顺序思考链（复杂问题拆解） 没怎么用过其实 |
| `tavily` | 网页搜索 + 爬虫 + 内容提取 **强推！** github + google 2000 额度完全够用 |

[tavily 官网](https://app.tavily.com/home)

> 这里可以直接让 claudecode 帮你安装
> “请帮我安装tavily mcp”

---

### Agent

**Agent（智能体）** = 大模型 + 提示词工程 + MCP 工具 + 自动循环

```
┌────────────────────────────────────────────────────────────────────┐
│                           Agent 工作流程                            │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  用户输入: "帮我重构 config"                                          │
│         │                                                          │
│         ▼                                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  LLM 调用 → 工具执行 → LLM 调用 → 工具执行 → ... (自动循环)      │   │
│  │  (分解)     (读文件)    (改代码)    (验证)                     │   │
│  └─────────────────────────────────────────────────────────────┘   │
│         │                                                          │
│         ▼                                                          │
│  ✓ 重构完成                                                         │
│                                                                    │
│  你只看到开头和结尾，中间全自动                                         │
└────────────────────────────────────────────────────────────────────┘
```

**本质区别**

| | 普通 LLM 聊天 | Agent |
|---|--------------|-------|
| **交互** | 你问一次，它答一次 | 你输入一次，它内部多次调用 LLM |
| **能力** | 只能生成文本 | 能调用 MCP 工具读写文件、执行命令 |
| **过程** | 无过程，直接给答案 | 自动分解→执行→验证，你只看结果 |
| **核心** | 提示词 | 提示词 + MCP + 循环逻辑 |

**换个角度理解**

```
普通 LLM：     你 ──提示词──→ LLM ──回复──→ 你

Agent：        你 ──任务──→ Agent ──┬──→ LLM ──┐
                              │          └──→ 工具 ──┤
                              │                    ↓
                              └──────────────────→ 你
                              (中间循环 N 次，你无感知)
```

---

### Mode

**Mode（权限模式）** = 控制 Claude Code 对你系统的访问级别

切换模式用 `Shift + Tab`（循环切换）

| 模式 | 状态指示 | 行为 | 风险 |
|------|----------|------|------|
| **Normal Mode** | 无特殊标记 | 每次操作都需逐个批准 | 🟢 低 |
| **Auto-Accept Mode** | `⏵⏵ accept edits on` | 自动接受所有文件编辑，其他操作仍需批准 | 🟡 中 |
| **Plan Mode** | `⏸ plan mode on` | **只调研规划，不修改文件** | 🟢 无（只读） |
| **Bypass Mode** | `--dangerously-skip-permissions` | 完全绕过所有权限提示，100% 自主 | 🔴 极高 |

#### Normal Mode（默认模式）
- 每次工具使用都需要批准

#### Auto-Accept Mode
- 自动批准：文件编辑（Edit/Write）、基础文件系统命令（mkdir/rm/mv/cp）
- 仍需批准：Bash 命令、网络请求等

#### Plan Mode（计划模式）强推！！！

![](assets/image.png)

```
普通模式：你说 → AI 直接干
Plan Mode：你说 → AI 调研 → AI 出计划 → 你审批 → AI 执行
```

**何时使用**：
- ✅ 新功能实现（需要架构决策）
- ✅ 多文件修改（>3 个文件）
- ✅ 重构（影响范围不确定）
- ✅ 不确定怎么做（需要探索代码库）
- ❌ 简单 bug 修复（一两行代码）
- ❌ 纯信息查询（读文件、解释代码）

**工作流程**：
```
Phase 1: 探索 → 用 Explore Agent 理解代码库
Phase 2: 设计 → 用 Plan Agent 设计实现方案
Phase 3: 审查 → AI 确认计划符合你的意图
Phase 4: 定稿 → 写最终计划文件
Phase 5: 执行 → 你批准后开始实施
```

> 由于 glm 幻觉明显 非常建议用 plan mode 来写代码

#### Bypass Mode（YOLO Mode）推荐

![alt text](assets/image-1.png)

启动：在 `~/.cluade/settings.json` 中添加:

```json
  "permissions": {
    "defaultMode": "bypassPermissions"
  }
```

> 开启之后效率会提升很多 我个人是结合 plan mode 以及 bypass mode 来使用
> - 写代码用 plan mode
> - 小修小改 或者 git 推送用 bypass mode
---

### Skill

**Skill（技能）** = 把做某件事的经验写成说明书，存起来重复用

举个例子：
- 你每次让 AI 写代码，都希望它「先写测试、再写实现、最后运行」
- 这个流程可以写成一个 Skill，以后直接调用

**特点**：
- 是个 Markdown 文件，格式：`SKILL.md`
- 放在 `~/.claude/skills/` 全局可用，或 `.claude/skills/` 项目专用
- Claude 会判断什么时候该用它（根据你描述的触发条件）

**Skill vs MCP**：
- Skill：教 Claude **怎么干活**（流程、规范）
- MCP：给 Claude **工具**（让它能访问外部数据）

网上有很多现成的 skills 可以直接拿来用 我自己用的不多

---
### Hook

**Hook（钩子）** = 自动触发器，在某个时候自动干某件事

实用场景：
- 每次改完代码，自动跑格式化（Prettier）
- 每次写新文件，自动检查有没有泄露密钥
- 每次 Git 提交前，自动跑测试

配置示例（在 `.claude/config.json` 里）：
```json
"hooks": {
  "PostToolUse": {
    "matcher": "Edit|Write",
    "hook": {
      "type": "command",
      "command": "npx prettier --write $CLAUDE_FILE_PATH"
    }
  }
}
```
意思是：每次 Claude 编辑或写入文件后，自动跑 Prettier 格式化。

#### 我在用的 Hooks

| Hook 类型 | 触发时机 | 功能 |
|-----------|----------|------|
| `PostToolUse` | Edit/Write 后 | 自动格式化（Prettier/Black/gofmt 根据扩展名选择） |
| `PreToolUse` | Bash 执行前 | 阻断危险命令（rm -rf、dd、mkfs 等） |

---

### CLAUDE.md

**CLAUDE.md** = 项目级的 AI 指令文件，让 Claude 了解你的偏好和规范

**两种级别**：

| | 全局 CLAUDE.md | 项目 CLAUDE.md |
|---|----------------|----------------|
| **位置** | `~/.claude/CLAUDE.md` | `<项目>/.claude/CLAUDE.md` |
| **作用域** | 所有会话 | 当前项目 |
| **优先级** | 低 | 高（项目配置覆盖全局） |
| **典型内容** | 通用规范、技能列表 | 项目特定规范、架构说明 |

我的全局 CLAUDE.md 仅供参考

```md
# AI Agent Execution Protocol

## 🛠 专业化 Skills

| Skill | 用途 | 触发示例 |
|-------|------|----------|
| `spec-driven-development` | 规格驱动开发（需求→计划→任务） | "写规格"、"SDD"、"需求分析" |
| `tdd-workflow` | 测试驱动开发（红-绿-重构） | "写测试"、"TDD"、"重构保护" |
| `doc-coauthoring` | 文档协同写作（论文/README/API） | "写文档"、"更新 README" |
| `git-workflow` | Git 工作流（commit message + PR 审查） | "生成 commit"、"审查 PR" |
| `scholar-workflow` | 学术论文搜索与验证 | "搜索论文"、"验证 DOI"、"查 DBLP" |
| `deep-crawl` | 大规模文档爬取与处理 | "抓取文档"、"爬取网站" |
| `pdf-processing` | PDF 处理（提取/合并/表格） | "提取 PDF"、"合并 PDF" |
| `batch-file-ops` | 批量文件操作（三重验证） | "批量重命名"、"重构项目" |
| `root-cause-tracing` | 根因追踪（深层调用栈回溯） | "深层错误"、"调用栈追踪" |
| `systematic-debugging` | 系统化调试（五步法） | "找不到 bug"、"间歇性失败" |
| `debug-patterns` | 快速诊断（API/代理/编码） | "API 失败"、"代理不工作" |

## 核心配置

- **沟通**：中文；零客套；适度 emoji 区分模块；每次回复结束都"喵~"；画流程图优先 ASCII 风格
- **编码**：单引号 `'string'`；函数 `camelCase`；常量 `UPPER_SNAKE`；严禁代码中使用 `...` 占位符
- **原则**：**实证主义**——不确定即搜索/读取；Shell 报错用 `2>&1` 捕获

## 全局行为

- **预检**：执行前 `command -v` 验证工具，`ls -l` 验证路径
- **熔断**：连续 2 次命令报错 → 联网搜索报错信息查找解决办法；连续 4 次失败 → 停止执行并复盘
- **搜索**：默认使用 tavily mcp (`mcp__tavily__tavily-search`)，禁用websearch
- **进度同步**：任务跨度 >3 子任务时，输出 `## 进度同步` 汇报已完成与剩余项
- **精简输出**：禁止重复输出用户已提供的代码；修改仅展示关键 Diff
- **状态维护**：每次修改后，通过 `ls -l` 或 `md5sum` 确认文件状态已变更

## 文件操作规范

- **大文件**：>3000 行禁止全量读取
- **PDF 处理**：**严禁**使用 Read 工具读取 PDF
- **读取禁令**：严禁 `head`/`tail` 截断；严禁读前 N 行后下结论；声称"缺失"前必须 `rg -i -C 2 "keyword"` 验证
- **状态确认**：每次修改后，通过 `ls -l` 或 `md5sum` 确认文件状态已变更

```

---


### 最佳实践

以上工具本质上都是提示词，所以并不是越多越好

| 配置 | 建议上限 | 原因 |
|-----|---------|-----|
| MCP | 20-30 个配置，≤10 个启用 | 每个 MCP 占用 context |
| 活跃工具 | ≤80 个 | 性能显著下降 |
| SKILL.md | ≤500 行 | 用 progressive disclosure 拆分 |
| Hooks | 3-5 个关键点 | 过多会拖慢执行 |
| CLAUDE.md | 简洁为主，分层部署 | 全局 + 项目 + 子目录 |

---

## Dotfiles 管理

**Dotfiles** = 用 Git 管理你的配置文件，实现多台机器同步

本质是把配置文件作为代码进行管理，实际使用时软连接 可以实现无缝切换环境

**我的 dotfiles 结构**：

```
~/dotfiles/
├── bash/              # Bash 配置
├── claude/            # Claude Code 配置
│   ├── CLAUDE.md
│   └── hooks/
├── git/               # Git 配置
│   ├── .gitconfig
│   └── .gitignore_global
├── tmux/              # Tmux 配置
├── vim/               # Vim 配置
├── vscode/            # VS Code 设置
│   └── settings.json
├── zsh/               # Zsh 配置
├── README.md
├── install.sh         # 自动安装脚本
└── link.sh            # 创建 symlink 脚本
```
[个人dotfiles](https://github.com/supermarkli/dotfiles.git) 仅供参考

---

## 我如何用 AI Tools

- **检索文献**：用 tavily 搜索论文 “请帮我在安全四大上检索 xxx 相关的论文，评估每篇论文的内容并附上 URL 以及 pdf ”

- **阅读文献**：PDF 处理提取关键信息、表格数据（不要用自带的 Read 工具，会读乱码，推荐 pdftotext）
    - 感觉 gemini 做的更好
    - claudecode 补充

- **撰写论文**
    - 跟师兄或者老师讨论 确定论文大纲
    - 先用 claude code 把本地仓库的逻辑整理成文稿喂给 Gemini
    - Gemini 生成尽可能多的文本 选择自己觉得合适的部分
    - 绘图可以让 Gemini 先绘制一版，根据 Gemini 的版本用 PPT 重绘即可（提示词可以把你喜欢的论文的 Fig 贴进去）

- **Coding**
    - /init 项目文件夹 会生成项目级别的CLAUDE.md（可选）
    - 先搞明白要做什么 列 **todolist**  强推！！！
    - ai 修改前要搞懂在改什么，**尽量不要接受不懂的代码**，会很难受
    - 用 plan mode + bypass mode
    - git 实时追踪 方便回退 演示自动推送（每实现一个功能推送一次）
    - 给代码添加规范注释(可选)
    - **一定要随时复盘** 不要把 vibecoding 当成 抽彩票 要记录与ai的对话 要时刻反思自己在做什么

---