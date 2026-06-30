---
name: git-smart-assistant
description: "智能分析 Git 状态，自动生成 Conventional Commits 提交信息、建议分支策略、检测冲突风险、生成 changelog 并预测变更影响。当用户说'帮我提交代码'、'生成 changelog'、'分析这次改动的影响'时调用。"
license: Complete terms in LICENSE.txt
---

# Git 操作智能助手（git-smart-assistant）

本技能用于智能化 Git 仓库管理与操作辅助，结合 Git 历史数据挖掘（git-mining.md）提供深度分析能力。

## 核心能力

1. **智能 Commit Message 生成**
   - 分析暂存区（staged）文件变更内容
   - 自动识别变更类型（feat/fix/docs/style/refactor/test/chore 等）
   - 遵循 Conventional Commits 规范生成提交信息
   - 支持生成中英双语 commit message

2. **分支策略建议**
   - 根据当前分支名称、目标分支和变更内容，建议分支合并策略
   - 提示是否需要 rebase、squash merge 或普通 merge
   - 识别长期分支与特性分支的关系

3. **冲突风险检测**
   - 分析当前分支与目标分支的共同修改区域
   - 识别可能被多个开发者同时修改的文件
   - 提供冲突预警和解决建议

4. **Changelog 自动生成**
   - 基于 Conventional Commits 历史生成结构化 changelog
   - 支持自定义版本号规则和分组策略
   - 可输出为 Markdown 格式

5. **变更影响分析（创新点）**
   - 利用 Git 历史挖掘（git-mining.md）中的模块关联知识
   - 提交前预测本次改动可能波及的模块和文件
   - 识别变更的潜在副作用和回归风险
   - 给出测试建议和 review 重点

## 触发场景

当用户输入以下意图时调用本技能：
- "帮我提交代码" / "生成 commit message"
- "生成 changelog"
- "分析这次改动的影响" / "看看改了什么"
- "检查冲突风险"
- "Git 状态分析"

## 执行流程

### 1. 环境感知
- 确认当前目录是否为 Git 仓库
- 获取当前分支、目标分支（如 main/master/develop）
- 获取 Git 状态（modified / staged / untracked）

### 2. 变更分析
- 读取 `git diff --cached` 和 `git diff` 内容
- 分析变更文件的类型和范围
- 结合 git-mining.md 中的历史关联数据，推断变更影响面

### 3. 输出建议
- 生成推荐的 commit message（含中英文对照）
- 提示分支策略建议
- 列出冲突风险文件（如有）
- 预测可能影响的其他模块
- 按需生成 changelog 片段

## 输出格式

```
📋 Git 智能分析报告
━━━━━━━━━━━━━━━━━━━━━━
🌿 当前分支: feature/xxx
📊 变更概览:
   - 新增文件: N 个
   - 修改文件: N 个
   - 删除文件: N 个

💬 推荐 Commit Message:
   feat(scope): 简短描述

   详细描述...

🔀 分支策略建议: [rebase / merge / squash]

⚠️ 冲突风险: [低 / 中 / 高]
   - 风险文件: xxx, yyy

🔮 变更影响预测:
   - 可能波及的模块: module-a, module-b
   - 建议重点 review 的区域: ...
   - 建议执行的测试: ...

📝 Changelog 条目:
   - feat(scope): 描述
```

## 注意事项

- 若仓库未遵循 Conventional Commits，先提示用户是否启用规范
- 变更影响分析依赖于 git-mining.md 中的共享知识，如该知识不存在则降级为基于文件路径的启发式分析
- 所有建议仅供参考，最终提交决策由用户确认
