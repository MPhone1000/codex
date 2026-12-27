# Codex驱动的内部Rust发布操作手册

本操作手册是`MPhone1000/codex`中内部Rust发布的唯一权威来源。

流程设计尽量精简：

- 通过`candidate/queue/rust-vX.Y.Z`分支跟踪上游
- 通过`workflow_dispatch`手动触发`.github/workflows/internal-rust-release.yml`
- 将自定义安装脚本保留在发布资产中（`scripts/install/install.sh`、`scripts/install/install.ps1`）

无需自动上游跟踪、队列提升或仅标签触发的流程。

## 1. 前置条件

开始之前：

1. `gh auth status`对`MPhone1000/codex`处于健康状态。
2. 本地远程仓库已配置：
   - `origin` -> `MPhone1000/codex`
   - `upstream` -> `openai/codex`
3. 工作区干净。

## 2. 分支约定

- 上游源标签格式：`rust-vX.Y.Z`。
- 候选分支格式：`candidate/queue/rust-vX.Y.Z`。
- 内部发布标签格式：`internal-rust-vX.Y.Z`。

`candidate/queue/rust-vX.Y.Z`是发布跟进所需的唯一跟踪分支。

## 3. 跟进上游并创建候选分支

将下面的`rust-vX.Y.Z`替换为目标发布版本，例如`rust-v0.125.0`。

### 步骤A：拉取与预检查

```bash
git fetch origin
git fetch upstream --tags
gh release view rust-vX.Y.Z --repo openai/codex
```

### 步骤B：从上游标签创建候选分支

```bash
git switch -c candidate/queue/rust-vX.Y.Z rust-vX.Y.Z
```

## 4. 移植Fork补丁（先进行语义对齐）

以最近一次成功发布的内部标签为准，而不是按提交时间猜测分支。检查对应候选分支在发布后有无修复；未发布的修复需单独审核、移植。不要从 `main` 重放同步提交。

以下示例在 Bash 中执行，替换为**上一版**标签。若内部标签带修订后缀，仍以对应的上游基础版本计算差异。

```bash
prev_upstream_tag=rust-v0.179.0
prev_release=internal-rust-v0.179.0
git fetch origin "refs/tags/$prev_release:refs/tags/$prev_release"
gh release view "$prev_release" --repo MPhone1000/codex
git merge-base --is-ancestor "$prev_upstream_tag" "$prev_release" || exit 1
git log --oneline "$prev_release..origin/candidate/queue/$prev_upstream_tag"
git log --reverse --no-merges --oneline "$prev_upstream_tag..$prev_release"
```

按输出顺序逐个执行 `git cherry-pick -x <commit>`。遇到冲突时停止，核对上游语义后再继续。已经包含在整合提交中的历史补丁不要重复应用。新修复和回归测试尽量单独提交。

按以下顺序维护候选分支的补丁栈：

1. 稳定的内部修复提交，应持续向前携带
2. 一个针对当前分支的适配/整合提交，用于发布特定的对齐
3. 不稳定或仍在验证中的修复提交，应保持易于修改、删除或移动

当某个修复变得稳定后，在下次清理操作中将其移至适配提交之下。将发布特定的变动、冲突解决、快照刷新以及操作手册维护保留在适配提交中，以便可复用的修复栈保持清晰。

冲突处理策略：

- 保留fork行为，根据上游变化调整实现
- 不要求固定的提交哈希值
- 如果cherry-pick无法干净地继续，请手动移植变更并以清晰、可审查的形式提交

## 5. 验证并发布候选分支

先逐项核对 [PATCHES.md](PATCHES.md) 中的行为和回归测试，记录验证结果及未覆盖项。重点检查请求实际收到的路由 ID、安装后的配置和打包产物，不以编译成功代替行为验证。新增、移除或变更内部补丁时同步更新清单。

```bash
git diff --check rust-vX.Y.Z HEAD
git status --short
```

根据仓库策略，对受影响的Crate运行相关的格式化/测试，然后推送：

```bash
git push -u origin candidate/queue/rust-vX.Y.Z
```

## 6. 直接触发内部发布Action

必须通过`--ref`指定候选分支，以确保GitHub使用候选分支中的最新工作流定义，而不是默认分支中的旧版本。

发布版本时将 `release_ref` 固定为已推送的提交。默认不写 `main`；下面示例同时请求成功后同步。先审查 `main` 上的独有变更，确认没有需单独保留的改动，否则停止并先移植。

