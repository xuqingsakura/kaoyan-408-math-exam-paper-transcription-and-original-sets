# 考研 408 与数学 · 试卷转录与原创套卷 Skill

一个**按考试大纲命题**的 AI Agent 技能，面向考研 **408 计算机学科专业基础** 与 **考研数学（高数 / 数一、数二）**，覆盖“试卷与答案转录 → 原创模拟卷 / 分章复习题命制 → Word / PDF 双引擎排版 → 全量质量校验 → 元数据清理与打包交付”的完整流程。

> 适用于 DeepSeek Harness、Claude Code 等支持 `SKILL.md` 的 Agent 技能框架。技能内容以 `SKILL.md` + `references/` 组织，后续可进一步打包为 DeepSeek Harness 插件。

## 按考试大纲出卷

本技能按考试大纲命题：以任务开始时确认的目标年份、适用大纲与科目范围为准，再结合历年真题规律确定题型、题位、分值与覆盖重点。

- 目标年份、适用大纲、科目、套数、题量、分值与是否配解析，均在任务开始时确认。
- 若目标年份大纲尚未发布，按现行大纲编写并在成品中注明“依据现行大纲编写”，不冒充官方题或新大纲押题；新大纲发布后再核对范围与题型。
- 不把具体届次、学校或某次项目的数据写死在技能规则里；历史项目只作为经验案例。

## 功能特性

- **试卷转录**：从图片、截图、PDF、短链接/视频中整理试卷与答案解析，输出可编辑 Word，必要时同时输出 Markdown/PDF；保留原始题号、选项、公式、代码、表格与图。
- **原创命题**：学习近十年真题的题型、模块分值、章节分布与设问方式，原创全真模拟卷、单科卷、分章复习题；不照搬题干、数据、选项或解析。
- **408 与数学双覆盖**：
  - 408：全科模拟卷 10 套（40 单选 + 7 综合），数据结构、计算机组成原理、操作系统、计算机网络四科单科卷各 10 套；
  - 考研数学一：全真模拟卷 + 高数 9 章 / 线代 7 章 / 概率 8 章分章复习题；
  - 考研数学二：全真模拟卷 + 高数 6 章（第 7 章仅二重积分）/ 线代 6 章分章复习题。
- **题位蓝图与结构化题库**：每套逐题固定 `type/score/area/chapter_code`；题目以 JSON 一题一对象保存，试题与答案严格分文件。
- **独立审校**：非命题作者逐题重解，使用 SymPy / mpmath / NumPy / SciPy 验算，阻断项、非阻断项分列；替换题单独验算。
- **Word + PDF 双引擎**：Word 用 Pandoc 原生 OMML + python-docx 样式；PDF 用 TeX Live XeLaTeX（ctexart）独立排版，不依赖 Word 转 PDF。
- **公式显示专项校验**：底稿公式数与 Word 实际 `<m:oMath>` 对象数逐份守恒；逐 `m:t` 检查空公式/TeX 残留；XeLaTeX 日志要求 `Missing character=0`、`Overfull hbox/vbox=0`；PDF 逐页页眉页脚、文字层、字体嵌入与非空渲染检查。
- **文档元数据清理**：DOCX 清空 core/app 并扫描全部 XML；PDF 清空 Title/Author/Subject/Keywords/Creator/Producer/日期/XMP 并重开验证。
- **可复现交付**：质量校验记录、答案速查总表、逐文件 SHA-256 清单、ZIP CRC 与逐条目校验。

## 仓库结构

```text
.
├─ SKILL.md                                      # 技能入口：触发条件、核心原则、工作流、完成门槛
├─ LICENSE                                       # MIT License
├─ CHANGELOG.md                                  # 版本记录
├─ README.md
└─ references/
   ├─ mock-exam-blueprint.md                     # 408 全科 + 四科单科模拟卷命题蓝图
   ├─ kaoyan-math-proposition-playbook.md        # 考研数学一/二命题、审校、成册实战手册
   ├─ formula-display-qa.md                      # Word OMML 与 XeLaTeX 公式显示专项校验
   ├─ quality-gate.md                            # 通用质量铁律与放行门槛
   ├─ qa-checklist.md                            # 转录/排版/公式校对清单
   └─ metadata-sanitization.md                   # DOCX/PDF/Office 元数据清理规范
```

