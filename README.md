# 黄谦（dcd887）

Qian Huang · 0741240123@m.shcc.edu.cn

**上海海关学院 · 海关稽查专业 · 本科 2024.09–2028.06（2028 届）**

海关业务 × AI 工程 · 把业务判断做成能跑、能测、能审计的系统

**求职方向**：AI 应用工程 / 领域 Agent 开发 · 上海

> 把「能跑」变成「跑得对不对」——做 Agent 工具链与可复现评测。

**当前关注**：Agent 长程任务的数据与评测——把真实工作空间转成可重置任务、记录执行轨迹、用自动断言验收。领域优先海关归类与合规审查。

## 代表项目

| 项目 | 是什么 | 栈 |
|---|---|---|
| [关盾 Agent](https://github.com/dcd887/guandun-agent) · [ModelScope 在线 Demo](https://www.modelscope.cn/studios/dcd887/guandun-agent) | 海关商品归类智能辅助：商品描述 → HS 编码 + 法律依据 + 置信度；证据链硬约束（无依据不出结论）+ 多模型降级；1,956 条归类决定/预裁定 | Python |
| [税则通](https://github.com/dcd887/hs-code-assistant) · [产品页](https://dcd887.github.io/hs-code-api-website/) | 商品编码与税率查询（2026 版税则）：微信小程序 + FastAPI + 本地税则库；8,972 条税则号列、1,228 个品目描述；已备案上线 | Python / FastAPI / 小程序 |
| [mcqa](https://github.com/dcd887/mcqa) | Minecraft 整合包自动化 QA：采集游戏内状态 → 纯函数 oracle 判定；模型不参与判分 | Python |
| [风险小帮手](https://github.com/dcd887/risk-helper) | 报关合规自查，纯前端离线版；零后端、零 Key、数据不出本机 | HTML / JS |

## 验证口径（可复现）

- **关盾**：离线自测 **146 项全过**（2026-12-17，桩替换模型，测代码路径、不衡量回答质量）；真实模型实测 **110 条真断言 86 通过**（2026-12-12，78.2%，24 条失败已定位；当天用例版本另有 36 条无断言恒过用例，不计入 110）。
- **mcqa**：18 个用例 —— 17 通过 / 0 失败 / 1 待定。
- **dsh-runtime-eval**：13 套断言集 / 96 条有效断言（另有 13 条必败自检，原始 96/109）。

## 开源工具链（DSH 生态）

5 个插件收录于 [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)：

| 项目 | 是什么 | 关键点 |
|---|---|---|
| [dsh-record-search](https://github.com/dcd887/dsh-record-search) | 历史会话全文检索 | 侧栏面板 + record_search 工具 |
| [dsh-brief-pack](https://github.com/dcd887/dsh-brief-pack) | 上下文压缩 | 零依赖，大文件压成 ≤8000 token 任务包 |
| [dsh-doc-read](https://github.com/dcd887/dsh-doc-read) | 文档读取 | 50 MB / 1,442 页 PDF 可 outline / read / grep |
| [dsh-browser-ops](https://github.com/dcd887/dsh-browser-ops) | 浏览器操作工具集 | 14 个工具：开页 / 快照 / 点击 / 截图等 |
| [dsh-memory-router](https://github.com/dcd887/dsh-memory-router) | 工具调用边界的 Token 压缩 | 去重缓存 / 决策图 / 会话状态 / 账本 |

另有（未收录）：[dsh-runtime-eval](https://github.com/dcd887/dsh-runtime-eval) 行为级断言评测；[dsh-superagent-prototype](https://github.com/dcd887/dsh-superagent-prototype) superagent Windows 兼容层，修 8 个平台 bug、附 331 KB 预构建包。

## 其他

- 39 个公开仓库 / 9 个 MCP Server（海关工具 + Minecraft 工具链）
- [舰队协议](https://taptap.cn/app/965140)：Godot 4 太空 RTS，已上架 TapTap
- [红楼推理](https://github.com/dcd887/honglou-tuili) · [典藏司](https://github.com/dcd887/classics-archive)：纯前端推理游戏，均已上线

*数字以各仓库 README 与运行记录为准；标「已上线」的均可点开验证。*
