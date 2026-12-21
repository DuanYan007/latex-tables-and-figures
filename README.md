# LaTeX Tables and Figures

**English** · [简体中文](README.zh-CN.md)

Copy-ready LaTeX templates for presenting experimental results in papers and reports. Each template includes a standalone TeX file and a rendered preview.

## Table 1 · Grouped benchmark results

This template compares methods across three benchmarks and three models. Bold and underlined scores mark the best and second-best results in each column. Blue and orange cells show gains and losses relative to the baseline method, with differences in percentage points. The example uses synthetic scores.

![Grouped benchmark table with baseline differences](tables/grouped-benchmark-table/preview.png)

[LaTeX source](tables/grouped-benchmark-table/main.tex) · [Full-size preview](tables/grouped-benchmark-table/preview.png)

## Use the template

Download the TeX file, replace the example labels and values, and compile it locally. The template uses the LaTeX packages `geometry`, `xcolor`, `booktabs`, `multirow`, and `adjustbox`.

```sh
cd tables/grouped-benchmark-table
pdflatex main.tex
```

## License

The templates and previews are distributed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).
