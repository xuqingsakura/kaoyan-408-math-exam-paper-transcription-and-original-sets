# 公式密集试卷的 Word/PDF 显示专项校验

> 适用：数学、物理、工程等公式密集的 DOCX/PDF；尤其是同一份结构化题库同时生成 Word 原生 OMML 与 XeLaTeX PDF。
> 本文件总结了考研数学一/二 56 套、112 份 DOCX + 112 份 PDF（443 页、16 866 个 OMML 公式对象）的实际经验。目标不是“能打开”，而是公式**没有丢、没有残码、没有缺字、没有溢出、上下标/矩阵/积分号显示正确**。

## 1. 原则

- **格式双轨，内容同源。** Word 和 PDF 都从同一份 JSON/Markdown 底稿生成；不要拿 Word 转出的低质量 PDF 当作数学 PDF。Word 用 Pandoc 原生 OMML，PDF 用 TeX Live XeLaTeX 独立排版。
- **源级规则、结构断言、日志检查、真实渲染**四层都要做。只看 PDF 能打开、只看 XML 有公式、只抽样一页都不够。
- **PDF 是固定分页依据，Word 需单独查兼容。** Word 的 OMML 对 `\lim`、`\bar`、矩阵竖线等写法敏感；TeX 能过的写法不保证 Word 好看。

## 2. 源级 LaTeX 兼容规则（写入命题规范与校验器）

1. `\bar{x}` → `\overline{x}`（Word OMML 中 `\bar` 可能表现为尖重音而不是上横线）。
2. `\begin{vmatrix}…\end{vmatrix}` → `\left|\begin{matrix}…\end{matrix}\right|`；`\begin{Vmatrix}` 同理避免。不要把 `\left|`/`\right|` 漏写成普通 `|` 导致大小不随矩阵缩放。
3. `\mid` → `\vert`（Word 兼容）；`\lvert...\rvert` 视模板而定，统一用 `\left|...\right|` 或 `\vert`。
4. **行内公式不放 `\lim`**：`\lim` 一律放独立 `$$...$$`；行内若必须表示极限过程，用文字或 `x\to0` 描述。行内 `\lim_{x\to0}\frac{...}` 在 Word 中容易把 lim 排进分子/基线错位。
5. 独立公式中的 `\lim_{x\to0}\frac{...}` 后接分式必须分组：`\lim_{x\to0}\left(\frac{...}{...}\right)` 或 `\lim_{x\to0}\frac{...}{...}` 若模板/Word 仍异常，改成带括号形式。统一规则更安全：**lim 后接分式一律 `\left(...\right)`**。
6. 行内公式不要以等号结尾：`$a=$` → `$a$ = ______`（Word 兼容检查可拦 `$...=$`）。等号、单位、下划线放公式外。
7. 不要空被积函数：`\int f(x)\,dx` 里被积函数必须写出来；`\int_0^1` 裸积分 → 补 `1` 或明确被积式。
8. `\\` 与 `&` 只在 `cases`、`matrix`、`aligned` 等环境内使用；不要在普通文本里用 `\\` 换行。
9. 长公式拆行：一条独立公式过长（尤其多步等式）会 Overfull hbox；拆成两个 `$$...$$`，中间用“故/所以/其中”连接；不要用极小字号、`\resizebox` 或手写 `\!` 硬塞。
10. 矩阵/分段函数要检查括号、列对齐和末尾标点；`cases` 内 `&` 前不要漏空格；分段条件用 `\text{...}` 时注意 CJK 字体。
11. 常用符号：`\le,\ge,\ne,\infty,\to,\partial,\sum,\prod,\int,\iint,\iiint,\oint,\nabla` 等保持标准 LaTeX；概率用 `\mathrm P`/`\mathrm E`/`\mathrm{Var}` 或统一记号；不要用文字 `<=`、`!=`、`oo`。

## 3. JSON/字符串层面的隐藏雷

### 3.1 字面 `\n` 不是换行

- 从某些生成脚本写入 JSON 时，可能把换行写成了两个字符 `\n`（JSON 文本中会显示为 `\\n`）。解析后字符串仍含字面 `\n`；Markdown/Pandoc 把它保留成 `\n`，XeLaTeX 报 `Undefined control sequence`，Word 正文出现字面 `\n`。
- 检查（Python，对 `json.loads` 后的字符串）：

```python
import re
bad = re.compile(r"\\n(?![A-Za-z])")   # 非 \ne/\neq/\nabla 等命令
for q in data["questions"]:
    for k, v in q.items():
        if isinstance(v, str) and bad.search(v):
            print(q["id"], k, [m.group(0) for m in bad.finditer(v)])
```

