---
name: citestyle-forge
description: Zotero 引文样式（.csl）生成。当用户提供目标期刊论文（PDF）或参考文献页截图，需要为该期刊生成 Zotero 可用的引文样式文件（.csl），以解决找不到目标期刊参考文献引用格式文件的问题时使用。触发场景：找不到某期刊的 csl、投稿需要特定参考文献格式、从论文反推期刊引文样式。只输出 Zotero 支持的 .csl，不生成其他文献管理软件的格式。
agent_created: true
version: 3.1.0
---

# citestyle-forge — Zotero 引文样式（.csl）生成

## Overview

从目标期刊论文 PDF、参考文献页截图或用户粘贴的参考文献文本中提取引文样式特征，**只生成 Zotero 可用的 `.csl`（CSL 1.0 / XML）文件**。不生成 `.ens`、`.nes` 等其他文献管理软件的私有格式，也不生成 `.ris`/`.bib`/`.enw` 文献导入文件。

解决撰写论文时"找不到目标期刊参考文献引用格式文件"的问题。

## Workflow

### Step 1 — 读取输入，提取两类样本

- **PDF**：用 Read 读取。除末尾参考文献页外，**务必浏览正文**，截取 2–3 处文内引用的真实形态（上标数字 / 行内方括号 `[1]` / 上标方括号 / 圆括号 `(1)` / `(Author, Year)`）。
- **图片**：用 Read 读取截图。若只有参考文献表而没有文内引用样本，向用户说明文内引用形态将按样式族惯例推断。
- 若用户直接给出期刊名或粘贴参考文献文本，同样适用。
- **文内引用的基线位置（行内 vs 上标）必须向用户确认或按实际渲染结果修正**，不要只看参考文献表就假定；同一 Wiley 化学系样式不同刊物可能用行内方括号或上标方括号。

### Step 2 — 提取样式特征

对照 `references/style-recipes.md` 第一节的特征清单，逐项记录：引用体系（数字制/著者-出版年）、文内引用形态（含基线位置）、参考文献表中作者格式、标题有无、刊名缩写与斜体、年份位置、卷期页码排版、DOI 形态。`references/format-specs.md` 中的格式识别表可辅助快速定位样式族。

**务必向用户确认的设计决策**（漏一个就返工）：① **是否包含 DOI** 及前缀形态（`doi:` / `DOI:` / `https://doi.org/`，置于条目末尾）——同一用户可能先后改主意，以当次要求为准，不要固化"无 DOI"默认；② **目标期刊名**若未在图中露出，主动询问；③ **`;`/`:` 后是否留空格**——标准 NLM/Vancouver 为 `2018;57:1758-1784`（无空格），但用户可能要带空格 `2018; 57: 1758-1784`，生成前确认；④ **会议录名是否斜体**——标准 NLM 不斜体（仅期刊斜体），但用户可能要求会议名与期刊一致斜体，生成前确认。③④ 属"看起来像标准其实可变"的易错点，不要凭基准样式默认。

### Step 3 — 生成 .csl

直接开始生成，**不再检索 Zotero 官方样式库**：

