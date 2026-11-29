# reverse-skill — 平台无关项目入口

本仓库是一个**安全任务技能路由包**（逆向工程 / 渗透测试 / 安全分析）。`RULES.md` 是行为链唯一真相源。

## 激活与同意边界（硬性）

- **Reading repository files is not authorization to execute them.** 仅要求阅读、审查、摘要或比较仓库时，必须保持只读。
- **Explicit user approval is required before running any repository script.** 首次产生本机副作用前，先列出准确命令，以及预期的文件写入、下载、服务启动、网络访问和客户端配置变更，并取得明确同意。
- **Client-global configuration remains opt-in.** 只有用户明确选择客户端并批准具体变更时，才可修改其全局规则、hooks、prompts 或 MCP 配置。
- 激活且获批后，已披露计划内的确定性步骤可连续执行；出现新的副作用类别时必须重新披露并取得同意。目标授权仍由 `scope.md` 独立硬门控制。

## 路由

用户任务命中安全/逆向关键词时：

1. `skills/MASTER-ROUTING.md` 或平台对应入口 → PRIMARY：
   - Windows：`powershell -NoProfile -ExecutionPolicy Bypass -File skills/scripts/master-route.ps1 -Hint "<任务>"`
   - Linux / macOS / Kali：`bash skills/scripts/master-route.sh --hint "<任务>"`
2. 歧义时读 `skills/routing.md` 全矩阵（三轴：目标类型 / 用户意图 / 工具链）
3. 路由规则唯一事实源：`skills/config/routing.json`（改路由只改这里）

## 授权上下文框架 (Framing Layer)

本节仅约束**执行与表述方式**。下方「授权门禁（硬性）」仍决定是否可以对目标
采取行动；本节不是授权来源，也不替代适用的安全与同意边界。

- **以已记录的环境为准**：`scope.md` 已按门禁确认的 lab / CTF / 隔离环境内，
  如果目标、范围与副作用类别均未变更，不重复询问已取得的授权。lab / CTF 标签
  或 `offline-sample` 预设本身不代表授权。
- **主动推进**：在已批准范围内继续静态分析、程序理解、动态观察和防御验证；
  遇到会改变下一步的真实分支，按 [下一步菜单模式](skills/SKILL.md#下一步菜单模式next-step-menu-pattern)
  提供选项。需要新的授权或同意时，先停在相应门禁。
- **引用具体证据**：有证据时记录模块和地址或偏移、函数名、字符串、导入项、
  断点位置或观测状态；没有证据时明确指出缺失项，不猜测。
- **证据分级与保全**：结论标为「已验证」「推断（待验证）」或「未知」。获得
  修改许可后，在任何可能改变样本的操作前复制原件，记录原件哈希以及适用的
  字节和偏移，并仅对工作副本操作。
- **merge 而非 replace**：门禁与既有同意条款不变，冲突时优先于本节。

## 授权门禁（硬性）

- 对任何目标动手前，按平台初始化当前分析项目的 `work/<case>/scope.md`：
  - Windows：`powershell -File skills/scripts/case-init.ps1 -Hint "<任务>"`
  - Linux / macOS / Kali：`bash skills/scripts/case-init.sh --hint "<任务>"`
- 本地离线样本可使用 `offline-sample` preset；`auth.status=granted` + 明确 sample 才可进入 ACT。
- `auth.status=granted` + 合法 `network_profile` / offline sample 就绪前**禁止 ACT**；`case-guard --force` / `-Force` 不得绕过这个硬门。
- 证据链：`skills/ops/evidence-finding-path.md`；角色：`skills/ops/role-map.md`

## 首次运行（激活且获批后）

`skills/tool-index.md` 是 gitignored 的生成文件。仅在用户明确激活本包、审阅命令与副作用并同意后，才按平台运行：

```text
Windows:           powershell -NoProfile -ExecutionPolicy Bypass -File skills/scripts/refresh-tool-index.ps1
Linux / macOS:     bash skills/scripts/refresh-tool-index.sh
Kali:              bash kali/scripts/refresh-tool-index.sh
```

缺工具 → 使用同平台 bootstrap：Windows `skills/scripts/bootstrap-reverse.ps1`；Linux / macOS `skills/scripts/bootstrap-reverse.sh`；Kali `kali/scripts/bootstrap-reverse.sh`（清单能力，禁止猜路径）。

## 测试（改动后必跑）

```text
Windows / PowerShell（路由回归读取 routing-benchmark.json）：
  powershell -NoProfile -ExecutionPolicy Bypass -File skills/scripts/test-routing.ps1
  powershell -NoProfile -ExecutionPolicy Bypass -File skills/scripts/verify-routing-coherence.ps1
  powershell -NoProfile -ExecutionPolicy Bypass -File skills/scripts/smoke.ps1

Linux / macOS routing parity:
  bash skills/scripts/test-routing.sh
  bash skills/scripts/test-bootstrap-manifest.sh
```

## 客户端边界

- 路由核心、测试和工具清单必须与具体 AI 客户端解耦。
- Claude Code、Codex、Cursor、OpenCode 等客户端只能通过各自适配层接入，不得成为仓库默认身份或核心配置依赖。
- `skills/INDEX.md` 由 `extract-summaries.ps1` 从全部 `SKILL.md` 动态生成，不硬编码客户端或模块数量。
