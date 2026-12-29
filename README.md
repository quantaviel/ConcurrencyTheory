# 分支互模拟与停顿等价

CS7342 并行理论论文研读。两位讲者各用 9 分 30 秒，共 34 页，预留 1 分钟机动。第 17 页以基本算法的重复扫描问题收尾，第二位讲者从第 18 页的红色过渡页开始。

## 编译

使用 TeX Live 的 XeLaTeX、Fandol 字体和 latexmk。在仓库根目录运行以下命令即可生成两版 PDF。

```sh
latexmk
```

- [main.tex](main.tex) 生成放映版 `build/main.pdf`。顶部节名和圆点分别跳转到节首页和对应投影片。
- [speaker.tex](speaker.tex) 生成讲稿版 `build/speaker.pdf`。每页上方为投影片，下方为口述稿、时间、提示和出处。

在 presentations 工作区内可用 `latexmk -outdir=../../temp/stuttering-equivalence` 将编译产物放到临时目录。最终文件保存在 `outputs/`，分别命名为 `stuttering-equivalence.pdf` 和 `stuttering-equivalence-speaker.pdf`。

在 Overleaf 中上传源码包，选择 XeLaTeX，并将主文件设为 `main.tex` 或 `speaker.tex`。

## 编辑

| 文件 | 内容 |
| --- | --- |
| [main.tex](main.tex) | 封面、课程信息和正文顺序 |
| [preamble.tex](preamble.tex) | 主题设置、导航、页脚、数学符号和讲稿格式 |
| [slides/01-basic-refinement.tex](slides/01-basic-refinement.tex) | 第 1–17 页，基本概念和 $O(mn)$ 算法 |
| [slides/02-optimized-refinement.tex](slides/02-optimized-refinement.tex) | 第 18–34 页，$O(m\log n)$ 算法、复杂度分析和实验 |
| [figures/vending-machines.tex](figures/vending-machines.tex) | 饮料机、路径和稳定性的 TikZ 图 |
| [figures/six-states.tex](figures/six-states.tex) | 六状态例的 TikZ 图 |
| [sjtubeamer/](sjtubeamer/) | SJTUBeamer 主题、视觉素材和许可证 |

两版共用正文。每个 `frame` 中的 `\talk{讲者}{时间段}{口述稿}{提示}{出处}` 对应本页讲稿。

## 汇报安排

| 时间 | 页码 | 内容 |
| --- | --- | --- |
| 00:00–01:25 | 1–3 | 饮料机的分支行为、分支互模拟 |
| 01:25–04:40 | 4–9 | Kripke 结构、停顿等价、定理 7.4 与正反例 |
| 04:40–06:15 | 10–12 | 最粗稳定划分、块内路径与稳定性 |
| 06:15–07:50 | 13–15 | 饮料机的三轮细化与最终等价类 |
| 07:50–09:30 | 16–17 | 底状态、基本算法的正确性与复杂度 |
| 09:30–09:45 | 18 | 两位讲者交接，引出如何减少重复扫描 |
| 09:45–10:40 | 19–20 | 六状态例、星座与循环不变量 |
| 10:40–12:35 | 21–23 | 小分裂器与余集、两次细化、红蓝协程 |
| 12:35–14:55 | 24–27 | 新底状态的检测与分离、登记和回溯 |
| 14:55–15:35 | 28 | 定理 4.2 与算法的正确性证明 |
| 15:35–16:50 | 29–31 | 三个转移数组、区间划分与维护 |
| 16:50–17:50 | 32 | 摊还复杂度分析、第二次细化和复查的额外开销 |
| 17:50–18:25 | 33 | 定理 4.4 与总时间复杂度 |
| 18:25–19:00 | 34 | 分支互模拟的时间上界与 LTS 实验 |

## 资料与模板

- J. F. Groote, D. N. Jansen, J. J. A. Keiren, A. J. Wijs. [An O(m log n) Algorithm for Computing Stuttering Equivalence and Branching Bisimulation](https://doi.org/10.1145/3060140). ACM Transactions on Computational Logic 18(2), Article 13, 2017. 定义和算法编号均按期刊版。第 34 页选取表 I 的三组数据，单位和计时范围沿用原文。
- 中文文章《Stuttering Equivalence》。六状态例取自其中的 “Divergence-blind Stuttering Equivalence” 和“新的底状态”两节。
- 主题采用 [SJTUBeamer v3.2.1](https://github.com/sjtug/SJTUBeamer/releases/tag/v3.2.1)，配置为 `maxplus,miniframes,red`。SJTUG 主题代码的许可见 [sjtubeamer/LICENSE](sjtubeamer/LICENSE)。按上游说明，`sjtuvi.sty`、`sjtucover.sty` 及 `vi/` 的视觉素材版权归上海交通大学所有。
