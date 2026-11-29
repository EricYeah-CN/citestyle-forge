# 引文格式识别与样本解析规范（服务于 CSL 样式生成）

## 一、常见引用格式快速识别表

| 格式 | 关键特征 | 示例（期刊文章） |
|------|---------|-----------------|
| **GB/T 7714（顺序编码制）** | 方括号编号 `[1]`；中文文献标注 `[J]`（期刊）`[M]`（专著）`[C]`（会议）`[D]`（学位论文）`[N]`（报纸）`[S]`（标准）`[P]`（专利）`[EB/OL]`（电子资源）；年份后逗号接卷(期) | `[1] 张三, 李四. 论文标题[J]. 中国科学, 2023, 12(3): 45-52.` |
| **GB/T 7714（著者-出版年制）** | 无编号，括号年份 `(2023)` | `张三, 李四, 2023. 论文标题. 中国科学 12(3), 45-52.` |
| **APA (7th)** | 括号年份、作者 `Family, F. F.`、期刊斜体、卷(期)斜体加粗混合、DOI 以 `https://doi.org/` 开头 | `Smith, J. A., & Doe, B. C. (2023). Article title. Journal Name, 12(3), 45–52. https://doi.org/10.xxxx/xxxx` |
| **MLA (9th)** | 无年份前置、页码在末尾、期刊名斜体、卷.期格式 `vol, no. issue` | `Smith, John A., and Bob C. Doe. "Article Title." Journal Name, vol. 12, no. 3, 2023, pp. 45–52.` |
| **Chicago (Notes-Bibliography)** | 标题带引号、出版地: 出版社, 年份 | `Smith, John A. "Article Title." *Journal Name* 12, no. 3 (2023): 45–52.` |
| **Vancouver / AMA** | 上标或方括号编号、期刊缩写、无 DOI、页码 `:P-P.` | `1. Smith JA, Doe BC. Article title. J Name. 2023;12(3):45-52.` |
| **IEEE** | 方括号编号 `[1]`、作者缩写 `J. A. Smith`、标题带引号、卷/期/页用缩写词 `vol., no., pp.` | `[1] J. A. Smith and B. C. Doe, "Article title," J. Name, vol. 12, no. 3, pp. 45–52, 2023.` |
| **ACS** | 斜体期刊缩写、年份加粗、`DOI: 10.xxx` | `Smith, J. A.; Doe, B. C. Article Title. *J. Name* **2023**, *12*, 45–52. DOI: 10.xxxx/xxxx.` |
| **Harvard / Elsevier 著者-出版年** | `(2023)` 年份、`pp.` 页码、`doi:` 小写 | `Smith, J.A., Doe, B.C., 2023. Article title. J. Name 12 (3), 45–52. doi:10.xxxx/xxxx.` |
| **Springer 基础样式（编号制）** | 类似 IEEE 但无引号或结构稍异 | `1. Smith JA, Doe BC (2023) Article title. J Name 12:45–52` |
| **Science China Press 系** | 裸数字编号（无方括号无句点）、作者 `Family Initials`、年份在刊名后、卷后冒号接页码 | `1 Yu Y, Nakano M. Article title. Nature, 2003, 425: 145` |
| **Nature / Science 系** | 上标编号、期刊名加粗、卷加粗、无期号 | `Smith, J. A. & Doe, B. C. Article title. *J. Name* **12**, 45–52 (2023).` |
| **RSC 系（Chem. Soc. Rev. / Chem. Sci. / CrystEngComm 等）** | 顺序编号（无方括号或带句点）、末位作者前用 `and`、期刊缩写斜体、无标题、`年, 卷, 页码` | `1 K. N. Kim, Q. Y. Huang and C. L. Lei, Pest Manage. Sci., 2019, 75, 3135–3143.` |
| **CCS Chemistry / Science China Press 变体** | 编号 `14.`（数字+句点）、作者姓在前缩写后置且用 `; ` 分隔、有标题、CASSI 缩写斜体、年份加粗、卷正体、全页码 en dash、禁止 et al. | `14. Wang, X.-Y.; Zhu, J. Article title. Inorg. Chem. 2019, 58, 5980–5987.` |
| **Wiley 化学系（Angew. Chem. / Chem. Eur. J.）** | 方括号编号 `[1]`、作者缩写前置且末位作者后接逗号、无标题、年份加粗、卷斜体、无期号无 DOI、e-locator 常见；一个编号下可用 `a) b) c)` 合并多篇 | `[2] a) Y.-J. Ma, J.-J. Shi and Z.-Q. Liu, *Angew. Chem., Int. Ed.* **2023**, *62*, e202217054; b) ...` |
| **Wiley Advanced 系（Adv. Mater. / Adv. Opt. Mater. / Adv. Funct. Mater.）** | 方括号编号、同样省略标题与 DOI、年份紧随期刊缩写、卷后接文章号 | `[6] X. Zhang, Y. Li, *Adv. Mater.* **2019**, *31*, 1804540.` |

