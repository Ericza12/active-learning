# active-learning（主动学习）

一个跨 AI 软件通用的 Agent 技能：让 AI 助手遇到不会的事时，先判断问题类型，再去 GitHub 检索学习、验证掌握、经用户确认后使用，并把方法沉淀进记忆——而不是轻言放弃说「做不到」，或把没了解过的事推回给用户。

## 它解决什么问题

AI 助手常见的坏习惯：遇到不熟悉的场景就直接说做不到、要求付费、要求用户自己提供材料；一步失败就改用替代方案或降低标准；同一类问题每次都从零摸索，踩过的坑反复踩。active-learning 给它装上一条强制工作流：**判断 → 搜索 → 验证 → 确认 → 使用 → 沉淀**，并配上明确的停止条件（换满 3 轮关键词才许报「未找到」）、筛选标准（每个候选 30 秒看四项）和升级机制（同一方法用满 5 次、改进 2 次以上，沉淀为正式技能）。

## 两种用法

### 用法一：技能版（SKILL.md）

适用于支持 Agent Skills 标准的工具，如 Claude Code、Codex、Cursor、Muse 等：把 `SKILL.md` 放入该工具的 skills 目录即可。各工具的技能目录位置不同，请查该工具的文档确认；一般规律是放入该工具的 skills 目录（项目级或用户级均可），重启或刷新后技能会被自动索引，命中触发词时加载。

### 用法二：提示词版（PROMPT.md）

适用于不支持技能系统的 AI 软件（各类网页版助手、带自定义指令的聊天软件等）：打开 `PROMPT.md`，把正文部分整段复制，粘贴到该软件的系统提示词或自定义指令里保存即可，效果与技能版一致。

## 触发条件

命中以下任一情况，先执行本技能，再继续任务：

- 准备说「做不到 / 需要付费 / 需要用户提供」时；
- 任一步骤失败（报错、空结果、超时）时；
- 准备改用替代方案、降低标准、只做一半时；
- 结果与预期不符但无报错时；
- 汇报「完成」前，先按技能要求对账原定目标。

## 流程

遇到不会的 → 判断类型 → 先查已有资产 → GitHub 学习 → 最小验证（执行门控） → 用户确认 → 使用 → 会话末清扫 → 过门入库（计数、置信度、分流晋升） → 定期复评 → 下次直接用

## 版本

- **v2（2026-12-06）**：新增入库三条件门、模式键去重计数、置信度评分与衰减、失败教训一句话压缩与条数上限、按变化速度再验证、晋升按类型分流＋项目级/全局级作用域、会话末清扫、已沉淀技能定期复评。
- **v1（2026-12-06）**：判断机制、关联搜索、先验证再使用、用户确认、沉淀记忆与升级条件。

## 参考与致谢

v2 的新增机制借鉴自以下公开项目（均为机制层面的借鉴与原创表述，未复制原文）：

- [affaan-m/ECC](https://github.com/affaan-m/ECC)（continuous-learning-v2，MIT）：置信度评分与衰减、项目级/全局级作用域晋升。
- [pskoett/self-improving-agent](https://github.com/pskoett/self-improving-agent)（无 License，仅借鉴机制）：模式键去重计数、按变化速度再验证、会话末清扫、晋升按类型分流。
- [Kulaxyz/self-learning-skills](https://github.com/Kulaxyz/self-learning-skills)（MIT）：入库三条件门（黄金路径）。
- [noahshinn/reflexion](https://github.com/noahshinn/reflexion)（MIT）：失败先压缩成一句教训再入库、记忆缓冲有界。
- [MineDojo/Voyager](https://github.com/MineDojo/Voyager)（MIT）：执行门控入库、技能以自然语言描述作检索键。
- [HKUDS/AgentPilot](https://github.com/HKUDS/AgentPilot)（MIT）：技能库的复评与进化（Evaluate/Evolve）环节。

## 文件说明

- `SKILL.md`：技能版，Agent Skills 标准格式（frontmatter + 正文流程）。
- `PROMPT.md`：提示词版，核心规则压缩成一段可直接粘贴的指令文本。
- 两个版本内容等价，选适合你软件的一个用即可。

## License

MIT，见 [LICENSE](LICENSE)。
