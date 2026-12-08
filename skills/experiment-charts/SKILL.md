---
name: experiment-charts
description: 根据真实实验数据设计、生成或修改科研统计图，用于展示实验结果、消融、错误构成和性能成本权衡；支持分组柱状图、堆叠条形图、散点图、热力图和雷达图。不用于系统架构图。
---

# Experiment Charts

用用户指定的实验结果制作可复现、可核查的统计图。图形类型解决数据关系，样式负责配色、纹理和排版；两者可以组合。此 Skill 独立使用，不依赖其他 Skill 或仓库根目录。

## 快速调用

`使用 $experiment-charts；数据：…；比较：…；图型：…；样式：…；用途：…；输出：…`

支持中文名称和下表的风格代码，例如：`bar-pastel-panels`、`bar-hatch`、`stack-errors` 或 `scatter-pareto`。用户可给参考图片，只借鉴选定的视觉元素；数据、标签和统计含义以用户来源为准。

## 先确认数据和意图

读取用户指定的表格、实验记录、代码输出或已有图及其可编辑源文件。复用已给定的列映射和计算方法；内容与参考风格分开。只询问影响数值或交付的缺项，可集中问一次：

- 数据源、版本、读取范围；行列分别是什么，哪些方法、场景和指标进入图中。
- 指标含义、单位、方向、基准和分母；聚合方式、重复次数、误差线含义；类别是否互斥。缺失值不是零。
- 选择图型与样式、论文/汇报用途、图尺寸和输出格式。用户已指定则遵从；无关紧要的视觉细节可自行决定。

不添加数据、误差线、显著性、样本量、失败归因或优势结论；对冲突记录指出差异。若用户仅有数值截图，清晰可读时可提取并对照，无法可靠读数就询问；无真实数据时只能按用户要求制作明确标注的示意图，不能充当实验结果。

## 图型与按需参考

先按要表达的关系选择图型，再选样式；只读取对应的图型文件。视觉代码与具体论文例图均为可组合的设计参考，**不是**保证复制原图。

| 图型 / 风格代码 | 适合 | 按需读取 |
| --- | --- | --- |
| `grouped-bars`：`bar-blue-orange`、`bar-pastel-panels`、`bar-hatch`、`bar-multipanel`、`bar-error` | 方法、配置、场景或消融对比 | [grouped-bars.md](references/chart-types/grouped-bars.md) |
| `stacked-bars`：`stack-tricolor`、`stack-errors`、`stack-config`、`stack-dualpanel`、`stack-levels` | 互斥结果构成与失败原因 | [stacked-bars.md](references/chart-types/stacked-bars.md) |
| `tradeoff-scatter`：`scatter-pareto`、`scatter-multishape` | 效果、成本、延迟之间的权衡 | [tradeoff-scatter.md](references/chart-types/tradeoff-scatter.md) |
| `heatmap`：`heatmap-annotated` | 方法或配置与多指标矩阵 | [heatmap.md](references/chart-types/heatmap.md) |
| `radar`：`radar-profile` | 多维能力画像或展示 | [radar.md](references/chart-types/radar.md) |

风格代码可叠加合适的通用视觉要求，如“低饱和配色 + 纹理 + 数值标签”。保留同一系列图中策略、配置及类别的一致映射；在灰度和色觉差异下确保线型、纹理或标签仍可区分。用户提供现有图或绘图代码时，优先维护已有风格与数据处理口径。

## 生成与核验

1. 整理紧凑的数据映射：原始来源、指标及单位、类别和颜色、聚合、缺失值与不确定性、图型/风格、输出尺寸与格式。涉及有实质影响的口径歧义时先核对或提问。
2. 使用确定性的绘图代码（如可用的 Matplotlib、R 或现有项目代码）读取真实数据并生成图；保留或交付绘图源码与必要的环境依赖说明，不把位图重新生成或手绘当作定量数据图。用户指定工具时优先采用。
3. 核对生成图中的数据与输入：数值、标签、单位、分组、类别、聚合和数值精度；只在有依据时绘制误差线或计算前沿。用真实分母计算比例，不把缺失补成 0。图的缩放必须与标注和比较目的相符。
4. 按最终尺寸渲染并目视检查文字、字体和中文、图例、色彩/纹理、遮挡、剪裁及跨面板可比较性；修复后检查受影响的输出。不能验证时如实说明。
5. 交付用户要求的文件和绘图源码；说明数据来源、必要的聚合/误差/归一化规则及实际检查情况。SVG/PDF 属矢量文件，实际可编辑程度取决于所用文本和图形对象，不能一概保证。

样式示例和对应原图见 [README.md](README.md)；当任务需要核实具体论文或用户要求参考原图时，读取 [source-catalog.md](references/source-catalog.md)。
