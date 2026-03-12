# LaTeX 学术简历制作完整指南

> 本文档面向零基础用户，从安装到编译到定制，手把手教你用LaTeX制作学术简历。

---

## 一、为什么用LaTeX写简历？

LaTeX（发音"拉泰克"或"莱泰克"）是学术界的标准排版工具。用LaTeX写简历有几个好处：

- **排版精确**：不会像Word那样"差一点点就错位"
- **格式一致**：同一模板生成的PDF，在任何电脑上看都一样
- **学术信号**：用LaTeX本身就暗示"这个人懂技术"（在CS/NLP圈子里尤其加分）
- **版本管理**：纯文本文件，可以用Git追踪每次修改

---

## 二、安装与环境

### 方案A：Overleaf（推荐新手）

直接用浏览器，不需要安装任何东西：
1. 打开 https://www.overleaf.com/
2. 注册账号（免费版足够用）
3. 上传模板文件，选择XeLaTeX编译器
4. 开始编辑

### 方案B：本地安装

| 系统 | 安装命令 |
|------|---------|
| macOS | `brew install --cask mactex` |
| Ubuntu | `sudo apt install texlive-full` |
| Windows | 下载 [TeX Live](https://tug.org/texlive/) 或 [MiKTeX](https://miktex.org/) |

编辑器推荐：VS Code + LaTeX Workshop 插件

---

## 三、编译流程

```bash
# 第一次编译（生成基本结构）
xelatex main.tex

# 如果用了BibTeX引用，需要额外步骤：
biber main        # 处理参考文献（如果用biblatex）
# 或
bibtex main       # 处理参考文献（如果用传统bibtex）

# 再编译两次（解析交叉引用）
xelatex main.tex
xelatex main.tex
```

**为什么要编译多次？** LaTeX是"两遍编译"的设计——第一遍收集信息（页码、引用编号等），第二遍才能正确渲染。涉及参考文献时需要三遍。

---

## 四、模板结构解析

```
main.tex          ← 主文件，定义文档结构
    │
    ├── settings.sty   ← 样式配置（字体、颜色、自定义命令）
    │
    ├── content/
    │   ├── education.tex      ← \cvsection{Education}
    │   ├── research.tex       ← \cvsection{Research}
    │   ├── publications.tex   ← \cvsection{Publications}
    │   └── skills.tex         ← \cvsection{Skills}
    │
    └── own-bib.bib    ← 论文引用库（可选）
```

**核心设计原则**：内容和样式分离。`settings.sty` 管"长什么样"，`content/*.tex` 管"写什么"。

---

## 五、常用LaTeX命令速查

| 命令 | 效果 | 示例 |
|------|------|------|
| `\textbf{text}` | **加粗** | `\textbf{GPA: 3.8}` |
| `\textit{text}` | *斜体* | `\textit{Nature}` |
| `\href{url}{text}` | 超链接 | `\href{https://github.com}{GitHub}` |
| `\begin{itemize}` | 无序列表 | 配合 `\item` 使用 |
| `\vspace{6pt}` | 垂直间距 | 调整段落间距 |
| `\hfill` | 右对齐 | `学校名 \hfill 时间` |
| `\\` | 换行 | 在当前段落内换行 |
| `%` | 注释 | `% 这行不会显示` |

---

## 六、定制技巧

### 换主题色

在 `settings.sty` 中修改：
```latex
\definecolor{primary}{HTML}{2E5090}  % 改这里的色值
```

### 换字体

```latex
\setmainfont{Palatino}  % 或 Garamond, Calibri, Arial 等
```

### 添加照片

```latex
\includegraphics[width=2.5cm]{photo.jpg}
```

### 调整页面边距

```latex
\usepackage[left=2cm, right=2cm, top=2cm, bottom=2cm]{geometry}
```

---

## 七、常见编译错误与解决

| 错误信息 | 原因 | 解决方法 |
|---------|------|---------|
| `Font xxx not found` | 系统没有该字体 | 换一个字体或安装对应字体 |
| `Undefined control sequence` | 命令拼写错误或缺少包 | 检查拼写，确认 `\usepackage` |
| `Missing $ inserted` | 数学模式问题（如下划线`_`） | 用 `\_` 代替 `_` |
| `File xxx.sty not found` | 缺少LaTeX包 | 安装完整版TeX Live |
| 中文显示为方块 | 字体不支持中文 | 确认使用XeLaTeX编译+xeCJK包 |
