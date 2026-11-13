# dcd887

把「能跑」变成「跑得对不对」——做 Agent 工具链与可测试性基础设施。

*Making "does it work?" a measurable question.*

上海海关学院 · 海关稽查 · 2028 届在读 ｜ hq15012670635@163.com

## DSH 生态

5 个插件已收录进 [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)：

| 项目 | 是什么 | 栈 |
|---|---|---|
| [dsh-runtime-eval](https://github.com/dcd887/dsh-runtime-eval) | 插件装上不等于用对——兼容性检查停在「能启动」，答不了「行为对不对」。所以给行为写断言：13 套断言集 / 96 条，每套强制含一条必败断言，判据若恒返 true 会立刻暴露 | JS |
| [dsh-browser-ops](https://github.com/dcd887/dsh-browser-ops) | 14 个浏览器操作工具（开页 / 快照 / 点击 / 截图） | JS |
| [dsh-doc-read](https://github.com/dcd887/dsh-doc-read) | 50 MB / 1,442 页 PDF 可读可查（outline / read / grep） | JS |
| [dsh-brief-pack](https://github.com/dcd887/dsh-brief-pack) | 零依赖的上下文压缩，把大文件压成任务包 | Node |
| [dsh-record-search](https://github.com/dcd887/dsh-record-search) | 历史会话全文检索 | JS |

另有 1 个自维护分支（未被索引收录——上游不接受 PR，只能以 fork 形式维护）：

| 项目 | 是什么 | 栈 |
|---|---|---|
| [dsh-superagent-prototype](https://github.com/dcd887/dsh-superagent-prototype) | superagent 的 Windows 兼容层：修 8 个平台 bug（`fcntl` / `ps` / `tmux` / 信号 / 编码 / 盘符路径 / 原生模块），附 331 KB 预构建包；已知 GitHub Source 插件不激活 | TS |

## 主要项目

| 项目 | 是什么 | 栈 |
|---|---|---|
| [关盾 Agent](https://github.com/dcd887/guandun-agent) | 报关归类助手：证据链硬约束 + 五级模型降级 + 146 项可复现测试 | Python |
| [税则通](https://github.com/dcd887/hs-code-assistant) | 8,972 条税则编码与税率查询，已备案上线 | Python / FastAPI / 小程序 |
| [舰队协议](https://taptap.cn/app/965140) | Godot 4 太空 RTS，已上架 TapTap | GDScript / Python |
| [mcqa](https://github.com/dcd887/mcqa) | Minecraft 整合包自动化 QA：18 条系统级断言，17 通过 / 0 失败 / 1 待定 | Python（零依赖） |
| [红楼推理](https://github.com/dcd887/honglou-tuili) · [典藏司](https://github.com/dcd887/classics-archive) | 纯前端推理游戏，均已上线 | HTML / JS |

## 其他

- 9 个 MCP Server（Minecraft 工具链 8 个 + 海关 1 个）
- 39 个公开仓库

*数据以各仓库 README 为准；标「已上线」的均可点开验证。*
