# Morrow

Mac 版 A 股看盘与策略回测应用。支持 macOS 13 或更高版本，Apple 芯片和 Intel Mac 共用一个安装包。

[访问官网](https://zywoooooo111.github.io/morrow/) · [下载 Morrow 1.14.0](https://github.com/zywoooooo111/morrow/releases/download/v1.14.0/Morrow-1.14.0-universal.dmg) · [版本说明](https://github.com/zywoooooo111/morrow/releases/tag/v1.14.0)

![Morrow 看盘界面](images/market.png)

## 使用

- 看分时、K 线、五档盘口和公司资讯，按需显示集合竞价与盘后固定价格成交。
- 调整 120 种技术指标的参数、配色和公式，分别配置看盘和策略预览。
- 用 JavaScript 编写策略，或请 Codex 辅助编辑。在本机用历史数据回测，查看模拟买卖点、收益率和最大回撤。

## 让 Codex 查询历史行情

在「策略」中登录内置 Codex，试试「用 Morrow 查询宁德时代近 20 个交易日的前复权日线，计算 MA5 和 MA20」。Morrow 提供 11 个 MCP 工具，支持查证券、查五档、统计历史区间、计算指标和打开图表。

如需接入外部 Codex，请在「设置 → MCP 行情工具」中点「连接本机 Codex」后新建会话，也可以复制接入命令或 TOML 配置。读取当前图表、读取本机历史库和运行临时回测默认关闭，可分别授权。工具结果可能发送给模型。仅支持历史模拟，不会下单。

## 安装与校验

打开 DMG，将 Morrow 拖入「应用程序」。本版本使用本地临时签名，未通过 Apple Developer ID 签名与公证。请先确认来源并校验文件，必要时参阅 [Apple 说明](https://support.apple.com/zh-cn/102445)。

SHA-256

```
1498cd2e70eb5f6ca001831d5e62db1bdb5b388c6050e80b889d8aa68927a56c  Morrow-1.14.0-universal.dmg
```

这个仓库用于发布官网和 Mac 安装包。行情可能延迟，模拟结果不构成投资建议。
