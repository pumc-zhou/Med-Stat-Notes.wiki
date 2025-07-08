Welcome to the Med-Stat-Notes wiki!

我将会按照如下目录构建这 wiki（来着 ChatGPT 的建议），缓慢完善中。

```hash
Home
├── Getting Started
│   ├── Installation
│   ├── System Requirements
│   └── First Render Example
├── Usage
│   ├── How to Write QMD
│   ├── Common Chunk Options
│   ├── Troubleshooting
│   └── FAQ
├── Advanced
│   ├── SAS Integration
│   ├── R Integration
│   ├── Stata Integration
│   └── Custom Themes
├── Development
│   ├── Repo Structure
│   ├── Contribution Guide
│   ├── Release Process
│   └── Changelog
```


本手册旨在帮助用户快速掌握 Quarto 的安装、使用与进阶技巧，特别适用于统计、数据科学及多语言集成场景。

## **Getting Started**

### **Installation**

Quarto 支持 Windows、macOS 与 Linux，可通过官网下载或使用包管理器安装。例如：

* Windows：可直接下载 `.exe` 安装程序
* macOS：支持 Homebrew，命令为 `brew install quarto`
* Linux：可使用 `.deb`、`.rpm` 安装包，或通过 `conda` 安装

安装后，可通过终端输入 `quarto check` 检查环境。

### **System Requirements**

* 操作系统：Windows 10 及以上，macOS Catalina 及以上，主流 Linux 发行版
* 建议内存：≥ 4GB
* Quarto 可与 R、Python、Julia、SAS、Stata 等工具集成。若需使用特定语言，需额外安装对应软件及环境。

例如：

* R ≥ 4.0
* Python ≥ 3.8
* SAS ≥ 9.4
* Stata ≥ 15

### **First Render Example**

安装完成后，可在终端执行：

```bash
quarto create-project myproject
cd myproject
quarto render
```

也可以新建一个 `.qmd` 文件，内容如下：

```markdown
	---
	title: "Hello Quarto"
	format: html
	---
	```{r}
	summary(cars)
	```
```

再执行 `quarto render`，即可生成 HTML 页面。

## **Usage**

### **How to Write QMD**

QMD (Quarto Markdown) 文件是 Quarto 的核心，支持以下特点：

- YAML 区块用于设置文档元信息，如 `title`、`format`
- 支持 Markdown 语法
- 支持代码块，语法如：
  
```
	```{r}
	summary(cars)
	```
```

- 支持多语言内嵌，例如 R、Python、SAS、Stata
- 可在代码块里设定参数，如 `echo`、`eval`


### **Common Chunk Options**

在 QMD 中，可对代码块设置多种参数，常用选项包括：

- `echo`：是否显示代码（如 `echo: false`）
- `eval`：是否执行代码（如 `eval: false`）
- `warning`、`message`：控制警告与信息输出
- `results`：控制结果呈现方式，如 `asis`、`hide`
- `fig-cap`：设置图标题
- `engine`：指定执行代码的语言，例如 `{stata}`、`{sas}`

例如：

```markdown
	```{python}
	#| echo: true

	import numpy as np
	np.mean([1, 2, 3])
	```
```

### **Troubleshooting**

常见问题及解决方法：

- 渲染报错 `Unable to run notebook`：
  - 检查 Python/R/SAS/Stata 是否正确安装
  - 确保路径无中文或空格
- SAS Chunk 无法运行：
  - 检查 SAS 许可
  - 确认 quarto.yaml 中已正确设置 engine 路径
- 图像不显示：
  - 检查代码块是否设置 `eval: false` 或 `results: hide`
- 渲染速度慢：
  - 可分块调试，或仅渲染部分章节测试

### **FAQ**

**Q：Quarto 是否支持多语言混用？**  
A：支持，可在同一个 QMD 中混合 Python、R、SAS、Stata 等。

**Q：Stata、SAS 可以在 Quarto 中直接运行吗？**  
A：可以，但需确保本地已安装相应软件，并在环境变量中配置路径。

**Q：如何自定义输出格式？**  
A：通过 YAML 中的 `format` 设置，例如 `format: pdf` 或自定义模板。

## **Advanced**

### **SAS Integration**

在 Quarto 中，可通过 `{sas}` chunk 执行 SAS 代码。常见步骤：

- 确认本机已安装 SAS
- 在 YAML 中指定 engine，如：

```yml
  engine:
    sas:
      command: "sas"
```

- 编写代码块：


```{python}
%%SAS
proc means data=sashelp.class;
run;
```

输出通常以文本形式嵌入 HTML。


### **R Integration**

R 是 Quarto 的核心语言之一：

* 确保已安装 R
* 可在 chunk 中直接书写 R 代码
* 可用 `knitr` 选项控制输出

例如：

```markdown
	```{r}
	summary(cars)
	```
```

R chunk 可与 Python、SAS 等混合。

### **Stata Integration**

Stata 在 Quarto 中的支持流程：

- 安装 Stata 并配置环境变量
- 在 YAML 中添加 engine 配置
- 写 Stata chunk，如：

```markdown
	```{Python}
	%%stata
	sysuse auto
	summarize
	```
```

输出结果将内嵌在生成的文档中。


### **Custom Themes**

Quarto 支持自定义主题，可修改以下元素：

- 字体、颜色、字号
- 页眉页脚
- 代码高亮风格
- 封面、Logo

可通过 `theme` 参数或自定义 CSS 文件实现：

```yaml
format:
  html:
    theme: cosmo
```

或者使用 CSS：

```yaml
format:
  html:
    css: styles.css
```


## **Development**

### **Repo Structure**

若计划将 Quarto 项目托管于 GitHub，常用结构如下：

```
myproject/
├── _quarto.yml
├── index.qmd
├── about.qmd
├── styles/
├── images/
├── data/
└── .github/
```

* `_quarto.yml`：全局配置文件
* `.qmd` 文件：各章节或页面
* `.github/`：GitHub Actions 流程配置


### **Contribution Guide**

若是多人合作：

* 建议使用 Git 分支管理
* 编写贡献规范，如：

  * 分支命名规则（如 `feature/xxx`）
  * PR 模板
* 确保格式统一，可在 repo 中配置 `.editorconfig` 或格式化工具

### **Release Process**

典型流程：

1. 完成开发
2. 本地测试渲染
3. 更新 `CHANGELOG`
4. Tag 新版本号
5. 推送至 GitHub
6. 若托管 GitHub Pages，可自动部署


### **Changelog**

可维护 `CHANGELOG.md` 记录版本历史。例如：

```
## [1.1.0] - 2025-07-01
### Added
- 新增 SAS 集成示例
- 支持自定义 CSS 主题

### Fixed
- 修复 Stata chunk 执行失败的问题
```