识别要点：
1. 先看编号方式：方括号 `[1]` / 上标 / 数字+句点 `14.` / 无编号（著者-出版年制）。
2. 看中文文献标识 `[J]/[M]/[C]` → GB/T 7714。
3. 看作者顺序：`J. Xu, W. Zhong` 缩写前置 → Wiley/ACS 系；`Wang, X.-Y.; Zhu, J.` 姓在前 → CCS/RSC 系。
4. 看年份位置：开头括号 → APA/Harvard；末尾 → IEEE/Nature。
5. 看缩写词：`vol./no./pp.` → IEEE；`J. Name.` → Vancouver。
6. 看有无人名后的文章标题：RSC/Wiley 化学系通常无标题。
7. 期刊正文首页的"参考文献格式说明"(Guide for Authors / 投稿须知) 若可见，直接以其为准。
8. **文内引用的基线位置（上标/行内）必须单独看正文截图**，不能从参考文献表推出。

## 二、文献类型判定（GB/T 标识 → CSL type）

| GB/T 标识 | CSL type | 说明 |
|-----------|-----------|------|
| `[J]` | article-journal | 期刊文章 |
| `[M]` | book | 专著 |
| `[G]` | book | 汇编 |
| `[C]` | paper-conference | 会议论文集 |
| `[D]` | thesis | 学位论文（institution = 授予单位）|
| `[N]` | article-newspaper | 报纸文章 |
| `[S]` | standard | 标准（标准号放 note 或 title 后）|
| `[P]` | patent | 专利 |
| `[R]` | report | 报告 |
| `[EB/OL]` `[J/OL]` | webpage / preprint | 电子资源 / 网络优先出版 |
| arXiv / bioRxiv / SSRN | preprint | 预印本 |

西文格式无类型标识时按结构判定：有 journal + vol + pages → article-journal；有 publisher + address 无卷期 → book；有 "In:" 或 "eds." → chapter；有 "Proc."/"Conference"/"Symposium" → paper-conference；有 "Ph.D./Master thesis/dissertation" → thesis；有 URL 无卷期 → webpage。

## 三、样本解析注意事项（高优先级）

1. **去掉排版噪声**：`<b> <i> <sup>` 标签、DOI 超链接文字、上下标标记、多余空格和换行，在提取样式特征前清除。
2. **作者完整列表**：不要截断 `et al.` / `等`，从原文尽力恢复全部作者；无法恢复时在交付说明中注明 "原文献以 et al. 截断"。
3. **中文作者**：`张三` → family=`张`, given=`三`；复姓（欧阳、司马、诸葛、上官、司徒）→ family=复姓。
4. **西方作者**：`Smith, J. A.` → family=`Smith`, given=`J. A.`；`J. A. Smith` → family=`Smith`, given=`J. A.`；`P. K. Chu` → family=`Chu`, given=`P. K.`。
5. **页码**：保留起止页 `45-52`；单页/e-locator（`e202309066`）原样保留。注意区分 hyphen `-` 与 en dash `–`，两者在不同样式族中各有可能。
6. **DOI**：统一去掉 `https://doi.org/` 与 `doi:` 前缀，只留 `10.xxxx/xxxx`。
7. **年份**：只保留 4 位年份数字。
8. **无法确定的字段**：宁缺毋滥，置空，不要臆造（尤其是卷、期、页码）。
9. **逐条对应**：输出条目顺序与原文编号顺序一致，便于用户核对。
10. **期刊自家样式的固有省略**：RSC / Wiley 化学系样式本身不著录文章标题与 DOI，此时标题/DOI 缺失属正常，不要视为提取失败，也不必补造。
11. **合并编号（a/b/c 子条目）**：Wiley 系常见 `[2] a) ...; b) ...; c) ...` 一个编号合并多篇文献。按独立条目理解，顺序保持原编号内顺序，并在交付说明中标注原编号（如 `[25]a`）；合并排版走 `wiley_abc_merge.py` 后处理。
12. **软件引用**（Gaussian、CrystalExplorer 等）：type 按最接近的判（report/book），作者保留原文所列，版本号在交付说明中注明。
13. **Nature 系 et al. 截断**：Nature 系正文样式只印首作者+et al.，样式只需按首作者处理，并在交付说明中注明"原文以 et al. 截断"。