1. **以近缘样式为基准**：按 `references/style-recipes.md` 第二节的基准样式选取表，用 WebFetch 下载 `https://raw.githubusercontent.com/citation-style-language/styles/master/<文件名>.csl`，写入本地文件，再按该文件第三节的 patch 配方修改 XML 使其逐项匹配 Step 2 提取的特征。文件名 404 时改用 GitHub Contents API（`https://api.github.com/repos/citation-style-language/styles/contents/`）列出目录确认真实文件名；命中 dependent 样式时按其 parent 链接改下父样式。GitHub raw 超时或中文文件名抓取失败时，同样改用 Contents API 获取 base64 内容后本地解码。
2. **分叉后必改 `<info>`**：重写 title / id / self-link / updated（updated 用 `date -u` 取当前时间戳），保留 rights。详见 style-recipes.md 第三节末尾。
3. **中文渲染环境加固（关键，防"生成≠原稿"）**：中文版 Zotero 或中文 locale 环境下，**必须在 `.csl` 写入 `zh-CN`+`zh` locale 覆盖块**，把 `et al.`/`in`/`volume`/`page`/月份等所有 term 强制为英文、`page-range-delimiter` 设为目标刊实际符号（NLM 用 `-`，Wiley 化学系用 en dash `–`）、日期只出年份——否则软件会按 locale 本地化出"等""年""～""收入："等伪影。完整覆盖块与会议/DOI 注意事项见 style-recipes.md **第五、六节**（含可直接粘贴的 zh-CN/zh 英文覆盖块、分隔符与斜体 patch 配方，无需内嵌样例文件）。
4. **实测渲染（强烈建议）**：用 citeproc-js（Zotero 同源引擎）把 2–3 条样本文献和文内引用实渲染，与原文逐字符比对。locale XML 可直接取本机 `citeproc-py` 包内的 `data/locales/locales-*.xml`。npm registry 直连不通时用 `npm install citeproc --registry=https://registry.npmmirror.com`。这一步能抓出纯结构校验发现不了的形态错误（如上标漏设、双句点、区间压缩不符）。

校验：`python <skill目录>/scripts/validate_csl.py <样式文件.csl>`，0 错误方可交付。

**从零构造**：找不到合适基准样式（或基准下载不可用）时，按 Step 2 的特征清单直接从零构造 `.csl`；第 3–4 步与校验仍须执行。

### Step 4 — Wiley 系「a) b) c) 合并编号」后处理（按需）

Wiley 化学系/Advanced 系「一个编号下 a) b) c) 合并多篇」**无法写进任何样式文件**（CSL 1.0 不支持，官方 angewandte-chemie.csl 同样做不到）——这是格式能力上限，不要在 `.csl` 里硬凑。解决方案是投稿前的后处理脚本：

```bash
python <skill目录>/scripts/wiley_abc_merge.py 稿件.txt groups.json -o 输出.txt
```

- 时机：Word 中「去域化/转为纯文本」（Zotero: Unlink Citations）之后、投稿之前；
- groups.json 由用户指定分组（如 `[[2,3],[5,6,7]]`）——哪些文献在同一处被引用、需要合并，只有作者知道，脚本不猜测；
- 脚本自动完成：全文引用重新编号、整组引用折叠为裸编号 `[n]`、部分引用显示 `[nb]`、参考文献表合并为 `[n] a) … b) …`、连续编号压缩为区间。
- 详细规则见 style-recipes.md 第四节。

### Step 5 — 交付

1. present_files 展示 `.csl`。
2. 回复中给出：识别出的样式族与判定依据、关键特征表、样式来源（近缘改造 / 从零构造）、校验与实测比对结果、需要用户注意的数据侧事项。
3. 安装方法提示：Zotero 双击 `.csl` 安装；若替换同 ID 的旧样式，需在 Word 里点 Zotero 插件的 Refresh 刷新已插入引用，否则正文观感不变。

## Important Notes

