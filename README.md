<p align="center"><img src="banner.png" alt="陈维政：做模型评测、视觉系统与能真正跑起来的 AI 工具" width="100%"></p>

**做模型评测、视觉系统与能真正跑起来的 AI 工具。**
应急管理大学计算机科学与技术 2025 级本科生。

*Building model evaluations, vision systems and AI tools that actually run.*

## 正在做

- 大模型微调过程中的 checkpoint 评测：分数涨在哪里，通用能力有没有受损
- 数据质量与引用可靠性：回答里的出处是真的，还是编的
- AI + 应急落地：林区火情巡检、火烟检测、断网通信

## 公开项目

| 仓库 | 做什么 |
|---|---|
| [llm-ckpt-eval](https://github.com/stillwave-life/llm-ckpt-eval) | LoRA 微调过程中的 checkpoint 评测：记忆与泛化、通用能力、引用编造 |
| [fire-detect](https://github.com/stillwave-life/fire-detect) | YOLO11 + FastAPI 火灾烟雾检测服务，支持图片、视频、摄像头和 RTSP 视频流，WebSocket 实时告警 |
| [KimiDeepSeekRouter](https://github.com/stillwave-life/KimiDeepSeekRouter) | Windows 零配置 Kimi + DeepSeek 路由：订阅、双 Key、交给 AI 配置、启动 |

## 几个数字

| 数字 | 说明 |
|---|---|
| [67.9% → 84.5%](https://www.volumatic.net/projects/llm-ckpt-eval/) | 微调后，见过的条文，数值辨析题正确率 |
| [98%](https://www.volumatic.net/projects/llm-ckpt-eval/) | 微调后，没见过的条文引错出处 |
| [AP50 0.10 → 0.572](https://www.volumatic.net/projects/tiandi-xumi/) | 森林烟检测，上一版到现在，三个种子均值 |
| [iCAN 全国二等奖](https://www.volumatic.net/projects/tiandi-xumi/) | 天地须弥团队，2026.11 |

分数涨了，不等于回答可信：这是做评测时最想说清楚的一件事。

## 工具

Python · FastAPI · PyTorch · YOLO11 · vLLM · PostgreSQL · Claude Code · Codex

## 联系

- 网站：[www.volumatic.net](https://www.volumatic.net)（首页有个 30 秒的测试舱小游戏）
- 邮箱：chen@volumatic.net