- 注意 `\ne`、`\neq`、`\nabla`、`\nu`、`\not` 等是合法 LaTeX 命令，不能把 `\n` 后接字母一律替换。实际坏串常是 `\\n\\nA 项…` 或 `。\\n\\n（2）`，也可能在第一次替换后残留 `\\nA`。有的项目用两条正则覆盖：`\\n(?![A-Za-z])` 与 `\\n(?=[A-Z])`，但必须确认不误伤 `\nR` 类合法命令（本数学题库中没有 `\nR` 命令）。
- 修复后必须 **重新 build_content → 重建 DOCX/PDF → 重跑 validator/QA**；只改 JSON 不重建无效。

### 3.2 圈码和非 ASCII 符号

- Times New Roman / 部分正文西文字体不含 ①②③④、✅、某些箭头/几何符号；XeLaTeX 会报 `Missing character`，Word 可能显示方框。列表编号统一改成 `（1）（2）（3）（4）`；若确实需要圈码，给正文/公式指定含该字形的字体并实际渲染验证。
- 质量检查里查 `Missing character` 数、PDF 文字层 `\ufffd`/`□`、DOCX OMML `m:t` 的替换符；不要只查 Unicode 码点是否存在。
- 中文/英文/希腊混排：Times New Roman 用于西文，中文宋体/黑体，公式 OMML/Cambria Math；字号和上下标在渲染中确认。

## 4. Word OMML 专项校验

### 4.1 数量守恒（核心断言）

- 从 `md_word` 统计公式个数：
  - `n_display = md.count("$$") // 2`；
  - `n_inline = md.replace("$$", "").count("$") // 2`；
  - `n_md = n_display + n_inline`。
- 从 `word/document.xml` 统计实际公式对象：用正则 `r"<m:oMath(?=[ >])"`，**不要**直接 `count("<m:oMath")`，因为 `<m:oMathPara>` 也以该前缀开头（一个独立公式段落包装 + 内部一个 `m:oMath`，直接 count 会重复计数）。本次 112 份/16 866 个 `m:oMath` 与底稿公式数 112/112 完全一致。
- 如果 n_md != n_omml，说明有公式丢失、被转成纯文本、或额外产生了空公式；必须逐 doc 定位。

### 4.2 结构与文本断言

用 `lxml` 解析 `word/document.xml`，命名空间 `m="http://schemas.openxmlformats.org/officeDocument/2006/math"`：

