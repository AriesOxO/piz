# Changelog / 更新日志

All notable changes to this project will be documented in this file.
本文件记录项目的所有重要变更。

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).
格式基于 [Keep a Changelog](https://keepachangelog.com/)，版本号遵循[语义化版本](https://semver.org/)规范。

---

## [0.3.5] - 2026-12-22

### Improved / 优化

- Confirmation defaults to Cancel. Edited commands are checked again and require explicit confirmation.
- 确认菜单默认选中取消。编辑命令后会重新检查风险，并要求再次确认。
- Setup hides API keys, restricts Unix config permissions to the owner and disables automatic execution by default for new configurations.
- 配置向导隐藏密钥输入，Unix 配置文件仅限所有者读写，新配置默认关闭自动执行。

### Fixed / 修复

- Multi-candidate requests bypass single-result cache entries and offer cancellation. Cancelling a translation no longer records an earlier execution.
- 多候选请求跳过单条缓存，支持直接取消。取消翻译后不会误记上次执行结果。
- Shell integrations pass pipe requests through directly. Missing input and conflicting flags produce actionable errors.
- Shell 集成直接转发管道请求，缺少输入或参数冲突时给出明确提示。
- Releases include SHA-256 checksums for all six packages. Updates check architecture, bound download sizes and stage verified binaries before replacement.
- 发布包附带全部六个文件的 SHA-256 校验清单。更新时严格匹配架构、限制下载大小，并在替换前暂存已验证的程序。

## [0.3.4] - 2026-04-11

### Improved / 优化

- **Shell-aware execution**: Commands now execute with the detected target shell on Unix-like systems (`bash`/`zsh`/`fish`) instead of always falling back to `sh`
- **Shell 语义对齐**：类 Unix 系统下按目标 Shell（`bash`/`zsh`/`fish`）执行命令，不再一律回退到 `sh`
- **Workspace context discovery**: Git repository and package manager detection now walks parent directories, preserving correct context in nested folders and monorepos
- **上下文探测升级**：Git 仓库和包管理器检测改为向上递归查找，在子目录和 monorepo 中保持正确上下文
- **Safer auto-confirm**: `auto_confirm_safe` now applies only to a conservative local read-only whitelist instead of any command merely labeled `safe`
- **自动执行收紧**：`auto_confirm_safe` 仅对白名单内的本地只读命令生效，不再对所有被标记为 `safe` 的命令直接放行
- **Verified self-update**: `piz update` now requires a release checksum asset and verifies SHA-256 before extraction and binary replacement
- **更新链路校验**：`piz update` 现在要求 release 提供 checksum 文件，并在解压替换前完成 SHA-256 校验

### Fixed / 修复

- Prevented shell syntax drift where prompts generated shell-specific syntax but the runtime executed under a different shell
- 修复了 Prompt 生成特定 Shell 语法但运行时使用另一种 Shell 执行导致的偏差
- Prevented unverified release assets from being installed during self-update
- 修复了自更新过程中未校验 release 资产即可安装的问题

## [0.3.3] - 2026-04-10

### Added / 新增

- **Regenerate option**: Press `[r]` in the confirmation menu to skip cache and re-query the LLM
- **重新生成选项**：在确认菜单按 `[r]` 跳过缓存重新请求 LLM，无需手动清缓存
- **Command sanitization**: Auto-strips leading garbage characters (`:`, `$`, `>`) from LLM output, improving compatibility with smaller models
- **命令清洗**：自动去除 LLM 输出的前导垃圾字符（`:`, `$`, `>`），提升中小模型兼容性
- **No-op command rejection**: Empty commands, `:`, `true`, and `noop` are rejected instead of being cached or executed
- **空命令拦截**：空命令、`:`、`true`、`noop` 等无效命令被拒绝，不再缓存或执行

### Improved / 优化

- **Cache key includes model**: Switching LLM models auto-invalidates stale cache entries (key now includes backend:model)
- **缓存隔离**：缓存 key 加入 model 标识，切换模型后旧缓存自动失效
- **Cache key includes package manager**: Context-sensitive queries (e.g. "build project") return correct results per project type
- **上下文感知缓存**：缓存 key 加入包管理器信息，相同查询在不同项目类型下返回正确结果
- **Default cache TTL reduced from 168h to 48h**: Shorter window for LLM errors to persist
- **默认缓存 TTL 从 168h 降至 48h**：缩短错误结果的影响窗口
- Total tests: 400 (355 unit + 45 integration)
- 测试总数：400（355 单元 + 45 集成）

---

## [0.3.2] - 2026-03-19

### Improved / 优化

- Introduced `ExecContext` and `ChatConfig` structs to eliminate `#[allow(clippy::too_many_arguments)]` in `handle_command_with_autofix` and `run_chat`
- 引入 `ExecContext` 和 `ChatConfig` 结构体，消除 `handle_command_with_autofix` 和 `run_chat` 的过多参数警告
- Extracted `truncate_history()` as a standalone testable function with 7 unit tests for history truncation logic
- 将 `truncate_history()` 提取为独立可测试函数，新增 7 个历史截断逻辑单元测试
- Added 9 shell script syntax validation tests for `shell_init.rs` (brace balance, path slashes, eval file cleanup, subcommand passthrough)
- 为 `shell_init.rs` 新增 9 个脚本语法验证测试（括号平衡、路径斜杠方向、eval 文件清理、子命令透传）
- Replaced silent `unwrap_or_default()` with logged error for explanation fetch failures
- 将解释获取的静默 `unwrap_or_default()` 替换为带日志的错误处理
- Added `SAFETY` comments to both `unsafe` blocks (Windows VT100 console setup, GBK decoding)
- 为两处 `unsafe` 块添加 `SAFETY` 注释（Windows VT100 控制台设置、GBK 解码）
- Replaced `panic!` with `unreachable!` in CLI test assertions for better semantics
- 测试中的 `panic!` 替换为语义更精确的 `unreachable!`
- Added pre-push checklist to `CLAUDE.md` enforcing `cargo fmt`, `cargo clippy`, `cargo test` before push
- 在 `CLAUDE.md` 中添加推送前必须执行的检查规范
- Updated documentation: test counts (190→437), added `/detail` to chat commands, added missing test files to architecture diagram
- 更新文档：测试数量（190→437）、聊天模式补充 `/detail` 命令、架构图补充测试文件
- Total tests: 437 (344 unit + 45 integration + 48 windows shell)
- 测试总数：437（344 单元 + 45 集成 + 48 环境）

## [0.3.1] - 2026-03-18

### Fixed / 修复

- PowerShell init syntax: changed `Invoke-Expression (piz init powershell | Out-String)` to pipeline style `piz init powershell | Out-String | Invoke-Expression` for better compatibility
- PowerShell 初始化语法：将 `Invoke-Expression (piz init powershell | Out-String)` 改为管道风格 `piz init powershell | Out-String | Invoke-Expression`，提升兼容性

### Added / 新增

- VHS tape demo scripts for basic, explain, and multi-candidate modes
- VHS tape 演示脚本，覆盖基础、解释和多候选模式

## [0.3.0] - 2026-03-17

### Added / 新增

- Inline command explanation: show parameter-by-parameter breakdown before the confirmation menu, helping users understand generated commands without leaving piz
- 内联命令解释：在确认菜单前展示逐参数分解说明，用户无需离开 piz 即可理解生成的命令
- Config option `show_explanation` (default `false`) to always show explanations
- 配置项 `show_explanation`（默认 `false`），开启后始终显示命令解释
- CLI flag `-d`/`--detail` to enable explanation for a single invocation
- CLI 标志 `-d`/`--detail`，单次调用时临时开启命令解释
- Chat mode `/detail` slash command to toggle explanations on/off during a session
- 聊天模式 `/detail` 斜杠命令，会话中切换命令解释开关
- Pipe mode: explanation output to stderr (command stays on stdout)
- 管道模式：解释内容输出到 stderr（命令保持 stdout 输出）
- Explanation caching in SQLite alongside commands, with backfill for cache hits missing explanations
- 命令解释与命令一起缓存在 SQLite 中，缓存命中但缺少解释时自动补充
- SQLite schema migration: auto-adds `explanation` column to existing databases
- SQLite 架构迁移：自动为现有数据库添加 `explanation` 列
- `ParsedCommand` struct replacing tuple returns for cleaner response parsing
- `ParsedCommand` 结构体替代元组返回值，使响应解析更清晰
- 208 tests (198 unit + 10 integration)
- 208 个测试（198 单元测试 + 10 集成测试）

## [0.2.9] - 2026-03-17

### Fixed / 修复

- OpenAI-compatible URL normalization: `build_url()` handles plain domain, `/v1` suffix, and full endpoint forms, preventing `/v1/v1/...` duplication
- OpenAI 兼容 URL 规范化：`build_url()` 处理纯域名、`/v1` 后缀和完整端点三种形式，防止 `/v1/v1/...` 重复拼接
- Temperature compatibility: omit temperature for models that don't support it (e.g. kimi-k2.5), with automatic 400-error retry without temperature
- 温度兼容性：对不支持 temperature 的模型（如 kimi-k2.5）自动省略该参数，400 错误时自动去掉 temperature 重试
- `piz config` now masks API keys by default (`--show` behavior); `--raw` takes priority over `--show` for unmasked output
- `piz config` 默认脱敏显示 API 密钥（`--show` 行为）；`--raw` 优先级高于 `--show`，显示原始值
- `install.sh`: create `/usr/local/bin` if it does not exist
- `install.sh`：若 `/usr/local/bin` 不存在则自动创建
- Respect `HOME`/`USERPROFILE` env vars in `piz_dir()` for cross-platform compatibility (fixes temp dir issues in integration tests)
- `piz_dir()` 优先读取 `HOME`/`USERPROFILE` 环境变量，提升跨平台兼容性（修复集成测试临时目录问题）

## [0.2.7] - 2026-03-17

### Added / 新增

- Built-in shell aliases: `p` (piz), `pf` (piz fix), `pc` (piz chat), generated by `piz init <shell>`
- 内置 Shell 别名：`p`（piz）、`pf`（piz fix）、`pc`（piz chat），由 `piz init <shell>` 生成
- Homebrew tap support: `brew install AriesOxO/tap/piz` with formula template and automated release workflow
- Homebrew tap 支持：`brew install AriesOxO/tap/piz`，含 formula 模板和自动化发布工作流

## [0.2.6] - 2026-03-17

### Fixed / 修复

- `piz update` download now supports proxy via `https_proxy`/`HTTPS_PROXY`/`ALL_PROXY` environment variables
- `piz update` 下载现在支持通过 `https_proxy`/`HTTPS_PROXY`/`ALL_PROXY` 环境变量设置代理
- Support `GITHUB_MIRROR` env var for GitHub download acceleration (e.g. `export GITHUB_MIRROR=https://mirror.ghproxy.com`)
- 支持 `GITHUB_MIRROR` 环境变量加速 GitHub 下载（如 `export GITHUB_MIRROR=https://mirror.ghproxy.com`）
- Download failure now shows actionable hint with proxy/mirror setup instructions
- 下载失败时显示代理/镜像配置提示，方便用户排查
- Added `socks` feature to reqwest for SOCKS5 proxy support
- 为 reqwest 添加 `socks` feature，支持 SOCKS5 代理
- Switched Linux builds from glibc to musl for universal compatibility (no more glibc version dependency)
- Linux 构建从 glibc 切换到 musl，实现通用兼容性（不再依赖 glibc 版本）
- Updated `install.sh` to match new release asset naming convention
- 更新 `install.sh` 以匹配新的发布产物命名规范

## [0.2.5] - 2026-03-17

### Added / 新增

- New injection detection patterns: `LD_PRELOAD` exploitation, `HISTFILE` suppression, process substitution redirection (`3<>`)
- 新增注入检测模式：`LD_PRELOAD` 利用、`HISTFILE` 抑制、进程替换重定向（`3<>`）
- Security policy (`SECURITY.md`), Code of Conduct, PR template for open-source governance
- 添加安全策略（`SECURITY.md`）、行为准则、PR 模板，完善开源治理
- CI: security audit (`cargo-audit`, non-blocking) for dependency vulnerability detection
- CI：安全审计（`cargo-audit`，非阻塞）用于依赖漏洞检测

### Fixed / 修复

- Enabled ANSI color support on Windows PowerShell 5.1
- 修复 Windows PowerShell 5.1 上 ANSI 颜色支持
- Extracted common retry/error handling helpers in LLM backends, reducing code duplication
- 提取 LLM 后端通用重试/错误处理辅助函数，减少代码重复
- Improved error handling in chat history loading and update state (no longer silently swallows errors)
- 改善聊天历史加载和更新状态的错误处理（不再静默吞掉错误）
- Removed reference to non-existent `tests/manual/` directory in CONTRIBUTING.md
- 移除 CONTRIBUTING.md 中对不存在的 `tests/manual/` 目录的引用
- CI: removed MSRV 1.70 check (binary distribution, not a library), merged fmt+clippy into single lint job, dropped macOS test runner
- CI：移除 MSRV 1.70 检查（二进制分发无需兼容旧版 Rust），合并 fmt+clippy 为单一 lint job，去掉 macOS 测试（无平台特有代码）
- Release: cleaned artifact filenames, removed 'unknown' from Linux asset names
- Release：清理产物文件名，移除 Linux 资产名中的 'unknown'

## [0.2.3] - 2026-03-17

### Added / 新增

- Shell integration: `piz init <shell>` generates wrapper functions for bash/zsh/fish/PowerShell, enabling cd/export/source to work correctly in the current shell
- Shell 集成：`piz init <shell>` 生成 Shell 包装函数（bash/zsh/fish/PowerShell），使 cd/export/source 等命令在当前 Shell 中正确生效
- Eval mode (`--eval`): show UI normally, output confirmed command for shell wrapper to eval
- Eval 模式（`--eval`）：正常显示 UI，确认后将命令输出给 Shell 包装函数执行
- API-level JSON mode for OpenAI (`response_format`), Gemini (`responseMimeType`), Ollama (`format: json`)
- 启用 API 级 JSON 模式：OpenAI（`response_format`）、Gemini（`responseMimeType`）、Ollama（`format: json`）
- Structural regex fallback for broken JSON parsing (unescaped Windows path backslashes)
- 结构化正则回退解析，处理无效 JSON（Windows 路径反斜杠未转义问题）
- Manual test scripts for 25 complex scenarios (PowerShell + bash)
- 25 个复杂场景手动测试脚本（PowerShell + bash）

### Fixed / 修复

- Cache only after successful command execution, preventing failed commands from polluting cache
- 仅在命令成功执行后写入缓存，防止失败命令污染缓存
- Removed dangerous Level 4 raw-text-as-command fallback in response parsing
- 移除危险的第 4 级原始文本回退解析，防止 JSON 垃圾被当作命令执行
- Unified shell detection in executor with context module (parent-process based), replacing unreliable PSModulePath check
- 统一 executor 与 context 模块的 Shell 检测逻辑（基于父进程），替换不可靠的 PSModulePath 检查
- Non-invasive encoding: removed `[Console]::OutputEncoding` and `chcp 65001` prefixes, rely on GBK decode fallback
- 零侵入编码处理：移除 `[Console]::OutputEncoding` 和 `chcp 65001` 前缀，依赖 GBK 解码回退
- Added JSON backslash escaping instructions to all LLM prompts
- 在所有 LLM 提示词中添加 JSON 反斜杠转义说明

## [0.2.2] - 2026-03-17

### Added / 新增

- Self-update feature: `piz update` checks GitHub Releases, downloads and upgrades in-place with rollback on failure
- 自更新功能：`piz update` 检查 GitHub Releases，就地下载升级，失败自动回滚
- Background update check on each run (at most once per 24h), shows hint when new version available
- 每次运行后台检查更新（每 24 小时最多一次），有新版本时提示用户
- Two upgrade options: overwrite install or uninstall-then-reinstall, user chooses interactively
- 两种升级方式：覆盖安装或卸载后重装，用户交互式选择

### Fixed / 修复

- PowerShell: `Set-Location D:` goes to last visited path, not drive root; now generates `cd D:\` instead
- PowerShell：`Set-Location D:` 会跳转到上次访问路径而非盘符根目录，现在改为生成 `cd D:\`
- cmd.exe: added `cd /d` hint for cross-drive navigation
- cmd.exe：添加 `cd /d` 提示用于跨盘符切换

### Removed / 移除

- Japanese (ja) language support removed, now supports Chinese (zh) and English (en) only
- 移除日文（ja）语言支持，现仅支持中文（zh）和英文（en）

## [0.2.1] - 2026-03-17

### Fixed / 修复

- Windows shell detection: replaced `PSModulePath` env var check with WMIC parent process name detection, fixing cmd.exe being misidentified as PowerShell
- Windows Shell 检测：使用 WMIC 父进程名称检测替代 `PSModulePath` 环境变量检查，修复 cmd.exe 被错误识别为 PowerShell 的问题

## [0.2.0] - 2026-03-16

### Added / 新增

- Interactive chat mode (`piz chat`) with multi-turn context, `/help`, `/clear`, `/history` commands, and persistent history (`~/.piz/chat_history.json`)
- 交互式聊天模式（`piz chat`），支持多轮上下文、`/help`、`/clear`、`/history` 命令及持久化历史记录（`~/.piz/chat_history.json`）
- Multi-candidate command generation (`piz -n 3 list files`) with interactive selection
- 多候选命令生成（`piz -n 3 list files`），支持交互式选择
- Execution history tracking (`piz history`, `piz history <search> -l <limit>`)
- 执行历史记录（`piz history`、`piz history <search> -l <limit>`）
- Shell completion generation (`piz completions bash/zsh/fish/powershell`)
- Shell 补全脚本生成（`piz completions bash/zsh/fish/powershell`）
- Pipe mode (`piz --pipe`) for script-friendly output (command only, no UI)
- 管道模式（`piz --pipe`），输出纯命令文本，适合脚本集成
- Config management: `piz config --show` (API keys masked), `piz config --reset`
- 配置管理：`piz config --show`（API 密钥脱敏显示）、`piz config --reset`
- `--verbose` flag for debugging LLM prompts and responses
- `--verbose` 标志，用于调试 LLM 提示词和响应内容
- `NO_COLOR` environment variable support
- 支持 `NO_COLOR` 环境变量禁用彩色输出
- Cache LRU eviction with configurable `cache_max_entries` (default 1000)
- 缓存 LRU 淘汰策略，可配置 `cache_max_entries`（默认 1000）
- Cache expired entry cleanup on open
- 缓存启动时自动清理过期条目
- Injection detection on cached commands with automatic purge of poisoned entries
- 对缓存命令进行注入检测，自动清除被污染的条目
- New injection patterns: `curl -K` config file attack, `xargs rm`, `find -delete`, `find -exec rm`
- 新增注入检测模式：`curl -K` 配置文件攻击、`xargs rm`、`find -delete`、`find -exec rm`
- Injection detection messages internationalized (zh/en) via `InjectionReason` enum
- 注入检测消息国际化（中/英/日），通过 `InjectionReason` 枚举实现
- API retry with exponential backoff for 429/5xx errors (all backends)
- API 请求重试与指数退避，适用于 429/5xx 错误（所有后端）
- Unified `temperature` (0.1) and `max_tokens` (2048) across all LLM backends
- 统一所有 LLM 后端的 `temperature`（0.1）和 `max_tokens`（2048）参数
- Enhanced system context: architecture detection, git repo detection, package manager detection
- 增强系统上下文：CPU 架构检测、Git 仓库检测、包管理器检测
- Fish shell syntax hints in prompts
- 提示词中添加 Fish shell 语法提示
- PowerShell examples in prompts
- 提示词中添加 PowerShell 示例
- Auto-fix visual diff display (red strikethrough → green bold)
- 自动修复可视化差异显示（红色删除线 → 绿色加粗）
- Auto-fix retry loop for `piz fix` subcommand (up to 3 retries)
- `piz fix` 子命令自动修复重试循环（最多 3 次）
- Configurable `chat_history_size` in config
- 可配置 `chat_history_size` 聊天历史条数
- 157 tests (149 unit + 8 integration)
- 157 个测试（149 单元测试 + 8 集成测试）

### Changed / 变更

- Cache is now opened once per request instead of 3 times (performance improvement)
- 缓存每次请求仅打开一次，替代之前的 3 次（性能优化）
- `try_auto_fix()` moved from `main.rs` to `fix.rs` for better code organization
- `try_auto_fix()` 从 `main.rs` 移至 `fix.rs`，改善代码组织
- Danger level boundaries refined in prompt engineering
- 细化提示词中的危险等级判定边界

### Fixed / 修复

- Comprehensive code review fixes (security, bugs, robustness) from v0.1.1
- 全面代码审查修复（安全性、Bug、健壮性），基于 v0.1.1 版本

## [0.1.1] - 2026-03-16

### Fixed / 修复

- Windows console encoding (GBK garbled text) resolved
- 修复 Windows 控制台编码问题（GBK 乱码）
- Auto-fix on command failure with up to 3 retries
- 命令执行失败时自动修复，最多重试 3 次

## [0.1.0] - 2026-03-16

### Added / 新增

- Core natural language to shell command translation
- 核心功能：自然语言转 Shell 命令
- 4-level LLM response parsing fallback (JSON → embedded JSON → backtick → raw text)
- 4 级 LLM 响应解析回退（JSON → 内嵌 JSON → 反引号 → 纯文本）
- Multi-backend LLM support: OpenAI (with custom base_url), Claude, Gemini, Ollama
- 多后端 LLM 支持：OpenAI（可自定义 base_url）、Claude、Gemini、Ollama
- Dual danger detection: regex patterns + LLM classification
- 双重危险检测：正则表达式模式匹配 + LLM 分类
- Three danger levels: safe, warning, dangerous
- 三级危险等级：安全、警告、危险
- Command explain mode (`piz -e`)
- 命令解释模式（`piz -e`）
- Command fix mode (`piz fix`) with last_exec.json + shell history fallback
- 命令修复模式（`piz fix`），支持 last_exec.json + Shell 历史回退
- SQLite cache with SHA256 key and configurable TTL
- SQLite 缓存，SHA256 键值，可配置 TTL
- Interactive confirmation UI (Y/n/e) with editor support
- 交互式确认界面（Y/n/e），支持编辑器修改
- TOML configuration file (`~/.piz/config.toml`)
- TOML 配置文件（`~/.piz/config.toml`）
- Interactive configuration wizard with provider presets (OpenAI, DeepSeek, SiliconFlow, Moonshot, etc.)
- 交互式配置向导，内置供应商预设（OpenAI、DeepSeek、SiliconFlow、Moonshot 等）
- Multi-language UI support: Chinese (zh), English (en)
- 多语言 UI 支持：中文（zh）、英文（en）
- System context injection (OS, shell, cwd) into prompts
- 系统上下文注入提示词（操作系统、Shell、当前目录）
- Cross-platform support: Windows (PowerShell/cmd), macOS, Linux (bash/zsh)
- 跨平台支持：Windows（PowerShell/cmd）、macOS、Linux（bash/zsh）
- Prompt optimization: few-shot examples, shell-specific syntax hints, explicit language directives
- 提示词优化：few-shot 示例、Shell 特定语法提示、明确语言指令
- 初始 Beta 版本，包含核心 CLI 框架
- Multi-platform release pipeline with MSI/deb packaging and install scripts
- 多平台发布流水线，支持 MSI/deb 打包和安装脚本
- Gemini backend and expanded provider presets
- Gemini 后端及扩展供应商预设
- Security hardening: refusal detection and injection prevention
- 安全加固：拒绝检测和注入防御