## 安装与使用

把整个仓库目录放入你的 Agent 技能目录（不同框架目录名可能不同，以下为常见示例）：

```text
# DeepSeek Harness / 常见 Agent Skills 目录
~/.agents/skills/kaoyan-408-math-exam-paper-transcription-and-original-sets/

# Claude Code
~/.claude/skills/kaoyan-408-math-exam-paper-transcription-and-original-sets/
```

也可以直接在本仓库目录中让 Agent 读取 `SKILL.md`。开始一份新任务时，技能会按需加载对应参考文档：

- **408 模拟卷 / 单科卷** → `references/mock-exam-blueprint.md`
- **数学一/二全真卷或分章题** → `references/kaoyan-math-proposition-playbook.md`
- **公式密集文档排版与显示排查** → `references/formula-display-qa.md`
- **任何 Word/PDF 交付前** → `references/quality-gate.md`、`references/metadata-sanitization.md`

### 触发示例

- “把这套 408 真题图片整理成可编辑 Word，答案另存一份，公式和表格不要跑版。”
- “按近十年 408 真题风格，原创 10 套全科模拟卷 + 四科各 10 套单科卷，配答案与解析。”
- “给考研数学一出 10 套全真模拟卷，并给高数、线代、概率每章出一套分章复习题，Word 和 PDF 都要。”
- “检查这套数学模拟卷的公式在 Word 和 PDF 里有没有缺字、溢出、上下标错误。”
- “把 2029 考研版的标题、页眉与说明文件统一换版，旧版不要留在交付包。”

## 工作流概览

1. **确认口径**：目标年份与大纲状态、科目、套数、每套题量/分值/时间、是否答案与解析分册、输出格式。
2. **真题研究与蓝图**：近十年真题完整性与结构统计 → 章节清单、题位配额、范围红线、难度与答案分布。
3. **并行命题**：统一 JSON schema 与 ID；每个作者只写自己的题库文件；主控做全量 validator。
4. **独立审校**：非作者逐题重解；答案/条件/重复/解析问题回改；换题重新验算。
5. **成册与质检**：同一题库生成 DOCX/PDF；结构断言、公式专项、逐页渲染、元数据清理、SHA-256 清单与 ZIP 复验。

## 质量证据（来自实践项目）

技能中的参考文档由真实完整项目沉淀，最近一次数学项目规模为 56 套 / 728 题 / 4 800 分、112 份 DOCX + 112 份 PDF（443 页）、16 866 个 OMML 公式对象；408 方向包含 10 套全科卷 + 40 套单科卷。参考文档把这些实践转化为可复用的检查项、避坑清单和完成门槛，而不是把某一次的题目收录进技能。

## 适用范围与边界

- **原创性**：模拟卷、单科卷、分章复习题均为原创练习，不是官方真题、泄露题或押题；不承诺命中。
- **大纲时效**：目标年大纲未发布时，按现行大纲与历年真题规律编写并在成品中注明；新大纲发布后需复核范围、题型与分值。
- **真题来源**：使用公开整理材料时须交叉核对并说明来源；第三方真题材料不随本技能分发，也不进入交付包。
- **渲染边界**：Word 分页会随 Microsoft Word/WPS/LibreOffice 版本与字体替代略有变化；固定分页以逐页校验的 PDF 为准。质量记录应如实写“程序逐页检查 + 哪些页人工目视”。

## 贡献

欢迎 Issue / PR：

- 新增或修订经验时，优先更新 `references/` 中对应模块，并保持“按考试大纲命题、科目可扩展、路径相对”。
- 不要在仓库提交真实考试原卷（除非有明确再分发许可）、个人信息、Token、本地绝对路径或未清理元数据的成品文档。
- 提交前请检查 `SKILL.md` frontmatter 的 `name` 与目录名一致，并在 PR 中说明验证方式。

## 许可

[MIT License](LICENSE) © 2027 xuqingsakura

## 免责声明

本项目为独立开源工具，与任何考研命题机构、出版社或培训平台无关。使用本技能生成的题目与文档请自行核验；因使用或依赖本项目内容产生的风险由使用者自行承担。