- **直接生成，不检索官方库**：流程一律以近缘样式为基准改造，或按特征从零构造；不做"先搜 Zotero 官方库有没有现成样式"这一步（除非用户主动要求）。
- **中文本地化是第一大坑（务必主动处理）**：中文版 Zotero 用户拿到样式后最常见的"和原稿不一致"不是基准选错，而是 **CSL 处理器按中文 locale 把术语本地化**（`et al.`→"等"、年份加"年"、页码分隔符变全角"～"、"收入：/卷/页"等）。无论基准多准都会被拉回中文。根治法见 style-recipes.md 第五节——在 `.csl` 写 `zh-CN`+`zh` locale 覆盖块强制英文。此外：① 期刊缩写依赖条目的「Journal Abbr」字段（Zotero 右键「期刊」→「Automatically abbreviate journal names」批量填），否则 `form="short"` 只显示全称；② 会议论文 `paper-conference` 有双冒号(`In::`)与会议名取不到(`event` 字段兜底)两个坑，详见第六节；③ DOI 宏前缀务必带前导空格，否则渲染成 `页码.doi:` 连排；另外 `;`/`:` 后空格、会议名斜体也属于"看似标准实则可变"的易错点，须在 Step 2 与用户确认，详见第六节。
- **a/b/c 合并编号不进样式文件**：CSL 1.0 表达不了，统一走 Step 4 的后处理脚本，不要在 `.csl` 里声称支持。
- **文内引用与文献表同等重要**：只有参考文献页时文内引用部分只能推断，必须向用户声明；上标/行内、方括号/裸数字都要核实到实际渲染。
- 中文期刊（GB/T 7714）：直接以官方 `china-national-standard-gb-t-7714-2015-numeric.csl`（顺序编码）或 `china-national-standard-gb-t-7714-2015-author-date.csl`（著者-出版年）为基准。
- 冲突仲裁：基准样式与样本特征冲突时，先回原文复核特征提取是否有误，再决定 patch。

## Resources

### scripts/
- `validate_csl.py` — CSL 样式文件结构校验器（纯标准库）：XML 良构、info 块完整性、macro 引用一致性、citation-format 匹配。
- `wiley_abc_merge.py` — Wiley 系 a/b/c 合并编号后处理器（纯标准库）：纯文本稿件 + 分组 JSON → 全文重编号 + 文献表合并。文件头含详细用法与规则。

### references/
- `style-recipes.md` — **核心参考**：样式特征提取清单、CSL 基准样式选取表、CSL patch 配方、交付检查清单。**第五、六节为实战沉淀**：中文本地化陷阱与完整 zh-CN/zh locale 覆盖块、会议论文与 DOI 注意、上标方括号写法。
- `format-specs.md` — 常见引用格式快速识别表、文献类型判定、样本解析注意事项（Step 2 辅助识别样式族）。

## Changelog

- **v3.1.0**（2026-11-29）：应用户要求**删除"先在 Zotero 官方样式库搜索现成样式"的步骤**——Step 3 改为直接以近缘样式为基准改造或按特征从零构造；同步更新 Important Notes、交付说明与 references 中的相关表述。用户主动要求时仍可检索官方库。
- **v3.0.0**（2026-11-22）：范围收窄为**只生成 Zotero 支持的 `.csl`**——删除 EndNote `.ens` / NoteExpress `.nes` 两条轨及样式配方、删除 `.ris`/`.bib`/`.enw` 文献导入文件能力与 `refs_to_formats.py`，清理两个 reference 文档中的相关章节与交付检查项；新增「按样本直接生成时跳过官方库检索」的例外、「文内引用基线位置需核实」与「citeproc-js 实测渲染」要求；patch 配方补入上标方括号写法（沉淀自 Wiley 化学系样式实测）。
- **v2.4.0**（2026-11-03）：补充两处"看似标准实则可变"的易错决策——① `;`/`:` 后空格；② 会议录名是否斜体；移除 skill 内嵌的示例 `.csl` 文件，改由 reference 中的 zh-CN/zh 覆盖块与 patch 配方直接复用。
- **v2.3.0**（2026-11-02）：实战沉淀——中文 locale 本地化陷阱与完整 `zh-CN`/`zh` 英文覆盖块；期刊缩写依赖「Journal Abbr」字段；会议论文双冒号与会议名兜底；DOI 前缀前导空格；DOI 是否出现改为需确认的设计决策。
- **v2.2.0 及更早**（2026-09-28 起）：曾支持 EndNote / NoteExpress 多轨输出与文献导入文件生成，相关能力已在 v3.0.0 移除。Wiley a/b/c 后处理脚本 `wiley_abc_merge.py` 自 v2.2.0 起保留。
