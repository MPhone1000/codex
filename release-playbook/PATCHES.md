# 内部补丁核对表

本表记录需要跨版本保留的行为，不是固定的源码行号。基线：`rust-v0.180.0`。先读[发布手册](README.md)，从上一版**已发布标签**提取补丁；不要把 `main` 的同步合并提交移植回候选分支。

逐项对照新旧请求、配置或产物。上游已经实现等价行为时可去掉重复补丁，但保留回归检查；行为改变、移除或无法验证时在适配提交中注明。下表中的源码路径相对于 `codex-rs/`，测试名可用作 Cargo 过滤器。

## 请求与会话

| 需要保留的行为 | 主要入口 | 验证 |
| --- | --- | --- |
| 普通 fork、临时/持久化侧聊和冷恢复沿用原始路由；`session-id` 和 `extra` JSON 的 `session_id` 相同。`thread-id` 和请求体 `client_metadata.session_id` 保留分支身份。不能通过丢弃加密历史规避错误。 | `history/src/lib.rs`、`rollout/src/recorder.rs`、`core/src/session/session.rs`、`core/src/client.rs`、`codex-api/src/requests/headers.rs` | `attached_side_chat_preserves_model_context_on_cold_resume`、`nested_forks_keep_root_routing_without_overriding_cache_policy`、`ephemeral_fork_shares_cache_routing_but_keeps_session_identity` |
| 子 Agent 保留父会话和自己的线程 ID，审核会话路由优先；显式缓存键或省略策略不改变请求头。 | `core/src/client.rs`、`core/src/session/session.rs` | `resumed_forked_child_preserves_persisted_parent_wire_session_id`、`prompt_cache_key::`；核对 HTTP 和 WebSocket |
| `model_max_output_tokens` 能从配置传到 Responses 请求；未配置时不发送该字段。 | `config/src/config_toml.rs`、`core/src/config/mod.rs`、`codex-api/src/common.rs`、`core/config.schema.json` | `configured_max_output_tokens_reaches_responses_request`、`responses_request_omits_absent_max_output_tokens` |
| `retry_429` 缺省为 false，可按 provider 开启；Azure 不默认使用远端压缩，显式能力配置优先。 | `model-provider-info/src/lib.rs`、`model-provider/src/capabilities.rs` | `retry_429`、`azure_remote_compaction_requires_explicit_capability_override` |
| Responses Lite 的 functions 命名空间描述不能为空；Code Mode 的 exec 输出不能再次按通用预算截断。 | `tools/src/responses_api.rs`、`core/src/context_manager/history.rs` | `responses_lite_uses_non_empty_functions_namespace_description`、`record_items_preserves_code_mode_exec_output_after_exec_budgeting` |
| Multi-Agent V2 等待上限 14,400,000 ms，默认等待仍为 30,000 ms。MCP OAuth 存储 Auto 选择文件，发布版显式 Keyring 仍有效。 | `core/src/config/mod.rs`、`features/src/feature_configs.rs`、`core/config.schema.json` | `multi_agent_v2_rejects_invalid_wait_timeouts`、`multi_agent_v2_wait_guidance_uses_overridable_developer_instructions`、`local_dev_builds_force_file_mcp_oauth_store_modes`；检查发布版 Auto 分支 |

## 安装和发布（仓库根目录）

- `scripts/install/install.sh`：默认 Azure；`--ark` 使用 endpoint ID 和安装时密钥，备份后替换主配置，权限 0600。只有显式指定模板才安装目录；错误模板和校验失败不得破坏旧安装。两种模式保留 `xhigh`、64,000 输出上限和 `ignore_default_excludes = true`。不要把真实密钥写进测试或发布说明。
- `scripts/install/build_ark_model_templates.py`：用本版 `codex-rs/models-manager/models.json` 生成可选模板。检查 `scripts/install/install.ps1` 与发布资产地址，不将 Unix 专属选项误写为跨平台能力。
- `.github/workflows/internal-rust-release.yml`、`codex-cli/scripts/install_native_deps.py`：核对四个构建目标、工具链和 Git 拉取重试、V8 校验、musl 工具、符号归档、rg、完整包和校验文件。Linux 的 bwrap 必须先 strip 再计算并嵌入摘要。逐平台运行 daemon 启动检查。
- x86_64 musl：启用上游 `CODEX_MUSL_RELEASE_LINK_FLAGS=1`，不得清空 `RUSTFLAGS` 或用空 `CARGO_ENCODED_RUSTFLAGS` 遮蔽它。确认发布日志包含 LLD 版本、单线程链接、ICF 和打包重定位参数；关闭本地 ThinLTO，保留资源采样和符号归档。
- `.github/workflows/bazel.yml`、`sdk.yml`：检查 fork 的 runner 和上游专用作业限制。锁文件使用当前 workspace 版本，不携带上一版本号。发布成功后才允许按已审核的 main SHA 同步。

## 针对性检查示例

在仓库根目录执行安装器测试（Python 3.11+）和工作流检查：

```bash
python3 scripts/install/test_internal_install_sh.py
actionlint .github/workflows/internal-rust-release.yml
git diff --check rust-v0.180.0 HEAD
```

在 `codex-rs/` 执行（按目标版本调整上面的标签；网络测试需允许本地回环，检查输出中没有跳过提示）：

```bash
export RUST_MIN_STACK=8388608
cargo test --locked -p codex-core --test all -- prompt_cache_key:: attached_side_chat_preserves_model_context_on_cold_resume resumed_forked_child_preserves_persisted_parent_wire_session_id configured_max_output_tokens_reaches_responses_request responses_websocket_restored_history_metric
cargo test --locked -p codex-core --lib -- record_items_preserves_code_mode_exec_output_after_exec_budgeting multi_agent_v2_rejects_invalid_wait_timeouts local_dev_builds_force_file_mcp_oauth_store_modes
cargo test --locked -p codex-api --test clients -- responses_request_omits_absent_max_output_tokens responses_client_sends_extra_headers
cargo test --locked -p codex-model-provider-info --lib retry_429
cargo test --locked -p codex-model-provider --lib azure_remote_compaction_requires_explicit_capability_override
cargo test --locked -p codex-tools --lib responses_lite_uses_non_empty_functions_namespace_description
cargo check --locked -p codex-cli -p codex-app-server
```

确认过滤器命中了预期测试。快照变化要逐项检查原因，不能仅因能编译或快照已更新就判定行为一致。
