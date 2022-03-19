---
name: agy-quota-guard
description: >-
  Audit Antigravity quota waste, background safety monitor triggers, prompt cache
  hit rate, and custom agent/skill overhead, and apply lean quota-saving rules
  compatible with agy-fast. Use when the user asks to inspect Antigravity token
  costs, cache hit rate, safety monitor false alarms, or optimize Antigravity usage.
---

# Antigravity 额度止血与省钱提速体检 Skill

> **安装方式**：下载本文件，保存为全局 Skill 即可按需触发（平时几乎零上下文开销）：
> - Windows：`%USERPROFILE%\.gemini\config\skills\agy-quota-guard\SKILL.md`
> - Linux / macOS：`~/.gemini/config/skills/agy-quota-guard/SKILL.md`
>
> 保存后新开 `agy` 会话即可自动发现；也可直接把本文件附加到对话中执行。

---

## 一、本机只读体检（先检查，不修改任何用户数据）

按顺序执行以下只读检查，并向用户输出精简体检报告：

1. **检查 `agy-fast` 插件**：
   - 运行 `agy plugin list`，确认是否已安装并启用 `agy-fast`（未安装时提醒用户参考 `windows_nvim.md` 安装）。
2. **检查自定义主代理与闲置 Skills**：
   - 检查 `~/.agents/agents/` 与 `~/.gemini/agents/` 是否存在自定义主代理文件（`*.md`），如有则提醒排查额外上下文或倍率开销。
   - 检查 `~/.agents/skills/` 与 `~/.gemini/config/skills/` 中的 Skill 数量，若存在大量长期不用的 Skills，建议用户按需归档，降低每次新会话的基础 Token 税。
3. **统计后台三段式安全审查误触情况**：
   - 只读检索本机 CLI 日志 `~/.gemini/antigravity-cli/log/cli-*.log`（如存在）中 `Monitor agy_tool_safety`、`sir_flash_lite`、`severe_internal_risks_agy` 的 `triggered=true` / `triggered=false` 次数。
   - 汇报真实触发与升级到 Stage 3 审查的比例，定位是否存在频繁误触。
4. **抽检近期大上下文缓存命中率与模型切换**：
   - 扫描最近 3–5 个会话的 `transcript.jsonl`（兼容检查 `~/.gemini/antigravity-cli/brain/`、`~/.gemini/antigravity/brain/`、`~/.gemini/antigravity-ide/brain/`）。
   - 从文件尾部抽样包含 `input_tokens` 和 `cache_read_tokens` 的记录，计算大上下文（`input_tokens + cache_read_tokens >= 20000`）的平均缓存命中率 `cache_read_tokens / (input_tokens + cache_read_tokens)`，并检查是否存在同一会话中途切换 `model` 导致缓存击穿的情况。
5. **汇报结论与建议**：
   - 向用户汇总以上 4 项真实数据与改进建议。
   - **重要**：涉及任何文件修改、规则写入或配置调整前，必须先征得用户明确同意。

---

## 二、与 `agy-fast` 互补的省额度核心守则

若用户同意补充全局规则（例如写入项目或全局 `AGENTS.md` / `GEMINI.md`），仅保留以下与 `agy-fast` 完全互补、不冲突的精简规则：

```markdown
# Antigravity Quota & Cache Discipline
- **减少隐形安全审查触发**：`run_command` 尽量发单条干净命令，减少不必要的 `|`、`&&`、`;`、`>`、`<` 拼接与多行内联脚本；能用内置 `read_file` 或 `agy-fast` 批量工具完成的，不走复杂终端命令。
- **保护 KV Cache 命中率**：同一会话固定模型，不中途切换模型；需要其他模型能力时优先交给子代理或新开会话；留意编排模式（Orchestrator）在多模型传话时的额外消耗，按需对比固定单模型档位。
- **控制上下文水位**：大文件先看大纲再分段读取、命令输出控量不刷屏；阶段性完成任务或上下文逼近 12–18 万 Token 时及时 `/compact` 或新开干净对话。
- **精简常驻配置**：停用不必要的自定义主代理，清理长期不用的全局 Skills 与冗余规则，降低每轮对话的基础 Token 开销。
```
