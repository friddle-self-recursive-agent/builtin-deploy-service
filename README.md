# builtin-deploy-service

**origin.role** = builtin 部署服务的本机落地/运维脚本与声明代码源（issue #140 / 原 #96 拆仓执行）。
**scope** = `builtin-deploy-system`（部署服务本体；devops scope 的 SRE 页面默认绑定见 `forkbind_contract.md`）。
**ownerRefs** = `ServiceDesc/builtin-deploy-system`（`core_design/systems/builtin/deploy-system/desc.md`、`system.yaml`）、`DeployDesign/builtin-deploy-system`（`deploy-design.md`）、`ImplDoc/builtin-deploy-system`（`core_system_instance/impl/deploy-system.md`）、devops `desc.md`/`goal.md`（`builtin-deploy-service` 安装默认开启 `devops-sre` 页面声明）。

## 本仓内容

本仓是从 `friddle-self-recursive-agent/core_system_workservice@9173403b1b3963b1fdc2faf742f5e606f6219068` 的 `deploy/` **逐字节迁移**出来的落地脚本与声明：

| 文件 | 说明 |
|---|---|
| `core-watchdog.sh` | cored 看门狗：探活/重启 + 构建校验 |
| `gh-watch-run.sh` | gh-watch 运行封装（日志/审计落盘） |
| `selfupdate_core.sh` | cored 自更新（dry-run 声明面 / `SELFUPDATE_APPLY=1` 实做换装+重启+探针） |
| `w5alive-declaration.yaml` / `w5alive-heartbeat.sh` / `w5alive-watchdog-probe.sh` | W5 存活声明/心跳/看门狗探针 |
| `web-dist-sync.md` / `web-dist-sync.sh` | web dist 同步闸（md5 比对 + 备份 + 重载 + 审计，dry-run 先验） |

逐文件 sha256 证据见 `MIGRATION.sha256`；迁移纪律与 commit 映射见 `MIGRATION.md`。

主仓 `deploy/` 现在是**指向本仓的 git submodule**（pin 本仓迁移 commit），主仓不再直接改这些脚本/声明。

## 路径约定（迁移期不改代码，见 MIGRATION.md 后续项）

脚本按在主仓 `deploy/` 下运行设计（如 `web-dist-sync.sh` 用 `SCRIPT_DIR/..` 推导仓库根）；submodule 化后主仓路径仍是 `deploy/`，运行语义不变。本仓作为独立镜像 clone 后，如需在仓内直接跑脚本，应先按该约定放置/软链（`ln -s <本仓> <主仓>/deploy`），本次迁移不顺手改路径逻辑。

## service.yaml

`service.yaml` 按 `common_bussiness_system` 的 `SystemImport` 标准布局声明 `origin.repo` / `scope` / `domains`，并与 builtin deploy-system / devops 的 Desc / Impl 对账。
