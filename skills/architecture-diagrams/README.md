# Architecture Diagrams

设计或重绘科研方法图、系统架构图和 Agent 流程图。可以指定一种风格，也可以组合多种风格；实际生成与可编辑导出取决于当前 Agent 环境中可用的工具。

## 快速使用

安装后，把内容来源、要画的范围、风格和格式告诉 Agent：

```text
使用 $architecture-diagrams：
内容来源：项目的 docs/architecture.md；
范围：系统总体架构，突出调度、执行和反馈；
风格：pipeline 的主流程 + system 的模块分区 + model 的简洁视觉；
用途：论文通栏图；输出：可编辑 SVG 和 PDF。
```

也可直接说：“使用 `$architecture-diagrams`，参考 Paper2Agent Figure 1 的双层叙事布局，依据我提供的系统说明绘图。” 缺少影响拓扑或交付的关键信息时，Agent 会集中询问。

下面是**论文原图作为视觉参考，不是本 Skill 的生成效果图**。图片远程加载；点击图片可查看原文。论文图中的模块和关系不会自动用于你的系统，内容应以你指定的资料为准。

## 风格与参考图

### `pipeline` · 阶段流程

适合输入、处理阶段和输出；可包含分支与反馈。下图重点看 **B 区域**：黑色箭头连接图标和关键步骤。

[![Paper2Agent Figure 1：B 区域展示阶段流程](https://arxiv.org/html/2509.06917v2/Fig1_workflow.png)](https://arxiv.org/html/2509.06917#S1.F1)

来源：Miao 等，[Paper2Agent](https://arxiv.org/abs/2509.06917)，Figure 1，原图；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

调用：`使用 $architecture-diagrams，选择 pipeline 风格，根据提供的步骤画执行流程。`

### `system` · 系统模块分区

适合展示系统边界、模块和资源交互。参考图用左右两列和多色虚线框组织环境、Agent 与操作。

[![Sci-Reproducer Figure 1：左右分区的双 Agent 系统](https://arxiv.org/html/2504.00255v2/Method.png)](https://arxiv.org/html/2504.00255)

来源：Xiang 等，[SciReplicate-Bench](https://arxiv.org/abs/2504.00255)，Figure 1，原图；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

调用：`使用 $architecture-diagrams，选择 system 风格，按项目文档画系统分区和交互。`

### `model` · 简洁模型结构

适合展示算法、模型或模块内部结构。参考图用左右模块栈、浅色运算块和连接线呈现模型内部结构。

[![Knowledge-Injected Transformer Figure 1：模型内部结构](https://mdpi-res.com/applsci/applsci-16-01601/article_deploy/html/images/applsci-16-01601-g001-550.jpg)](https://www.mdpi.com/2076-3417/16/3/1601)

来源：Kirichenko 等，[Knowledge-Injected Transformer](https://www.mdpi.com/2076-3417/16/3/1601)，Figure 1，出版社缩略图；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。经典 [Transformer Figure 1](https://arxiv.org/html/1706.03762#S3.F1) 也可作为参考，其原图复用条款另见论文。

调用：`使用 $architecture-diagrams，选择 model 风格，根据提供的模块和连接画内部结构。`

### `overview` · 双层叙事

适合论文 Figure 1：先解释总体概念，再展开具体流程。下图上层是整体概览，下层是工作流；与 `pipeline` 使用同一张参考图，但关注的部分不同。

[![Paper2Agent Figure 1：上下两层叙事](https://arxiv.org/html/2509.06917v2/Fig1_workflow.png)](https://arxiv.org/html/2509.06917#S1.F1)

来源：Miao 等，[Paper2Agent](https://arxiv.org/abs/2509.06917)，Figure 1，原图；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

调用：`使用 $architecture-diagrams，选择 overview 风格，上层画问题概览，下层画方法流程。`

### `security` · 安全机制与路径

适合表达检查位置、信任边界和安全机制。参考图用浅色区域区分开发、分析、检测和反馈，重点借鉴区域与反馈的组织；它不是攻击路径图。[VIGIL Figure 1–2](https://arxiv.org/html/2601.05755) 可另作威胁与机制表达参考。

[![安全检测框架 Figure 3：分区与反馈](https://mdpi-res.com/electronics/electronics-14-00586/article_deploy/html/images/electronics-14-00586-g003.png)](https://www.mdpi.com/2079-9292/14/3/586)

来源：Andrade、Torres 与 Ortiz-Garcés，[Enhancing Security in Software Design Patterns and Antipatterns](https://www.mdpi.com/2079-9292/14/3/586)，Figure 3，原图；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

调用：`使用 $architecture-diagrams，选择 security 风格，根据资料突出正常路径、攻击入口与检查位置。`

### `taxonomy` · 分类与分支

适合介绍有哪些能力或方法。参考图从顶层分类向下展开不同类别；分类关系不等于执行顺序。

[![网络安全综述 Figure 4：机器学习方法分类](https://mdpi-res.com/jcp/jcp-02-00027/article_deploy/html/images/jcp-02-00027-g004.png)](https://www.mdpi.com/2624-800X/2/3/27)

来源：Ahsan 等，[Cybersecurity Threats and Their Mitigation Approaches Using Machine Learning—A Review](https://www.mdpi.com/2624-800X/2/3/27)，Figure 4，原图；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

调用：`使用 $architecture-diagrams，选择 taxonomy 风格，根据给定分类画能力分类图。`

### `conceptual` · 概念插画

适合介绍研究动机和抽象概念。参考图用四个彩色分区和小图标概览多个概念维度；也可以参考[冰山隐喻例图](https://www.preprints.org/manuscript/202605.2011)的 Figure 2。

[![Large Language Model Agent 综述 Figure 1：概念总览](https://arxiv.org/html/2503.21460v1/fig-overview.png)](https://arxiv.org/html/2503.21460)

来源：Luo 等，[Large Language Model Agent: A Survey on Methodology, Applications and Challenges](https://arxiv.org/html/2503.21460)，Figure 1，预印本原图；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

调用：`使用 $architecture-diagrams，选择 conceptual 风格，为给定的研究动机设计概念图。`

## 安装与说明

将整个 `architecture-diagrams/` 目录复制到目标 Agent 的 Skill 发现目录。对 Codex，项目级目录可使用目标项目内的 `.agents/skills/`；具体发现位置和生效时机以当前环境文档为准。更新时同步整个目录，并检查安装位置是否有本地修改。

公开可访问不等于放弃版权。上面展示的论文页面标注了 CC BY 4.0，并在图旁注明来源及许可；如需复用或改编，仍应遵循署名、许可链接和标明修改等条件，并核对图中是否有另行标注的第三方素材。更多参考与核验状态见[论文参考目录](references/source-catalog.md)，执行规则见 [SKILL.md](SKILL.md)。
