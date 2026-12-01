# Architecture Diagrams

设计或重绘科研方法图、系统架构图和 Agent 流程图。支持指定视觉风格、引用论文或参考图，并按需生成可编辑的图形；实际生成与导出依赖所用 Agent 环境中的工具。

## 使用

将本目录完整安装到 Agent 的 Skill 目录，然后说明内容来源、画图范围、风格和交付格式。例如：

```text
使用 $architecture-diagrams：
内容来源：项目的 docs/architecture.md；
范围：系统总体架构，突出调度、执行和反馈；
风格：pipeline 的主流程 + system 的模块分区 + model 的简洁视觉；
用途：论文通栏图；输出：可编辑 SVG 和 PDF。
```

也可写：“使用 `$architecture-diagrams`，参考 Paper2Agent Figure 1 的双层叙事布局，依据我给出的系统说明画论文总览图。” 当来源、拓扑或范围不足以准确画图时，Skill 会集中询问关键缺项。

## 风格速览

| 代号 | 适合 |
| --- | --- |
| `pipeline` | 输入、分阶段处理和输出 |
| `system` | 模块、系统边界和资源交互 |
| `model` | 模型、算法和模块内部结构 |
| `overview` | 问题背景与方法流程的双层总览 |
| `security` | 攻击、检查、防御和信任边界 |
| `taxonomy` | 能力分类、分支和汇聚 |
| `conceptual` | 研究动机与抽象概念 |

风格可以混搭；具体参考与原图链接见 [论文参考目录](references/source-catalog.md)，执行规则见 [SKILL.md](SKILL.md)。预设提炼的是表达和设计特征，图的事实始终来自用户指定的内容来源。

## 安装

将整个 `architecture-diagrams/` 目录复制到目标 Agent 的 Skill 发现目录。对 Codex，项目级目录可使用目标项目内的 `.agents/skills/`；具体发现位置和生效时机以当前环境文档为准。更新时同步整个目录，并检查安装位置是否有本地修改。
