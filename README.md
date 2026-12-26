# 星火无限token 桌面客户端

[下载最新版本](https://github.com/xh8code/xinghuo-token-releases/releases/latest) · [历史版本](https://github.com/xh8code/xinghuo-token-releases/releases) · [客户端配置指南](https://8xh.pro/downloads)

> **“全网唯一，云机接入 Claude 原生满血系统。”**
>
> —— [星火AI 智能网关 · 企业专属云机方案](https://8xh.pro/#enterprise)

## Claude Code 与多模型 API 怎么配置

先确认客户端要求的接口格式。使用 [星火AI 智能网关](https://8xh.pro/) 时，两种常见配置的地址不同。

| 接入方式 | 填写的地址 | 下一步 |
| --- | --- | --- |
| Claude Code 的 `ANTHROPIC_BASE_URL` | `https://8xh.pro` | [核对模型与工具调用](https://8xh.pro/guides/claude-code.html) |
| OpenAI 兼容客户端的 Base URL | `https://8xh.pro/v1` | [查看 Python 与 cURL 示例](https://github.com/Jiaye-apple/xinghuo-ai-examples) |

同一个网关可接入 Claude、GPT、Gemini、DeepSeek 等模型。先在[模型目录](https://8xh.pro/available-channels)核对所选分组的价格和权限，再用一条短请求验证，最后到[用量查询](https://8xh.pro/key-usage)核对扣费。请勿在 Issue 或截图中公开密钥。

## 企业团队如何测试 Claude 云机接入

[企业专属方案](https://8xh.pro/#enterprise)可安排美国 Mac mini 云机隔离部署，提供一对一对应的美国账号，并可核对 Claude Max 用量。团队可以带一份脱敏的测试项目，先让 Claude 读取指定文件、调用工具并运行测试，再核对执行记录和用量变化。需要提高并发、对公转账或开票时，可在测试前一并确认。

星火AI 是独立第三方 API 网关。客户端下载安装、按量 API 访问和企业专属云机分别开通，具体以所选服务为准。