- 遍历 `.//m:oMath`；每个公式内 `.//m:t` 文本拼接后不得为空（本次 0 个空公式）。
- `m:t` 文本中不得出现 `\`、`$`、`\ufffd`、`□`，不得出现未解析命令名 `frac|sqrt|begin|end|mathrm|mathbf|alpha|beta|theta|lambda|infty` 等整词。
- 结构计数作为覆盖证据：`m:f`（分数）、`m:nary`（求和/积分等 n 元运算）、`m:m`（矩阵）、`m:d`（定界符）、`m:limLow`（极限下方限）、`m:sSup`/`m:sSub`（上下标）、`m:rad`（根式）。本次 112 份合计：分数 6 005、nary 1 631、矩阵 576、定界符 1 594、limLow 218、上标 8 002、下标 5 553、根式 1 075。
- 同时通过 `python-docx` 检查段落题号与答案计数、ZIP CRC、`docProps` 元数据；公式专项只增加“显示层”证据，不替代题目结构 QA。

### 4.3 Word 真实渲染

- 用可用的办公转换引擎（LibreOffice/office-kit 等）把最终 DOCX 实际转成 PDF；至少覆盖每个版式模板与公式高风险页（极限、矩阵、分段函数、积分、Fourier、统计公式）。
- 目视检查：`lim` 是否在正确位置、分式是否完整、上下标是否缩小并正确升降、矩阵括号是否随内容缩放、积分号上下限/下标是否压在正确位置、分段函数 `cases` 是否对齐、中文/符号是否缺字、公式是否被行宽截断。
- Word 分页受软件版本/字体替代影响；最终固定分页用 PDF。质量记录如实写“抽查了哪些样张/页”，不要写成“全部 DOCX 逐页人工看过”。

## 5. PDF（XeLaTeX）专项校验

### 5.1 编译日志

对每个文档读取 `main.log`，要求：

- `Missing character` 计数 = 0；
- `Overfull \hbox` = 0；`Overfull \vbox` = 0（正文/公式越界）；
- 无 `!` 开头的 hard error、无 `./main.tex:…` 错误行、无 `Undefined control sequence`、无 `Font Warning`；
- `build_pdf_tex.py` 的 `tex_compile_report.json` 中 `ok=true`、页数>0；编译最多 3 遍，确认页眉页脚/总页数稳定。

### 5.2 PDF 内容与逐页检查

用 PyMuPDF（`fitz`）打开最终清过元数据的 PDF：

- 每个 PDF 非加密、可打开；页数 >0 且与编译报告一致。
- 每页提取文字层：非空（例如至少 25 个字符，末页也要有内容）；无 `\ufffd`、`□`；无 `\frac`、`\begin{`、`$$` 等原 TeX 残留，也无 `\mathrm`、`\lim_`。
- 每页页眉包含该册 header；每页页脚匹配 `第 i 页 共 N 页`（去除空白后比较）；页脚页码连续。
- 字体：`page.get_fonts()` 的 `ext != "n/a"`，确保字体嵌入；可另统计字体列表。
- 文本块边界在页框内（允许 3pt 容差），避免内容越出页面。
- **逐页真实渲染**：每页 `get_pixmap(matrix=fitz.Matrix(0.32,0.32), colorspace=csGRAY, alpha=False)` 并统计深色像素，确保非空白；这可以发现 LaTeX 编译成功但页面全空的极端问题。
- 公式符号覆盖抽样：统计文字层中 `∫∬∭∮∑∏∂≤≥≠≈→←∞∈...` 及希腊字母出现次数（本次 8 847 次），确认不是“公式静默消失”；但符号计数只是辅助，不能替代编译日志与目视。

### 5.3 目视抽查页

- 对高风险页以 1.25× 以上渲染为 PNG 查看：极限/洛必达、分部积分、多重积分与坐标变换、曲线曲面积分（Stokes/Gauss）、Fourier 级数、矩阵/二次型/对角化、分段密度/分段函数、假设检验/抽样分布公式、长等式拆行页。
- 本次目视检查了 PDF 6 个公式密集页和 3 份最终 DOCX 转出的 PDF（包括首页）；未把 443 页全部人工放大，质量记录如实写明“逐页程序检查 + 高风险页人工目视”。

## 6. 元数据清理（易踩坑）

PDF 用 PyMuPDF 时，**`set_metadata({})` 不一定清掉已有 Info 字典里的 Creator/Producer/CreationDate**；本次第一次清理后复查发现 `creator='LaTeX with hyperref'`、`producer='xdvipdfmx ...'` 仍在。可靠做法：

```python
import fitz
doc = fitz.open(src)
doc.scrub(metadata=True, xml_metadata=True)
doc.set_metadata({
    "format": "PDF 1.7",
    "title": "", "author": "", "subject": "", "keywords": "",
    "creator": "", "producer": "", "creationDate": "", "modDate": "", "trapped": "",
})
doc.del_xml_metadata()
doc.save(dst_tmp, garbage=4, deflate=True)
doc.close()
# 重开最终 dst，检查所有字段为空、get_xml_metadata() 为空、未加密、页数不变
```

清理后重新打开验证可读性、页数、页脚/页眉；DOCX 则按 `metadata-sanitization.md` 清空 core/app 并在最终落盘后扫描全部 XML。任何“清理后仍残留”的字段都是阻断项。

## 7. 本次检查命令/指标速查

```text
# 结构/内容/重复
python scripts/validate_bank.py
→ OK: 56 files, 728 questions, 0 warnings

# DOCX 全量
python scripts/qa_docx.py
→ DOCX QA: 112 checked, 0 problem files

# DOCX 公式专项
python scripts/qa_formula_docx.py
→ 112 docs; 16866 OMML objects; 0 problem files

# PDF 全量
python scripts/qa_pdf.py
→ PDF QA: 112 checked, pages=443, 0 problem files

# PDF 公式专项
python scripts/qa_formula_pdf.py
→ missing 0; overfull_hbox 0; overfull_vbox 0; raw_tex_pages 0; problems 0
```

## 8. 公式显示放行清单

- [ ] 命题规范包含 LaTeX 兼容规则；validator 对禁用写法有拦截。
- [ ] 解析后的 JSON 中没有字面 `\n`（除合法 `\ne`/`\neq`/`\nabla` 等命令外），换行是真实换行。
- [ ] 没有用 Times 缺字的圈码/特殊符号，或已指定可覆盖字体并实际验证。
- [ ] 长公式已拆行；无 Overfull hbox/vbox。
- [ ] Word 底稿公式数 = `<m:oMath>` 对象数；无空公式、无 TeX 残留、无坏字形；结构计数合理。
- [ ] XeLaTeX 每册 `Missing character=0`、两种 Overfull=0、hard error=0。
- [ ] PDF 逐页页眉页脚、文字层、字体嵌入、边界、非空渲染均通过；无 raw TeX/坏字形。
- [ ] DOCX 与 PDF 元数据（含 PDF Creator/Producer/日期/XMP）已清空并重开验证。
- [ ] 已做 Word 样张与 PDF 高风险页目视检查，质量记录如实说明抽查范围。
- [ ] 任何修复后都重新 build DOCX/PDF、重跑 validator 与 QA；旧版不残留在交付目录/压缩包。
