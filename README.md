# yf-Spellbook

个人 Agent Skill 仓库。每个 `skills/<name>/` 尽量自包含，可单独取得和安装；内容按需加载。

| Skill | 用途 | 入口 |
| --- | --- | --- |
| `architecture-diagrams` | 设计、绘制或重绘系统架构、科研方法和 Agent 流程图；选择或组合视觉风格 | [使用说明](skills/architecture-diagrams/README.md) · [SKILL.md](skills/architecture-diagrams/SKILL.md) |
| `experiment-charts` | 根据真实实验数据绘制柱状图、堆叠条形图、散点图、热力图和雷达图 | [使用说明](skills/experiment-charts/README.md) · [SKILL.md](skills/experiment-charts/SKILL.md) |

## 用法

安装后，可在支持显式调用的 Agent 中这样说：

```text
使用 $architecture-diagrams：
内容来源：当前项目的 docs/architecture.md；
范围：系统总体架构，突出调度器、能力池和执行反馈；
风格：pipeline 的主流程 + system 的模块分区 + model 的简洁视觉；
用途：论文双栏通栏图；
输出：可编辑 SVG 和 PDF。
```

也可以简短表达：“使用 `$architecture-diagrams`，按照 `security` 风格把附件中的攻击与防御流程画成可编辑 SVG。” 如果事实、来源或范围不足，Skill 会针对关键缺项提问。

风格代号：`pipeline` 横向流程、`system` 系统分区、`model` 简洁模型、`overview` 双层叙事、`security` 威胁路径、`taxonomy` 分类汇聚、`conceptual` 概念插画。支持中文称呼和组合；完整说明见 [SKILL.md](skills/architecture-diagrams/SKILL.md)。

## 安装与更新

把需要的 `skills/<skill-name>/` 文件夹完整复制到所用 Agent 的 Skill 发现目录，不要只复制 `SKILL.md`。例如，Codex 项目级目录可以使用目标项目内的 `.agents/skills/`；用户级目录与具体环境配置有关。安装后按该 Agent 的要求开始新会话或新一轮对话。不同 Agent 的发现目录、权限和生效时机请以其文档为准。

例如，在本仓库根目录打开 PowerShell，将目标路径替换为已有项目目录后执行：

```powershell
$skillName = 'experiment-charts' # 或 architecture-diagrams
$skillSource = Join-Path (Get-Location) "skills\$skillName"
$targetProject = 'D:\path\to\your-project'
if (-not (Test-Path -LiteralPath $skillSource -PathType Container)) { throw '请在本仓库根目录运行。' }
if (-not (Test-Path -LiteralPath $targetProject -PathType Container)) { throw '目标项目不存在。' }
$skillParent = Join-Path $targetProject '.agents\skills'
$skillTarget = Join-Path $skillParent $skillName
if (Test-Path -LiteralPath $skillTarget) { throw '目标 Skill 已存在；请先检查其中的本地修改。' }
New-Item -ItemType Directory -Path $skillParent -Force | Out-Null
Copy-Item -LiteralPath $skillSource -Destination $skillParent -Recurse
```

当前仓库是维护源，复制出来的是独立副本：修改仓库后，已安装副本不会自动更新，需要手动更新；更新前先检查目标中是否有本地修改。要取消安装，只移除对应安装副本即可。图形生成、渲染和可编辑导出依赖当前运行环境提供的工具；Skill 不会自行安装这些工具。

若将来仓库托管在支持 Git 部分克隆的远端，可用 sparse checkout 选择需要的 Skill 目录。选择性检出控制下载和工作区内容；Agent 是否读取 Skill 里的文件由任务和运行环境决定。

## 仓库结构

```text
skills/architecture-diagrams/   # 自包含的能力与按需参考资料
skills/experiment-charts/       # 统计图能力与按需参考资料
evals/architecture-diagrams/    # 面向维护者的真实场景检查
evals/experiment-charts/        # 统计口径与画图场景检查
```

持续根据实际使用补充风格；只有共享资源及安装依赖确实出现后再抽取公共目录。
