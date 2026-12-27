# Stuttering 等价与分支双模拟

这份并发理论汇报共 25 页，预计用时 18 分钟，另留 2 分钟机动。第一位讲者在第 9 页末提出问题，翻到第 10 页交接。第二位讲者用 15 秒回应，再从第 11 页开始介绍星座。每页的口述稿、控时提示和文献出处都写在对应的 Beamer 备注里。

| 时间 | 页码 | 内容 | 源文件 |
| --- | --- | --- | --- |
| 00:00–04:15 | 1–5 | 观察与选择、dbs、发散、分支双模拟 | `part1.tex` |
| 04:15–08:30 | 6–9 | 稳定性、两轮分裂、基本算法的正确性与复杂度 | `part1.tex` |
| 08:30–08:45 | 10 | 两位讲者交接，回顾分出一个状态后的变化 | `part2.tex` |
| 08:45–09:55 | 11–12 | 星座与块、循环不变量 | `part2.tex` |
| 09:55–12:05 | 13–15 | 小分裂器与余集、红蓝协程及六状态例 | `part2.tex` |
| 12:05–14:45 | 16–19 | 旧结论失效、新底状态的检测与分离、局部复查 | `part2.tex` |
| 14:45–15:20 | 20 | 定理 4.2 与算法的正确性证明 | `part2.tex` |
| 15:20–16:00 | 21–22 | 三个转移数组与区间划分 | `part2.tex` |
| 16:00–16:35 | 23 | 数据结构的维护 | `part2.tex` |
| 16:35–17:20 | 24 | 定理 4.4 与摊还分析 | `part2.tex` |
| 17:20–18:00 | 25 | 分支双模拟的时间上界与 LTS 实验 | `part2.tex` |

正文分为六节。投影版顶部的节名可跳到该节首页，圆点可跳到对应的投影片，实心圆点表示当前页。封面计入总页数，不占用导航圆点。讲者版保留相同的进度显示，文献出处列在每页的讲稿下方。

## 编译和编辑

用 XeLaTeX 编译。投影版入口为 `main.tex`，讲者版入口为 `speaker.tex`。讲者版每页上方是对应投影片，下方是讲稿。讲者姓名尚未提供，封面仅列论文作者。需要添加汇报人时可在 `main.tex` 的 `\date` 处替换课程说明。

```sh
latexmk -xelatex main.tex
latexmk -xelatex speaker.tex
```

在 Overleaf 中上传源码包，选择 XeLaTeX，然后指定相应入口。中文使用 TeX Live 自带的 Fandol 字体。六状态图及其分裂过程由 `graph.tex` 统一绘制，所有状态、转移和标记均可编辑。

## 资料与模板

- J. F. Groote, D. N. Jansen, J. J. A. Keiren, A. J. Wijs. [An O(m log n) Algorithm for Computing Stuttering Equivalence and Branching Bisimulation](https://doi.org/10.1145/3060140). ACM Transactions on Computational Logic 18(2), Article 13, 2017. 定义和算法编号均按期刊版。第 25 页选取表 I 的三组数据，单位和计时范围沿用原文。
- 中文文章《Stuttering Equivalence》。六状态例取自其中的 “Divergence-blind Stuttering Equivalence” 和“新的底状态”两节。
- 使用 [SJTUBeamer v3.2.1](https://github.com/sjtug/SJTUBeamer/releases/tag/v3.2.1) 发布包中的主题和视觉素材，配置为 `maxplus,miniframes,red`。保留上游文件及版权声明。SJTUG 主题代码的许可见 `LICENSE-SJTUBeamer`。按上游说明，`sjtuvi.sty`、`sjtucover.sty` 及 `vi/` 的视觉素材版权归上海交通大学所有。
