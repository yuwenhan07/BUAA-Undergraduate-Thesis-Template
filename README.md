# 北京航空航天大学本科毕业设计模板

本仓库分支用于展示和整理北京航空航天大学本科毕业设计相关模板，覆盖开题报告、中期报告和毕业论文三个阶段，并同时提供 Word 与 LaTeX 两种版本。

本分支仅作为模板展示与排版参考，不包含具体课题内容或个人信息。实际使用时请根据学院、专业和当年毕业设计要求自行填写与调整。


## 模板内容

### Word 模板

`Word/` 目录提供三个 Word 文件：

- `Word/开题报告.doc`
- `Word/中期报告.doc`
- `Word/北航本科生论文模板.docx`

这些文件可用于直接编辑，也可作为核对 LaTeX 模板版式的参考。

### 开题报告 LaTeX 模板

`Research-Proposal/` 目录提供开题报告 LaTeX 模板。

主要文件：

- `Research-Proposal/main.tex`：主编译入口。
- `Research-Proposal/data/info.tex`：封面信息。
- `Research-Proposal/data/content.tex`：正文内容。
- `Research-Proposal/data/bibs.bib`：BibTeX 参考文献库。
- `Research-Proposal/data/reference.tex`：参考文献输出。

### 中期报告 LaTeX 模板

`Midterm-Report/` 目录提供中期报告 LaTeX 模板。

主要文件：

- `Midterm-Report/main.tex`：主编译入口。
- `Midterm-Report/data/info.tex`：封面信息。
- `Midterm-Report/data/content.tex`：正文内容。
- `Midterm-Report/data/bibs.bib`：BibTeX 参考文献库。
- `Midterm-Report/data/reference.tex`：参考文献输出。

### 毕业论文 LaTeX 模板

`Final-Report/` 目录提供本科毕业论文 LaTeX 模板。

主要文件：

- `Final-Report/sample-bachelor.tex`：主编译入口。
- `Final-Report/sample-bachelor.pdf`：示例 PDF。
- `Final-Report/buaathesis.cls`：论文模板类文件。
- `Final-Report/data/com_info.tex`：学院、专业、题目、作者、导师、日期、关键词等信息。
- `Final-Report/data/bachelor/bachelor_info.tex`：班级、学号、单位代码、论文时间等本科生信息。
- `Final-Report/data/bachelor/assign.tex`：任务书信息。
- `Final-Report/data/abstract.tex`：中英文摘要。
- `Final-Report/data/chapter*.tex`：正文各章节。
- `Final-Report/data/conclusion.tex`：结论。
- `Final-Report/data/reference.tex` 与 `Final-Report/data/bibs.bib`：参考文献。
- `Final-Report/data/bachelor/acknowledgement.tex`：致谢。
- `Final-Report/data/appendix*.tex`：附录。

## 编译环境

建议使用 TeX Live 或 MacTeX，并使用 XeLaTeX 编译。模板中使用了中文字体、`ctex`、`fontspec`、`natbib`、`gbt7714` 等宏包。

仓库在 `Final-Report/font/` 中包含部分字体文件：

- `SimSun.ttc`
- `SimHei.ttf`
- `STKaiti.TTF`
- `TimesNewRoman.ttf`

开题报告和中期报告模板会引用 `../Final-Report/font/` 下的字体文件，因此建议保持当前目录结构不变。

## 编译方式

### 开题报告

```bash
cd Research-Proposal
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

### 中期报告

```bash
cd Midterm-Report
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

### 毕业论文

```bash
cd Final-Report
xelatex sample-bachelor.tex
bibtex sample-bachelor
xelatex sample-bachelor.tex
xelatex sample-bachelor.tex
```

如果本地安装了 `latexmk`，也可以使用：

```bash
latexmk -xelatex main.tex
latexmk -xelatex sample-bachelor.tex
```

## 使用建议

1. 使用 Word 模板前，先确认学院是否对格式、页边距、字体、封面字段有额外要求。
2. 使用 LaTeX 模板前，先填写 `data/info.tex` 或 `data/com_info.tex` 中的基本信息。
3. 正文内容主要在 `data/content.tex`、`data/chapter*.tex`、`data/abstract.tex`、`data/conclusion.tex` 中维护。
4. 提交前建议检查是否仍存在占位内容。

可使用以下命令快速查找常见占位文本：

```bash
rg "xxx|待补充|毕业论文标题|\\(姓名\\)|\\(学号\\)|\\(学院名\\)|\\(专业名\\)"
```

## 说明

- 开题报告与中期报告 LaTeX 模板根据 Word 模板进行复刻。
- 毕业论文 LaTeX 模板基于 BUAAthesis 相关模板整理，协议说明见 `Final-Report/LICENSE`。
- 本仓库模板仅供参考，最终格式请以北京航空航天大学及所在学院当年发布的毕业设计要求为准。
