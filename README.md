# astrbot_plugin_operation_context

AstrBot 的受限沙箱与安卓设备执行器插件，将 adb 命令、控件树解析与工作区文件操作隔离在独立执行器中，仅向主对话返回结构化结果与证据路径。

## 当前状态

版本 0.2.0（实验性）。当前实现包含以下硬编码目标与路径，未做通用设备适配：

- 设备地址：`172.22.0.2:5555`（Android 14）
- 允许的前台应用包名：`com.max.xiaoheihe`
- 要求默认输入法：`com.android.adbkeyboard/.AdbIME`
- 笔记与日记根目录：`/workspace/shiro/notes/` 与 `/workspace/shiro/diary/`

## 环境要求

| 组件 | 要求 |
|---|---|
| AstrBot | `>= 4.27, < 5.0` |
| 沙箱与权限 | `computer_use_runtime` 为 `sandbox`、`booter` 为 `shipyard_neo`，父会话具备 `astrbot_execute_shell` |
| 依赖与工具 | `filelock>=3.12,<4`（`requirements.txt`）；沙箱内需 `/workspace/.local/adbdl/platform-tools/adb`（回退 `/usr/bin/adb`），`sandbox` 截图需 X11 `:99` 与 `scrot` |

## 安装与配置

将仓库放到 AstrBot 的 `data/plugins/astrbot_plugin_operation_context/`，安装 `requirements.txt` 依赖并在配置面板设置后重载：

| 配置项 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `allowed_capabilities` | list | `[]` | 授权能力白名单，留空全部拒绝 |
| `max_steps` | int | `30` | 执行器规划轮数上限（1 至 40） |
| `tool_call_timeout` | int | `60` | 单次能力或命令超时秒数（1 至 60） |
| `executor_provider` | string | `""` | 子代理模型 ID，留空跟随当前聊天模型 |
| `background_task_timeout` | int | `900` | 后台任务总预算秒数（60 至 3600） |
| `ledger_enabled` | bool | `false` | 是否定期只读采集通知到事件账本 |
| `poll_interval_seconds` | int | `600` | 通知轮询间隔秒数（最少 60） |

## 工具、命令与能力

插件注册三个 LLM 工具、一条管理员命令及 Web API（`/astrbot_plugin_operation_context/api/{tasks,detail,control}`）：

- `operation_context_run`：按 `goal` 和 `actions` 执行受限任务；省略 `actions` 时走 `phone_agent`。
- `operation_context_task`：对后台任务执行 `status`、`stop`、`say`（运行中追加要求）与 `result`（读取已保存结果）。
- `operation_context_image`：管理员专用图像工具，对 `phone` 或 `sandbox` 执行 `capture`、`view` 和 `send`（仅发原图，子代理无视觉通道）。
- `/op_stop`：管理员急停命令，请求中止当前运行的后台手机任务并保留已完成轮次。

可用能力（共 19 项）：

- 查询与只读：`sandbox_status`、`phone_status`、`phone_app_scope`、`phone_observe`、`phone_events`、`note_read`（`phone_events` 与 `note_read` 需单独调用）
- 控件动作：`phone_tap`、`phone_swipe`、`phone_back`、`phone_home`、`phone_start_app`、`phone_input`
- 发布与删除：`post_submit`、`post_publish`、`post_delete`、`comment_publish`（需单独调用；除 `post_submit` 外均为后台任务）
- 笔记写入：`note_write`（仅限 `/workspace/shiro/notes/` 与 `/workspace/shiro/diary/` 下的 `.md` 文件，`create`/`append`/`replace` 覆盖前自动 `.bak-` 备份）
- 自由执行：`phone_agent`（默认）、`sandbox_worker`（禁止访问手机），均在后台运行

## 执行与安全机制

- 准备与提交分离：`post_publish` 与 `comment_publish` 由执行器填入冻结原文（`post_title`/`post_text` 或 `input_text`），再由宿主核对控件文本一致后点击发布/发送并回读确认；`post_images` 当前禁用。
- 命令闸拦截：`phone_agent` 与 `sandbox_worker` 的 shell 命令先经 `app/command_guard.py` 黑名单校验，限制设备为 `172.22.0.2:5555`，`am broadcast` 仅放行 `ADB_INPUT_B64`，并拦截 QQ 包名、`pm clear/install/uninstall`、`settings put/delete/reset`、关机重启及 `/tmp` 以外的递归删除。
- 注入检测与落盘：固定路径 `phone_observe` 通过 `app/threat_detector.py` 检测页面文本，命中阈值时屏蔽文本并标记 `tainted`。任务数据落盘于 `data/plugin_data/astrbot_plugin_operation_context/`，冻结文本写入 `/tmp/operation-context/<task_id>/`。
- 互斥与接续：同一时间仅运行一个手机任务（忙碌时返回 `busy`）。结束状态为 `completed`、`needs_parent`、`step_limit`、`time_budget` 或 `stopped` 的任务可带 `task_id` 接续；重启中断或状态 `unknown` 的任务禁止自动重试。
- 通知账本：开启 `ledger_enabled` 后通过 `dumpsys notification --noredact` 只读采集回复与提及元数据写入 `ledger.db`，由调用方通过 `phone_events` 读取。

## 目录结构

```text
main.py                 插件入口（工具、命令、Web API）
_conf_schema.json       配置面板 Schema
metadata.yaml           插件元信息
requirements.txt        Python 依赖
app/
  adapter.py            能力白名单、参数校验与后端构建
  execution.py          固定能力执行循环
  subagent.py           自由执行子代理与协议
  command_guard.py      命令黑名单拦截
  phone_*.py            控件树观察、动作、编辑器与发帖
  post_submit.py        发帖宿主校验与提交
  comment_submit.py     评论宿主校验与发送
  publish.py            发帖/评论规则与校验
  note_store.py         notes/diary 读写与工作区锁
  artifacts.py          截图捕获与产物管理
  background.py         后台任务句柄与补充指令队列
  task_store.py         任务状态持久化
  task_view.py          任务摘要与证据读取
  work_context.py       任务接续上下文
  event_ledger.py       通知事件账本
  notification_poll.py  通知轮询调度
  redaction.py          输出脱敏
  threat_detector.py    提示词注入检测（第三方）
tests/                  离线单元测试
```

## 常见问题

| 错误或状态 | 排查方向 |
|---|---|
| `capability_not_authorized` | 检查 `allowed_capabilities` 是否包含目标能力 |
| `parent_shell_permission_required` | 确认运行时为 `sandbox` / `shipyard_neo` 且具备 `astrbot_execute_shell` |
| `phone_outside_allowed_app` | 确认设备当前前台为 `com.max.xiaoheihe` |
| `hierarchy_unavailable` | 页面未静止导致 dump 失败，可稍等或用 `operation_context_image` 截屏排查 |
| `another_phone_task_running` | 已有手机任务占用设备锁，可通过 `operation_context_task` 或 `/op_stop` 处理 |
| `unknown` | 外部提交已尝试但未能回读确认，应先观察页面再决定后续操作 |

## 致谢与许可

`app/threat_detector.py` 复用自 [astrbot_plugin_antipromptinjector](https://github.com/oyxning/astrbot_plugin_antipromptinjector) 的 PTD 核心（AGPL-3.0）。

本项目基于 [GNU AGPLv3](LICENSE) 许可发布。
