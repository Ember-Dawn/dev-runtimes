# dev-runtimes

个人开发环境依赖与开源运行时资源仓库。

## 仓库用途

集中整理开发、构建和部署过程中需要下载的开源依赖、运行时及相关工具，便于跨设备复用、版本管理和环境配置。

## 资源下载

- [GitHub Releases](https://github.com/Ember-Dawn/dev-runtimes/releases)
- [仓库文件](https://github.com/Ember-Dawn/dev-runtimes/tree/main)

## 资源管理规范

### Tag

格式：`<name>-v<version>`。名称使用小写英文，版本跟随上游（避免重复添加 `v` 前缀）。各资源独立管理版本，不使用仓库统一版本号。

示例：`node-v22.14.0`、`python-v3.13.2`、`go-v1.24.0`、`ffmpeg-v7.1.1`、`uv-v0.6.3`。

### Release

一个软件的一个版本对应一个 Release，不同操作系统和 CPU 架构的文件放在同一个 Release 中。

| 项目 | 规范 | 示例 |
| --- | --- | --- |
| Tag | `<name>-v<version>` | `go-v1.24.0` |
| Release Title | `<Name> v<version>` | `Go v1.24.0` |
| Target | `main` | `main` |
| Pre-release | 根据上游版本决定 | 正式版不勾选 |
| Latest Release | 不作为特定资源的版本判断依据 | 使用明确 Tag |

### Asset 文件名

优先保留上游官方文件名。需要统一重命名时，采用：

```text
<name>-<version>-<os>-<arch>.<ext>
```

示例：

```text
go-1.24.0-linux-amd64.tar.gz
go-1.24.0-linux-arm64.tar.gz
go-1.24.0-windows-amd64.zip
go-1.24.0-darwin-arm64.tar.gz
```

| 类型 | 统一命名 |
| --- | --- |
| Windows | `windows` |
| macOS | `darwin` |
| Linux | `linux` |
| 64 位 x86 | `amd64` |
| 64 位 ARM | `arm64` |
| 32 位 x86 | `386` |
| 32 位 ARM | `arm` |
| 通用架构 | `universal` |
| 平台无关 | `any` |

统一重命名时避免混用 `x64`、`x86_64`、`aarch64` 等别名；保留官方原始文件名时不受此限制。若上游存在不同 ABI、ARM 变体或构建类型，应保留必要的区分信息，避免文件名冲突。

### Release Description

使用以下 Markdown 模板记录来源、版本、许可证及附件。示例仅用于说明格式，不代表资源已上传或验证；发布时按实际情况填写。

```markdown
## Information

- Name: Go
- Version: 1.24.0
- Upstream: https://github.com/golang/go
- Source: https://go.dev/dl/
- License: BSD-3-Clause

## Assets

| OS | Architecture | File |
| --- | --- | --- |
| Linux | amd64 | go1.24.0.linux-amd64.tar.gz |
| Linux | arm64 | go1.24.0.linux-arm64.tar.gz |
| Windows | amd64 | go1.24.0.windows-amd64.zip |
| macOS | arm64 | go1.24.0.darwin-arm64.tar.gz |

## Notes

- 保留上游官方发布文件。
- 未修改原始二进制内容。
- 文件校验值参见上游官方发布页面。
```

### 下载链接

使用明确的 Tag 和 Asset 文件名构建固定版本下载链接：

```text
https://github.com/Ember-Dawn/dev-runtimes/releases/download/<tag>/<filename>
```

示例（不代表资源已上传）：

```text
https://github.com/Ember-Dawn/dev-runtimes/releases/download/go-v1.24.0/go1.24.0.linux-amd64.tar.gz
```

不使用 `/releases/latest/download/` 下载特定资源，因为不同软件的 Release 独立发布。

### 文件存储与校验

- 大型二进制文件存放于 GitHub Releases，不直接提交到 Git 源码。
- 优先使用上游官方发布文件，并记录原始下载地址。
- 如上游提供 SHA-256 等校验值，应保留并验证；可使用 `SHA256SUMS` 记录实际附件的 SHA-256 校验值。
- 保留历史版本，不随意覆盖已发布的附件。内容发生变化时使用新版本或明确的修订标识。
- 保留必要的上游许可证及版权声明。

## 仓库结构

保持源码目录简洁，资源主要通过 GitHub Releases 管理。以下为规划示意：

```text
dev-runtimes/
└── README.md

GitHub Releases
├── go-v1.24.0
├── node-v22.14.0
├── python-v3.13.2
└── ffmpeg-v7.1.1
```

GitHub Releases 不是 Git 仓库中的实体目录。

## 文档维护

- README 使用中文，资源名称、Tag 和文件名使用英文。
- 文档修改使用 `docs: ...` 格式的 Commit Message。
- 管理规范集中维护在本 README 中。

## 许可说明

本仓库收录的第三方资源归各自的作者及项目所有，并遵循其原始许可证。仅在上游许可证允许的情况下进行再分发，并履行相应的许可证义务。
