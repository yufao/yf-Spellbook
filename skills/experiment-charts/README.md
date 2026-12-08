# Experiment Charts

用真实实验数据制作可复现的统计图，重点支持分组柱状图、横向堆叠条形图、成本—效果散点图、热力图和雷达图。图型决定表达关系；样式代号决定视觉处理，可以与配色、纹理、分面等要求组合。

## 快速使用

安装后，可以这样指定真实数据、图型和风格：

```text
使用 $experiment-charts：
数据来源：results/main.csv；
比较：各调度策略在办公和代码任务上的成功率；
图型与样式：分组柱状图，bar-pastel-panels；
颜色：同一策略在不同面板中保持一致；
用途：论文双栏通栏图；输出：PDF、SVG 和绘图代码。
```

也可以说：“用 `$experiment-charts`，参考 `stack-errors` 的多色横向堆叠风格，画出附件中每种方法的失败原因数量。” 如分母、统计口径或误差线含义不明确，Skill 会询问关键缺项。

## 风格选择

下面的编号可直接用于调用。参考图是用于选择视觉风格的论文或网页图片，**不是本 Skill 生成的结果**。点样式旁的“图”查看用户提供的具体例子；“来源”查看论文或报告。个别第三方图片的出处及可访问性尚待核实，详见[来源说明](references/source-catalog.md)。

### 分组柱状图

