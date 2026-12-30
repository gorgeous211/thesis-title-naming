# thesis-title-naming

一个用于撰写、诊断、优化与评估打分**学位论文**题目的 Agent Skill（尤其适用于应用统计、经管、数据科学及实证/应用型硕博学位论文）。

> **核心理念：题目是研究问题的压缩表达。**  
> 好的题目应让读者一眼看清「研究对象 + 核心任务 + 必要情境/用途」，避免停留在宏观领域或陷入“方法先行 / 复杂度包装”的误区。

---

## 核心功能

- **模式 A：从零拟定 / 收敛题目**
  - 当你只有研究方向、手头数据或想用的模型时，通过简短追问补全关键信息。
  - 梳理 `研究领域 → 现实问题 → 研究问题 → 论文题目` 的收敛路径。
  - 输出 **3～5 个不同侧重点的候选题目**，标注核心任务类型、创新定位（理论/方法/应用）、边界优势、适用前提、对应研究问题及不重复的配套关键词。
- **模式 B：诊断与优化单个题目**
  - 基于 **五维诊断** 与 **八大常见选题失败模式** 直击题目痛点。
  - 提供 **2～3 个优化改写方案**，标注具体改动点，并附 **“题目式 → 问题式”展开校验**。
  - 附带 **拟题“七问自检清单”** 做最终把关。
- **模式 C：多候选题目评估打分**
  - 基于 `references/criteria.md` 中的 **五维评分量表（满分 25 分）** 输出横向对比表、排序推荐与精修建议。

---

## 安装方式

将本仓库中的 `SKILL.md` 放入你所使用的 AI Coding Agent 的 Skill 目录中即可。

### 方式 1：全局安装（推荐）

克隆仓库到全局 Skills 目录（以 Antigravity / 通用 `.agents` 规范为例）：

```bash
# Antigravity 全局目录
git clone https://github.com/<your-username>/thesis-title-naming.git ~/.gemini/config/skills/thesis-title-naming

# 或通用 .agents 全局目录
git clone https://github.com/<your-username>/thesis-title-naming.git ~/.agents/skills/thesis-title-naming
```

### 方式 2：仅在当前项目中使用

将本目录复制到你的论文或项目根目录下的 `.agents/skills/thesis-title-naming/`：

```bash
mkdir -p .agents/skills/thesis-title-naming
cp SKILL.md .agents/skills/thesis-title-naming/
```

---

## 使用示例

安装后，在对话中直接用自然语言触发，或使用 `/thesis-title-naming` 调用：

- **从零拟题**：
  > “我想写一篇关于中小企业信用风险的专硕论文，手头有银行信贷和工商数据，帮我想几个论文题目。”
- **诊断改题**：
  > “帮我看看这个题目行不行：《基于 XGBoost 的企业违约预测研究》”
- **多选一评估**：
  > “我有三个开题报告候选题目，帮我评估打分并优化一下：1. ... 2. ... 3. ...”

---

## 仓库结构

```text
thesis-title-naming/
├── SKILL.md                 # Skill 核心指令、工作模式与自检清单
├── references/
│   └── criteria.md          # 评分量表、五类任务核对、八大失败模式与形式规范
├── README.md                # 项目说明与安装使用指南
├── LICENSE                  # MIT 开源协议
└── .gitignore               # Git 忽略配置
```

---

## 协议

本项目采用 [MIT License](./LICENSE) 开源。
