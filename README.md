# skill-conflict-detector-demo

**一个故意造出冲突的示例技能库**，用来 2 分钟看懂 [skill-conflict-detector](https://github.com/frkentno1-cloud/skill-conflict-detector) 在做什么——不用暴露你自己的技能库。

## 这个库长什么样

9 个技能，其中 3 组是**故意设计的冲突**，2 个是正常技能：

| 技能 | 归属 | 为什么 |
|---|---|---|
| `daily-report` / `weekly-report` / `monthly-report` | 🔥 冲突簇 1 | 用户说「帮我写报告」会同时命中三个 |
| `translate-zh-en` / `translate-en-zh` | 🔥 冲突簇 2 | 用户说「帮我翻译」没指明方向时，两个都匹配 |
| `meeting-summary` / `meeting-notes` | 🔥 冲突簇 3 | 用户说「帮我整理会议纪要」时，两个都匹配 |
| `server-health` | ✅ 正常 | 和其他技能无交叉 |
| `standup-note` | ✅ 正常 | 和其他技能无交叉 |

> 注意最后两个：它们和其他技能**描述相似但不算冲突**（站会 vs 会议、健康检查 vs 报告）——这正是工具的设计哲学：只有真实用户请求会同时命中才算冲突，宁可漏报不可误报。

## 2 分钟跑通

```bash
# 1. 安装（只需一次）
pip install skill-conflict-detector

# 2. 硬校验——不需要任何 API key，立刻能跑
skill-conflict-detector validate --path skills/

# 3. 语义冲突检测——需要 LLM key（任意 OpenAI 兼容或 Anthropic）
export LLM_API_KEY=sk-...
skill-conflict-detector check --path skills/
```

**预期结果**：
- `validate`：全部通过（技能名唯一、描述质量达标）——硬校验看不出问题
- `check`：预期发现 **2-3 个冲突簇**（报告家族 / 翻译家族 / 会议家族），并输出 JSON + HTML 报告。每个冲突附带 `fix_type` 分类（`description` 可自动改写 / `scope` 需人工合并）

详细闭环（含自动修复与回滚）跑 `audit`：

```bash
skill-conflict-detector audit --path skills/
```

## 边界说明

- 本库只演示**触发描述冲突**（trigger ambiguity）；工具不检测指令内容矛盾、不处理安全问题
- 检测结果基于你配置的 LLM，不同模型输出可能略有差异——以 `check` 实际输出为准

## 许可

Apache-2.0，与主项目一致。
