# Antigravity 自动加载 Claude 规则与项目记忆

## 1. 目的与原理

让 Antigravity CLI（`agy`）在任意电脑、任意项目目录启动时，自动做到两件事：
1. 参考全局 `~/.claude/CLAUDE.md`。
2. 自动读取当前项目内的 `CLAUDE.md`、`MEMORY.md`，以及 `~/.claude/projects/<对应项目目录名>/memory/MEMORY.md`。

采用**极简本地插件（`~/.gemini/config/plugins/claude-bridge/`）**实现，原因如下：

| No. | 设计点 | 原因 |
|---|---|---|
| 1 | 放进 `plugins/claude-bridge/rules/AGENTS.md` | 插件规则对任意盘符、任意工作区全局生效；`.agents/AGENTS.md` 仅对所在目录及其子目录生效 |
| 2 | 开场用 `read_file` 读取 `~/.claude/CLAUDE.md` | Antigravity 单条规则上限为 24,000 字节，直接内联大文件会被截断；改为指针直读后以 `~/.claude/` 为单一事实源，无需同步两份 |
| 3 | 按需精读 `MEMORY.md` 索引下的相关笔记 | 避免把所有历史记忆一次性塞进上下文，减少 Token 消耗 |
| 4 | 独立插件目录 | 随时可在 `config.json` 中关闭或直接删除目录，零副作用 |

---

## 2. Windows（PowerShell）一键部署

在 PowerShell 中直接复制执行（会自动保留原有 `config.json` 中的其他插件与设置）：

```powershell
$pluginDir = Join-Path $env:USERPROFILE ".gemini\config\plugins\claude-bridge"
$rulesDir  = Join-Path $pluginDir "rules"
New-Item -ItemType Directory -Force -Path $rulesDir | Out-Null

@'
{
  "name": "claude-bridge",
  "displayName": "Claude Rules & Memory Bridge",
  "version": "1.0.0",
  "description": "Automatically reference ~/.claude/CLAUDE.md and project-level CLAUDE.md / MEMORY.md."
}
'@ | Set-Content -Path (Join-Path $pluginDir "plugin.json") -Encoding UTF8

@'
# Claude 规则与项目记忆自动加载

1. **最高底线（立即生效）**：
   - 任何写操作（改/删/建文件、改配置、`git commit`/`push` 等）前必须先分析并获用户明确批准；只读操作自由进行。
   - 所有回答一律使用中文；成果物与提交中严禁任何 AI/Claude/Gemini 署名、字样及个人信息。

2. **自动参考全局 Claude 规则**：
   - 新会话开始执行任务时，先用 `read_file` 分段读取 `~/.claude/CLAUDE.md`（因超 24KB 未内联），遵守其中的全部规则（含说话规则、文档规范、`00_tools/` 规范等）。

3. **自动读取当前项目的 Claude 配置与记忆**：
   - 进入任意项目开始工作前，自动只读检查以下位置（存在则读，不存在直接跳过）：
     1. 当前项目根目录及父目录中的 `CLAUDE.md`、`MEMORY.md`。
     2. Claude 项目记忆索引：`~/.claude/projects/<对应项目目录名>/memory/MEMORY.md`（路径字符按 Claude 规则转为 `-`）。
   - 读完 `MEMORY.md` 索引后，仅按当前任务相关性用 `read_file` 精读需要的具体笔记文件，不盲目全量读取所有笔记。
'@ | Set-Content -Path (Join-Path $rulesDir "AGENTS.md") -Encoding UTF8

# 合并启用到 ~/.gemini/config/config.json
$cfgPath = Join-Path $env:USERPROFILE ".gemini\config\config.json"
$cfg = if (Test-Path $cfgPath) { Get-Content $cfgPath -Raw | ConvertFrom-Json } else { [pscustomobject]@{} }
if (-not $cfg.plugins) { $cfg | Add-Member -NotePropertyName plugins -NotePropertyValue ([pscustomobject]@{}) }
$cfg.plugins | Add-Member -Force -NotePropertyName "claude-bridge" -NotePropertyValue ([pscustomobject]@{ enabled = $true })
$cfg | ConvertTo-Json -Depth 10 | Set-Content -Path $cfgPath -Encoding UTF8
```

---

## 3. Linux / WSL（Bash）一键部署

在终端中直接复制执行（需系统有 `python3`，会自动保留原有 `config.json` 配置）：

```bash
PLUGIN_DIR="$HOME/.gemini/config/plugins/claude-bridge"
mkdir -p "$PLUGIN_DIR/rules"

cat << 'JSON' > "$PLUGIN_DIR/plugin.json"
{
  "name": "claude-bridge",
  "displayName": "Claude Rules & Memory Bridge",
  "version": "1.0.0",
  "description": "Automatically reference ~/.claude/CLAUDE.md and project-level CLAUDE.md / MEMORY.md."
}
JSON

cat << 'MD' > "$PLUGIN_DIR/rules/AGENTS.md"
# Claude 规则与项目记忆自动加载

1. **最高底线（立即生效）**：
   - 任何写操作（改/删/建文件、改配置、`git commit`/`push` 等）前必须先分析并获用户明确批准；只读操作自由进行。
   - 所有回答一律使用中文；成果物与提交中严禁任何 AI/Claude/Gemini 署名、字样及个人信息。

2. **自动参考全局 Claude 规则**：
   - 新会话开始执行任务时，先用 `read_file` 分段读取 `~/.claude/CLAUDE.md`（因超 24KB 未内联），遵守其中的全部规则（含说话规则、文档规范、`00_tools/` 规范等）。

3. **自动读取当前项目的 Claude 配置与记忆**：
   - 进入任意项目开始工作前，自动只读检查以下位置（存在则读，不存在直接跳过）：
     1. 当前项目根目录及父目录中的 `CLAUDE.md`、`MEMORY.md`。
     2. Claude 项目记忆索引：`~/.claude/projects/<对应项目目录名>/memory/MEMORY.md`（路径字符按 Claude 规则转为 `-`）。
   - 读完 `MEMORY.md` 索引后，仅按当前任务相关性用 `read_file` 精读需要的具体笔记文件，不盲目全量读取所有笔记。
MD

python3 - << 'PY'
import json, pathlib
p = pathlib.Path.home() / ".gemini/config/config.json"
p.parent.mkdir(parents=True, exist_ok=True)
data = json.loads(p.read_text(encoding="utf-8")) if p.exists() else {}
data.setdefault("plugins", {})["claude-bridge"] = {"enabled": True}
p.write_text(json.dumps(data, indent=2, ensure_ascii=False) + "\n", encoding="utf-8")
PY
```

---

## 4. 验证与生效

执行下面命令检查插件是否已识别并启用：

```bash
agy plugin list
```

预期输出中包含：

```text
- claude-bridge (enabled, 1.0.0)
    Components: 1 rule
```

验证通过后，**退出并重新启动 `agy`** 即可生效。

---

## 5. 关闭或卸载

- 临时关闭：把 `~/.gemini/config/config.json` 中 `"claude-bridge": { "enabled": true }` 改为 `false`。
- 彻底卸载：删除 `~/.gemini/config/plugins/claude-bridge` 目录，并从 `config.json` 中移除 `claude-bridge` 条目。