![SciCode 蓝橙分组柱状图](https://scicode-bench.github.io/figures/Performance_Gain.png)

参考：Tian 等，[SciCode](https://arxiv.org/abs/2407.13168)。重点看双配色、柱顶数值和横向网格。

| 样式代号 | 外观与适用场景 | 示例 |
| --- | --- | --- |
| `bar-blue-orange` | 蓝橙双色、数值直标；两种方法或配置比较 | [图](https://scicode-bench.github.io/figures/Performance_Gain.png) · [来源](https://arxiv.org/abs/2407.13168) |
| `bar-pastel-panels` | 浅色多组、双面板；多个场景对比 | [图](https://media.springernature.com/lw1200/springer-static/image/art%3A10.1038%2Fs42004-025-01782-x/MediaObjects/42004_2025_1782_Fig4_HTML.png) · [来源](https://www.nature.com/articles/s42004-025-01782-x) |
| `bar-hatch` | 实心与纹理结合；方法 × 机制开关、灰度打印 | [图](https://developer.qcloudimg.com/http-save/yehe-8199873/154f8f2b5154f4974c7752267da6624a.png) · [来源](https://www.nature.com/articles/s42004-025-01776-9) |
| `bar-multipanel` | 多面板、统一图例；不同任务和指标 | [图](https://developer.qcloudimg.com/http-save/yehe-8199873/8b99bd2b1ad211acac9a39bf89b2eb59.png) · [来源](https://www.nature.com/articles/s43588-025-00849-y) |
| `bar-error` | 分组柱与误差线；重复实验的不确定性 | [图](https://ukplab.github.io/acl2026-misleading-visualizations/static/images/accuracy.png) · [来源](https://aclanthology.org/2026.acl-long.377/) |

<details>
<summary>展开查看其余分组柱状图参考</summary>

**`bar-pastel-panels` · 浅色多组与面板**

![浅色多组柱状图参考](https://media.springernature.com/lw1200/springer-static/image/art%3A10.1038%2Fs42004-025-01782-x/MediaObjects/42004_2025_1782_Fig4_HTML.png)

**`bar-hatch` · 实心与纹理**

![纹理柱状图参考](https://developer.qcloudimg.com/http-save/yehe-8199873/154f8f2b5154f4974c7752267da6624a.png)

**`bar-multipanel` · 多面板**

![多面板参考图](https://developer.qcloudimg.com/http-save/yehe-8199873/8b99bd2b1ad211acac9a39bf89b2eb59.png)

**`bar-error` · 误差线**

![带误差线的参考图](https://ukplab.github.io/acl2026-misleading-visualizations/static/images/accuracy.png)

</details>

调用示例：`使用 $experiment-charts，选择 bar-hatch，颜色区分方法、纹理区分机制开关，数据来自 ablation.csv。`

### 横向堆叠条形图

![DyPRAG 横向堆叠条形图](https://trae1oung.github.io/DyPRAG/static/images/ragtruth_comparison.png)

参考：Tan 等，[DyPRAG](https://arxiv.org/abs/2503.23895)。重点看多类别堆叠和条内数字；原图图例有局部遮挡，新图需要调整。

| 样式代号 | 外观与适用场景 | 示例 |
| --- | --- | --- |
| `stack-tricolor` | 三色与条内数字；少量互斥结果类别 | [图](https://trae1oung.github.io/DyPRAG/static/images/ragtruth_comparison.png) · [来源](https://arxiv.org/abs/2503.23895) |
| `stack-errors` | 多色错误分类；比较失败来源 | [图](https://answers111.github.io/evalpro.github.io/figure/error.png) · [来源](https://aclanthology.org/2025.findings-acl.686/) |
| `stack-config` | 按模型和配置分组；多种设置的结果构成 | [图](https://paper-assets.alphaxiv.org/figures-normalized/figures/2603.20340v1/fig5-vwa-failure-code-svgrender.png) · [来源待核](https://arxiv.org/abs/2603.20340) |
| `stack-dualpanel` | 双面板结果构成；并列展示两种结果维度 | [图](https://media.springernature.com/lw685/springer-static/image/art%3A10.1038%2Fs41746-025-01536-y/MediaObjects/41746_2025_1536_Fig1_HTML.png) · [来源](https://www.nature.com/articles/s41746-025-01536-y) |
| `stack-levels` | 同主题多级配色；有顺序的行为等级 | [图](https://alignment.anthropic.com/2025/stress-testing-model-specs/fig3.png) · [来源](https://arxiv.org/abs/2510.07686) |

<details>
<summary>展开查看其余堆叠条形图参考</summary>

**`stack-errors` · 错误类别数量**

![不同方法的错误类型参考图](https://answers111.github.io/evalpro.github.io/figure/error.png)

**`stack-config` · 模型和配置分组**（第三方图片的论文对应关系待核）

![配置分组的错误分析参考图](https://paper-assets.alphaxiv.org/figures-normalized/figures/2603.20340v1/fig5-vwa-failure-code-svgrender.png)

**`stack-dualpanel` · 双面板构成**

![双面板结果构成参考图](https://media.springernature.com/lw685/springer-static/image/art%3A10.1038%2Fs41746-025-01536-y/MediaObjects/41746_2025_1536_Fig1_HTML.png)

**`stack-levels` · 多等级配色**

![结果等级参考图](https://alignment.anthropic.com/2025/stress-testing-model-specs/fig3.png)

</details>

调用示例：`使用 $experiment-charts，选择 stack-errors，画各策略失败原因的实际数量；类别互斥，总数按原始记录统计。`

### 效果—成本散点图

![成本与准确率的 Pareto 散点图](https://agents.cs.princeton.edu/images/pareto-humaneval.png)

参考：[AI Agents That Matter](https://arxiv.org/html/2407.01502)。图中以不同符号和标签显示方法，虚线用于呈现该研究中的前沿；新实验应根据真实数据和指标方向重新计算。

| 样式代号 | 外观与适用场景 | 示例 |
| --- | --- | --- |
| `scatter-pareto` | 散点及按真实数据计算的非支配前沿 | [图](https://agents.cs.princeton.edu/images/pareto-humaneval.png) · [来源](https://arxiv.org/html/2407.01502) |
| `scatter-multishape` | 颜色与点形分别表示两维分类 | [图](https://cdn-uploads.huggingface.co/production/uploads/5fc0292de45c5468456e022b/ST0X8UETPI1bf5iCdHhNR.png) · [来源](https://huggingface.co/blog/ibm-research/open-agent-leaderboard) |

<details>
<summary>展开查看多色多形状散点图参考</summary>

![多色多形状散点图参考](https://cdn-uploads.huggingface.co/production/uploads/5fc0292de45c5468456e022b/ST0X8UETPI1bf5iCdHhNR.png)

</details>

调用示例：`使用 $experiment-charts，选择 scatter-pareto，横轴成本越低越好，纵轴成功率越高越好，前沿根据 tradeoff.csv 计算。`

### 热力图与雷达图

![消融实验热力图](https://www.mdpi.com/sensors/sensors-25-06959/article_deploy/html/images/sensors-25-06959-g008-550.jpg)

参考：[Sensors 论文 Figure 8](https://www.mdpi.com/1424-8220/25/22/6959)。注意原图底部标签拥挤，生成新图时要按最终尺寸检查。

![多模型多维能力雷达图](https://cdn-uploads.huggingface.co/production/uploads/652d9db6442fb6963b778295/Os7vmHXbyuGhbGQHa4apR.png)

雷达图参考：用户提供的多模型能力画像图片；其与 [MuirBench 论文](https://arxiv.org/abs/2406.09411)的具体图号对应仍待核对。

| 样式代号 | 外观与适用场景 | 示例 |
| --- | --- | --- |
| `heatmap-annotated` | 渐变色块 + 格内数字；多方法、多指标与消融 | [图](https://www.mdpi.com/sensors/sensors-25-06959/article_deploy/html/images/sensors-25-06959-g008-550.jpg) · [来源](https://www.mdpi.com/1424-8220/25/22/6959) |
| `radar-profile` | 多维放射轮廓；少量方法的能力画像 | [图](https://cdn-uploads.huggingface.co/production/uploads/652d9db6442fb6963b778295/Os7vmHXbyuGhbGQHa4apR.png) · [来源](https://arxiv.org/abs/2406.09411) |

热力图需要明确不同指标的单位、方向和颜色刻度；雷达图需要可比较的指标尺度，不用多边形面积代替综合得分。

## 安装和输出

把整个 `experiment-charts/` 目录复制到目标 Agent 的 Skill 发现目录。Codex 项目级目录可使用目标项目内的 `.agents/skills/`；安装后的发现时机以实际环境为准。

Skill 指导 Agent 使用 Matplotlib、R 或项目已有绘图代码读取实际数据，生成图和可复现源码；不会自动安装绘图工具。请求误差线、百分比堆叠或 Pareto 前沿时，需提供相应的真实数据和统计口径。执行规则见 [SKILL.md](SKILL.md)。
