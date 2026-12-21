# LaTeX 实验表格与图形模板

[English](README.md) · **简体中文**

适用于论文和报告的 LaTeX 实验结果模板。每个模板都提供可独立编译的 TeX 源文件和渲染预览。

## 表 1 · 分组基准测试结果

该模板比较多种方法在三组基准测试、三个模型上的表现。每列的最高分用粗体标出，第二高分用下划线标出。蓝色和橙色分别表示高于和低于基线方法，下标给出相差的百分点。表格使用合成示例数据。

![带基线差值的分组基准测试表格](tables/grouped-benchmark-table/preview.png)

[LaTeX 源码](tables/grouped-benchmark-table/main.tex) · [查看原尺寸预览](tables/grouped-benchmark-table/preview.png)

## 使用方法

下载 TeX 源文件，替换示例名称和数值，再在本地编译。模板依赖 `geometry`、`xcolor`、`booktabs`、`multirow` 和 `adjustbox`。

```sh
cd tables/grouped-benchmark-table
pdflatex main.tex
```

## 许可证

模板和预览图使用 [MIT + NO CLAUDE（MITNC-1.0）许可证](LICENSE)。