```bash
candidate=candidate/queue/rust-vX.Y.Z
git fetch origin main "$candidate"
release_sha=$(git rev-parse "origin/$candidate")
main_sha=$(git rev-parse origin/main)
git log --first-parent -10 --oneline "$main_sha"
git diff --stat "$main_sha" "$release_sha" -- release-playbook scripts/install .github/workflows
```

确认后执行（只发布时省略 `expected_main_sha`）：

```bash
gh workflow run internal-rust-release.yml --ref "$candidate" -R MPhone1000/codex \
  -f upstream_tag=rust-vX.Y.Z -f release_ref="$release_sha" \
  -f internal_tag=internal-rust-vX.Y.Z -f publish=true -f expected_main_sha="$main_sha"
```

仅进行空跑捆绑：

```bash
gh workflow run internal-rust-release.yml --ref candidate/queue/rust-vX.Y.Z -R MPhone1000/codex -f upstream_tag=rust-vX.Y.Z -f release_ref=candidate/queue/rust-vX.Y.Z -f internal_tag=internal-rust-vX.Y.Z-dryrun -f publish=false
```

## 7. 验证输出

对于已发布的版本：

```bash
gh release view internal-rust-vX.Y.Z --repo MPhone1000/codex
```

确认：

- 发布存在，且具有预期的标签/版本
- 发布说明包含上游标签和补丁栈
- 发布资产包含内部二进制文件、`config.schema.json`、`install.sh`、`install.ps1`以及`rg`捆绑包
- 支持 Ark 的发布还包含从同版本内置模型目录生成的 `ark-model-templates.tar.gz` 及其 `.sha256` 校验文件
- macOS/Linux 完整包为 `codex-package-<target>.tar.gz`，同时提供 `.sha256` 校验文件；包内包含 manifest、CLI、code-mode host、`codex-exec-server`、`rg`，Linux 还包含 `bwrap`，其 SHA-256 会嵌入 CLI 并在打包后核对
- 完整包通过 daemon 启动检查后才能发布；自定义安装脚本将包安装到 `packages/internal/releases`，保留内部安装标识

对于空跑发布，验证工作流运行中上传的`internal-release-dry-run-*`工件。

## 8. 纠正性发布

若已发布的补丁有误，请修复候选分支，并使用新标签（例如 `internal-rust-vX.Y.Z-fix.1`）重新发布，不要移动旧标签。

可选的 `sync-main` 作业在正式发布成功后验证候选分支、发布标签与指定 SHA 一致，以审核过的 `main` 为第一父提交、发布提交为第二父提交，使用发布版的完整文件树，非强制推送。不会把 `main` 的历史合回候选分支。

若同步失败，先核对 Release 是否已经发布、分支是否变化以及 Actions 写权限。不要为重试同步而重复发布或强推。完成后用 `git fetch origin main --tags` 和 `git diff --exit-code internal-rust-vX.Y.Z origin/main` 核对文件树。

## 9. 安装时选择 Ark（macOS / Linux）

```bash
export CODEX_INSTALL_ARK_MODEL="ep-<your-endpoint-id>"
export CODEX_INSTALL_ARK_BASE_URL="https://<your-ark-host>/api/v3"
# 可选：选择一个当前版本支持的内置模型模板
# export CODEX_INSTALL_ARK_MODEL_TEMPLATE="gpt-6.2-astra"
# 安装前从密钥管理工具加载并 export ARK_API_KEY
curl -fsSL https://github.com/MPhone1000/codex/releases/latest/download/install.sh \
  | bash -s -- --ark
codex exec "Hello" --skip-git-repo-check
```

可以在 `--ark` 后传入包含 Ark 支持的版本或完整内部标签。不传 `--ark` 时仍使用原来的 Azure 安装方式。Ark 模式备份已有的 `config.toml` 到 Codex 配置目录下的 `ark-install-backup.*`，再替换主配置。仅在设置 `CODEX_INSTALL_ARK_MODEL_TEMPLATE` 时才生成并引用 `ark.models.json`，同时备份已有的同名文件；此时 `/model` 显示所选模板名。无论是否选模板，直接运行 `codex` 都会使用 `CODEX_INSTALL_ARK_MODEL` 指定的 Ark endpoint。

安装器将 `ARK_API_KEY` 的原始值写入 `config.toml` 的 `[model_providers.ark].experimental_bearer_token`，将配置文件权限设为 `0600`。安装后运行 Codex 无需再导出这个变量。配置文件及其备份可能含有明文密钥，请勿提交或分享。
