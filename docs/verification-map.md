# codexlaw 验证地图（Verification map）

本文件记录本仓当前可执行的验证入口、固定正例/负例与尚未验证的边界，供改动前后定位回归范围。
它是文档，不改变既有行为、验收合同或授权；如与源码/测试不一致，以仓库当前实现与独立审查为准。

## 1. 版本绑定

| 项 | 值 |
| --- | --- |
| 仓库 | `reknottycat/codexlaw`（github） |
| 默认分支 | `main` |
| 地图绑定 commit | `1c010a62e51e6071092e76f27f82466ae2ed8e9e` |
| 采集日期（UTC） | 2027-01-01 |

## 2. 核心行为、入口与可观察结果

| 核心行为 / 模块 | 具体入口 | 可观察结果 / 已验证事实 | 错误 / 取消 / 边界 |
| --- | --- | --- | --- |
| 确定性 unittest 套件（无外部模型；含流程/判分/配置/CLI 回归） | PYTHONPATH=src .venv/bin/python -m unittest discover -s tests -q | Ran 99 tests — 98 通过、1 error | error 为 test_timeout_stops_nested_session_and_its_descendant：macOS 上 os.killpg 对已回收进程组抛 PermissionError（非业务断言失败）；Linux/Windows 未核 |
| 配置检查不触发 live provider | PYTHONPATH=src .venv/bin/python scripts/check_config.py | 打印模型/超时/重试配置，live_provider=blocked: Set LEGALBENCH_LIVE_CONFIRM=true...，exit 2 | exit 2 是脚本设计的安全默认，不代表配置损坏；不得设置该变量做真实调用 |
| 源码语法/编译完整性 | .venv/bin/python -m compileall -q src scripts tests | exit 0，无输出 | 不代表行为测试全部通过 |
| 真实数据与外部服务链路（未运行） | TESTING.md：scripts/bootstrap_sources.sh、extract/prepare/ingest_neo4j、dgx_acceptance.sh、--codex-engine cli | 文档记录历史真实数据验收快照（benchmark/ACCEPTANCE-*.md），本批未复现 | LegalBench 等不是法律权威；评测结果不可改称原生 Codex 成绩；真实 provider/Neo4j/DGX 未核 |

## 3. 已执行的验证（隔离副本；精确绑定上述 commit）

| 命令（隔离副本） | 退出码 | 结果 | 说明 |
| --- | ---: | --- | --- |
| `PYTHONPATH=src python -m unittest discover -s tests -q` | 1 | Ran 99 tests in 2.977s — FAILED (errors=1)：ProcessDeadlineRegressionTest.test_timeout_stops_nested_session_and_its_descendant，PermissionError [Errno 1] os.killpg(self.pid...)（src/codelaw/process.py:76） | 正例/常规检查 |
| `PYTHONPATH=src python scripts/check_config.py` | 2 | exit 2（设计行为）：live_provider=blocked；其余配置正常打印，未发起外部调用 | 正例/常规检查 |
| `python -m compileall -q src scripts tests` | 0 | exit 0 | 正例/常规检查 |

环境：macOS arm64，Python 3.13.17 / Node v26.13.1 / Apple Swift 6.4.2（按各检查需要）；所有命令在隔离副本内运行，不写远端。

## 4. 固定负例与边界预期

- 未设置 LEGALBENCH_LIVE_CONFIRM 时请求 live provider → check_config 必须 blocked（exit 2，实测）
- 含凭据/查询串/片段的 NVIDIA endpoint → 配置校验必须拒绝（tests/test_config.py 覆盖，本批通过）
- 超时后残留子进程/孙进程 → 回归测试必须失败即报（本批该测试在 macOS 触发自身清理 PermissionError，Linux 待核）
- 旧结果行被新 scorer 改写 → 不允许；仅显式 rescore 才可比较（TESTING.md 约定）

## 5. 未验证 / 限制（必须保留，不得当作通过）

- 真实 LegalBench/LegalBench-RAG/CaseHOLD 下载与判分、eCFR 抓取、Neo4j 导入、DGX embedding、真实 MiniMax/Kimi provider、原生 Codex CLI A/B（均需明确授权/服务/数据）
- GitHub Actions（仓库无 workflows）
- 非 Fast 档位回执未核
- CI 状态：本文件所在 PR 的 checks 以平台实时读回为准；若仓库没有相应 workflow，则不存在 CI 结果，不能声称满足「必需 CI 绿」。
- 真实外部系统/生产/模型/设备/支付或交易等环境均未因本文件而获得授权或验证。

## 6. 维护

- src/codelaw/process.py、tests/test_review_regressions.py、scorer/配置、TESTING.md 或 scripts/check_config.py 变化时；main head 变化时。
- 维护触发：默认分支 head 变化，或本文件列出的入口/脚本/测试/策略发生变化时，重新运行并更新绑定 commit 与实测记录。
- 维护者：仓库所有者/维护者；请勿把本文件当作生产验收或合并授权。
