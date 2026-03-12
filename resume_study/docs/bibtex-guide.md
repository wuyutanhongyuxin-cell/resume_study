# BibTeX 引用格式速查指南

> 管理学术论文引用的标准工具。写论文和做简历时都会用到。

---

## 一、BibTeX 是什么？

**通俗理解**：BibTeX就是一个"论文信息数据库"。你把每篇论文的标题、作者、年份等信息按固定格式存在 `.bib` 文件里，LaTeX 编译时会自动帮你排版成规范的引用格式。

**好处**：写一次，到处用。同一个 `.bib` 文件可以在论文、简历、报告中复用，格式自动统一。

---

## 二、常用条目类型

### 期刊论文（Journal Article）

```bibtex
@article{garg2018word,
    author  = {Garg, Nikhil and Schiebinger, Londa and Jurafsky, Dan and Zou, James},
    title   = {Word embeddings quantify 100 years of gender and ethnic stereotypes},
    journal = {Proceedings of the National Academy of Sciences},
    volume  = {115},
    number  = {16},
    pages   = {E3635--E3644},
    year    = {2018},
    doi     = {10.1073/pnas.1720347115}
}
```

### 会议论文（Conference Paper）

```bibtex
@inproceedings{devlin2019bert,
    author    = {Devlin, Jacob and Chang, Ming-Wei and Lee, Kenton and Toutanova, Kristina},
    title     = {BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding},
    booktitle = {Proceedings of NAACL-HLT 2019},
    pages     = {4171--4186},
    year      = {2019}
}
```

### 书籍（Book）

```bibtex
@book{jurafsky2024slp,
    author    = {Jurafsky, Daniel and Martin, James H.},
    title     = {Speech and Language Processing},
    edition   = {3rd},
    publisher = {Pearson},
    year      = {2024}
}
```

### 硕/博士论文

```bibtex
@mastersthesis{zhang2025thesis,
    author = {Zhang, San},
    title  = {AI-Assisted Speech-Language Assessment: A Multimodal Approach},
    school = {Shanghai Jiao Tong University},
    year   = {2025}
}
```

### 预印本 / 网页 / 其他

```bibtex
@misc{liu2019roberta,
    author = {Liu, Yinhan and Ott, Myle and Goyal, Naman and others},
    title  = {RoBERTa: A Robustly Optimized BERT Pretraining Approach},
    year   = {2019},
    eprint = {1907.11692},
    archiveprefix = {arXiv}
}
```

---

## 三、字段含义速查

| 字段 | 含义 | 必填？ |
|------|------|--------|
| `author` | 作者（姓, 名 格式，多人用 `and` 连接） | 是 |
| `title` | 论文/书籍标题 | 是 |
| `year` | 发表年份 | 是 |
| `journal` | 期刊名（@article用） | 视类型 |
| `booktitle` | 会议名（@inproceedings用） | 视类型 |
| `volume` | 卷号 | 否 |
| `number` | 期号 | 否 |
| `pages` | 页码（用 `--` 表示范围） | 否 |
| `publisher` | 出版社 | 否 |
| `doi` | DOI编号 | 推荐 |
| `url` | 链接地址 | 否 |

---

## 四、如何快速获取BibTeX条目

不需要手写——大多数学术网站都提供一键导出：

| 来源 | 操作 |
|------|------|
| **Google Scholar** | 搜索论文 → 点"引用"(Cite) → 选BibTeX |
| **ACL Anthology** | 论文页面 → 点"Cite" → 复制BibTeX |
| **arXiv** | 论文页面 → "Export BibTeX Citation" |
| **Semantic Scholar** | 论文页面 → "Cite" → BibTeX |
| **DOI** | 访问 `https://doi.org/你的DOI` → 导出引用 |

---

## 五、在LaTeX中使用BibTeX

### 传统方式（bibtex）

```latex
% 在文档末尾
\bibliographystyle{plain}  % 引用格式：plain, abbrv, unsrt, alpha
\bibliography{own-bib}     % 指向你的.bib文件（不写扩展名）
```

### 现代方式（biblatex + biber）

```latex
% 在导言区
\usepackage[style=numeric, sorting=ydnt]{biblatex}
\addbibresource{own-bib.bib}

% 在文档末尾
\printbibliography[title={Publications}]
```

**sorting选项**：
- `nty` = 按姓名→标题→年份（默认）
- `ydnt` = 按年份降序→姓名→标题（简历推荐，最新论文在最前）
- `none` = 按引用顺序
