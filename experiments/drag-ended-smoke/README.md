# 拖拽结束崩溃修复：UI 冒烟基线对照

核验 2026-12-20，macOS 27.2.1，HEAD `2661791`。

## 问题

`FocusReportingTableView.draggingEnded` 不再转发 super 的修复，是否让 `scripts/ui-smoke.sh` 变差。

## 方法

同一台机器、同一种签名（ad-hoc），各跑一次完整 `scripts/ui-smoke.sh`：

- 基线：未改动的 HEAD，在独立 git worktree 里构建并运行（`CI=1 ./scripts/ui-smoke.sh`）。
- 修复版：工作区（含修复与新增断言 I-76），`./scripts/ui-smoke.sh`。

## 结果

| | 通过 | 失败 |
| --- | --- | --- |
| 基线 HEAD | 247 | 6 |
| 修复版 | 248 | 6 |

两边失败的是同样 6 条：I-62 ×2、I-63、I-64 ×2、I-74「列表视图支持横向滚动且批量重命名支持撤销」。修复版多出的 1 条通过是新增断言 I-76。

## 结论

无影响：没有新增失败，I-76 由缺失变为通过。

## 注意事项

- 这 6 条在这台机器上基线即失败，与本次修复无关。I-62、I-63、I-64 的直接现象是枚举 `~/.Trash` 得到 -1 项（报告里「废纸篓有=false」「盘上 -1 项」），该构建没有完全磁盘访问权限；I-74 的 `undone=false` 未诊断。
- `scripts/ui-smoke.sh` 开头会自行执行 `./scripts/build-app.sh`（release），并先结束正在运行的 NSpace。
