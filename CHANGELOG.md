# Changelog

## 0.2.0

- 新增 `vulnsky oss rm`（支持别名 `delete`、`del`，多对象删除与 `--force`）。
- 新增 `vulnsky image rm`（支持别名 `delete`、`del`，多镜像删除与 `--force`）和 `vulnsky image rename`。
- `vulnsky oss ls` 与 `vulnsky image ls` 统一展示可读容量大小（IEC 单位 `MiB` / `GiB`）。
- 优化 `deploy` / `ecs` 轮询输出：状态未变化时去重不刷屏，`[done]` 行补充输出实例 `public_ip`。
- 修复替换系统盘后立即启动 ECS 触发 `InvalidOperation.Conflict` / `OperationConflict` 中断的问题，自动重试直至启动。
- 默认导入镜像名称改为直接使用 `.qcow2` 去后缀原文件名（区分大小写，不合规前缀自动加 `img-`）。
- 新增英文 `README.md` 与中文 `README.zh-CN.md`，命令示例统一为 Linux/bash 风格，并补充阿里云 `ImportImage` 平台参数说明。
- 升级 Go 依赖（`alibabacloud-oss-go-sdk-v2`、`darabonba-openapi/v2`、`modernc.org/sqlite`）与 GitHub Actions 工作流版本。

## 0.1.0

- 支持 profile 配置。
- 支持 OSS 列目录、上传 QCOW2、生成临时下载链接。
- 支持从 OSS QCOW2 导入 ECS 自定义镜像。
- 支持镜像导入任务查询和镜像来源查询。
- 支持查询 ECS、设置默认 ECS、启动 ECS。
- 支持一键部署本地 QCOW2 到默认 ECS。
- 支持用已有镜像直接重装 ECS。
- 支持本地 SQLite 操作记录查询。
- 支持交互式 shell：`vulnsky/> oss`、`vulnsky/oss> ls`。
- 支持 `version` 命令输出版本、commit 和构建时间。
- Release 构建生成多平台归档包和 `SHA256SUMS`，Windows 归档使用 `vulnsky-windows-*.zip` 命名。
- `doctor --redact` 支持输出脱敏诊断信息，方便公开 issue 排障。
- 增加 GitHub Actions、Dependabot、Issue/PR 模板。
- 增加安装与校验文档，覆盖 Windows、Linux、macOS 二进制安装。
- 增加排障文档，覆盖工作目录、区域不一致、导入任务和 ECS 状态问题。
- 增加 `set-module-path` 脚本，方便发布后支持 `go install`。
- 增加环境变量和阿里云权限参考文档。
