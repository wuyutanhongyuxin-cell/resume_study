# 📄 学术简历（Academic Resume/CV）LaTeX 模板学习仓库

> **学习来源**：[CissyDuan/resume](https://github.com/CissyDuan/resume)（北京大学·段思雨的学术简历模板）
> **学习目标**：掌握 LaTeX 学术简历制作，为未来申请硕士/博士/学术岗位/国际认证做准备
> **适用人群**：SLP/语言学/NLP方向的本科生和研究生

---

## 🗂️ 仓库结构

```
resume_study/
├── README.md                  ← 你正在读的文件
├── template/                  ← 可直接复用的 LaTeX 简历模板
│   ├── main.tex               ← 主文件（入口，控制整体结构）
│   ├── settings.sty           ← 样式配置（字体、颜色、间距等）
│   ├── own-bib.bib            ← BibTeX 参考文献示例
│   └── content/               ← 模块化内容（各部分独立文件）
│       ├── education.tex      ← 教育经历
│       ├── research.tex       ← 研究经历
│       ├── publications.tex   ← 发表论文
│       └── skills.tex         ← 技能清单
├── examples/                  ← 填写示例（SLP方向）
│   └── slp-example.tex        ← 一份SLP方向学生的简历填写示例
├── docs/                      ← 学习文档
│   ├── latex-resume-guide.md  ← LaTeX 简历制作完整指南
│   └── bibtex-guide.md        ← BibTeX 引用格式速查
└── .gitignore                 ← Git 忽略 LaTeX 编译产物
```

---

## 🚀 快速开始

### 方法一：Overleaf 在线编辑（推荐新手）

1. 打开 [Overleaf](https://www.overleaf.com/)，注册/登录
2. 点击 **New Project → Upload Project**
3. 将 `template/` 文件夹打包为 `.zip` 上传
4. 编译器选择 **XeLaTeX**（支持中文）
5. 修改 `content/` 下的各模块文件，填入你的信息
6. 点击 **Recompile** 查看效果

### 方法二：本地编译

```bash
# 安装 TeX Live（macOS）
brew install --cask mactex

# 安装 TeX Live（Ubuntu/Debian）
sudo apt install texlive-full

# 编译
cd template/
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex   # 需要编译两到三次以生成正确的引用
```

---

## 📖 核心概念速查

### Resume vs CV vs 简历

| 术语 | 全称 | 长度 | 适用场景 |
|------|------|------|---------|
| **Resume** | Résumé（法语"摘要"） | 1-2页 | 求职（企业/机构），精简突出重点 |
| **CV** | Curriculum Vitae（拉丁语"人生历程"） | 不限，可以很长 | 学术申请（硕博/教职/基金），列出所有成果 |
| **简历** | — | 1页为佳 | 中国求职场景，通常指Resume |

**经验法则**：申请学术岗位/硕博→用CV；申请企业/机构岗位→用Resume。

### LaTeX 简历的优势

| 对比维度 | Word | LaTeX |
|---------|------|-------|
| 排版一致性 | 容易错位，不同电脑显示可能不同 | 像素级一致，PDF输出完全可控 |
| 学术气质 | 普通 | 一看就是"做学术的人" |
| 版本管理 | 难以追踪修改 | 纯文本文件，可用Git管理每次修改 |
| 参考文献 | 手动排版 | BibTeX自动格式化 |
| 学习曲线 | 低 | 中等（但一次学会终身受用） |

---

## 🧩 模板设计解析

### 模块化结构

段思雨的原始模板采用了**模块化设计**——简历的每个部分（教育、研究、发表等）放在 `content/` 下的独立文件中，然后在 `main.tex` 中用 `\input{}` 命令组装：

```latex
% main.tex 中的结构
\input{content/education}       % 教育经历
\input{content/research}        % 研究经历
\input{content/publications}    % 发表论文
\input{content/skills}          % 技能清单
```

**好处**：
- 修改某一部分时不会影响其他部分
- 可以根据不同申请场景，快速切换/增删模块
- 多人协作时减少合并冲突

### BibTeX 论文管理

学术CV中最重要的部分之一就是**发表论文列表**。用BibTeX管理论文引用，格式自动统一：

```bibtex
@inproceedings{your-paper-2025,
    title = "Your Paper Title Here",
    author = "Your Name and Coauthor Name",
    booktitle = "Proceedings of Some Conference",
    year = "2025",
    pages = "1--10"
}
```

详细用法见 → [`docs/bibtex-guide.md`](docs/bibtex-guide.md)

---

## 🎯 SLP/语言学方向简历要点

### 学术CV应包含的核心模块

| 模块 | 内容 | 重要性 |
|------|------|--------|
| **教育经历** | 学校、专业、GPA、相关课程 | ★★★★★ |
| **研究经历** | 项目名称、导师、你的角色、方法、成果 | ★★★★★ |
| **发表论文** | 期刊/会议论文、工作论文 | ★★★★★ |
| **临床实习** | 实习机构、服务对象、小时数（SLP特色） | ★★★★ |
| **技能清单** | 编程语言、临床工具、语言能力 | ★★★★ |
| **获奖荣誉** | 奖学金、竞赛、学术荣誉 | ★★★ |
| **学术服务** | 审稿、学术会议组织、助教 | ★★★ |
| **专业认证** | CISHA、CCC-SLP等（如有） | ★★★★ |

### SLP方向的差异化技能展示

```
技能清单建议分层展示：

临床技能
├── 构音/语音评估与治疗
├── 语言发育迟缓干预
├── 吞咽障碍评估（如有）
└── AAC（辅助沟通系统）使用

技术技能
├── 编程：Python, R
├── NLP工具：Praat, SpeechBrain, BERT
├── 数据分析：SPSS, Excel
└── 临床系统：FHIR（如有）

语言能力
├── 普通话（母语）
├── 英语（学术读写/口语水平）
└── 其他方言/语言
```

---

## 📚 延伸学习资源

| 资源 | 链接 | 说明 |
|------|------|------|
| Overleaf LaTeX教程 | [overleaf.com/learn](https://www.overleaf.com/learn) | 最友好的LaTeX入门教程 |
| Awesome-CV模板 | [github.com/posquit0/Awesome-CV](https://github.com/posquit0/Awesome-CV) | GitHub上最流行的LaTeX简历模板 |
| LaTeX简历模板集合 | [latextemplates.com](https://www.latextemplates.com/cat/curricula-vitae) | 多种风格的CV模板 |
| BibTeX格式参考 | [bibtex.com](https://www.bibtex.com/) | BibTeX各类型条目的格式规范 |

---

## 📝 原始模板来源与致谢

本仓库的模板结构参考自 [CissyDuan/resume](https://github.com/CissyDuan/resume)（段思雨，北京大学数字人文中心）。段思雨的研究方向为NLP与数字人文交叉，代表工作包括：

- **Evol平台**：古籍定量分析在线平台（*Humanities and Social Sciences Communications*, 2024）
- **MMRM**：多模态多任务古文字修复模型（*LREC-COLING 2024*）
- **Query-Variant AD**：知识增强的搜索广告文案生成（*CIKM 2021*）

---

## ⚖️ License

本仓库的模板文件为学习用途，基于公开的LaTeX模板结构改编，可自由使用和修改。
