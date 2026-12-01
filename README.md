<div align="center">

# 谌锋 · TheOceanWaves

**清华大学深圳国际研究生院** · 电子与通信工程（人工智能方向）
**AI 算法工程师** @ 深圳清力（深圳清华大学超滑技术研究所）数字化工程中心

### [OceanwaveBlog —— 我的学习问答笔记站](https://theoceanwaves.github.io/OceanwaveBlog/)

Python 知识点问答 · LeetCode Hot 100 刷题记录

[1018897320@qq.com](mailto:1018897320@qq.com)

</div>

---

## 在做什么

### 让仿真软件变成 Agent 能驾驭的工具

硕士课题是**面向 RF MEMS 开关的自主仿真与优化 Agent**。RF MEMS 开关的模型要在 COMSOL 6.3 里求解，参数扫描靠人手动驱动：改一次参数、跑一次求解、看一眼结果、再决定下一步。

我把这套流程接成了闭环：**本地大模型负责规划**（提出参数方案、读回结果后判断要不要继续迭代），**COMSOL 6.3 负责求解**，**桌面可见的 MCP 服务**把仿真能力暴露给 Agent。

> 为什么必须是 Agent 而不是脚本：仿真调参不是「算一次就出结果」，中间要依据上一次的求解结果重新规划下一步——这个判断环节需要模型参与。脚本只能固定流程，Agent 才能在流程里改策略。

### 把机器学习从 notebook 推进到能交付的产品

在数字化工程中心做算法落地时，我交付的常常不是 notebook，而是一个别人能直接用的工具：

- **时序预测** —— XGBoost / RandomForest / LSTM 建模设备时序，XGBoost R² = 0.8220、RF R² = 0.7900
- **视觉 + OCR** —— SAHI 切片 + YOLOv8 关键点检测（定位误差 < 3px）+ Tesseract 文字识别
- **桌面工具** —— PyTorch + FastAPI 后端 + Tauri / React / Rust 前端，把单图处理从 10–20 分钟压到 10 秒

> 工具化的意义不只是「做个界面」：模型推理耗时 10–20 分钟时，它就只能被少数人手动调用；压到 10 秒，它才可能嵌进别人日常的工作流。

---

## 开源项目

| 仓库 | 是什么 | 为什么做它 |
| --- | --- | --- |
| [OceanwaveBlog](https://github.com/TheOceanWaves/OceanwaveBlog) | 学习问答笔记站（Astro 5 + Tailwind 3 + Svelte 5 + Pagefind） | 问答写完就沉进聊天记录；做成站点才能把「目录」变成一张可追踪的学习路线图 |
| [VirtOps](https://github.com/TheOceanWaves/VirtOps) | 给 AI agent 用的 Windows / KVM 沙箱 Skill | agent 需要干净环境时，不该在用户工作目录里现写运维脚本；基础系统做一次，多台实例复用镜像，各自独立磁盘与网络 |
| [AIinfraLearing](https://github.com/TheOceanWaves/AIinfraLearing) | AI Infra 一周实验室：约 1,200 行 Python 的 Nano-vLLM + 7 个实验 | 只读教程学不会推理调度；自己实现一遍 RMSNorm Kernel、continuous batching、Paged KV Cache、前缀缓存与推测解码，才知道瓶颈究竟在哪 |
| [ccnote](https://github.com/TheOceanWaves/ccnote) | 把论文 / 教材 / 公式 / 图示的解释请求变成结构化 Markdown 笔记的 Codex skill | 同一段公式反复解释，每次从零写太浪费；让解释沉淀成可复用的笔记 |
| [CodexPet-XueYingDoll](https://github.com/TheOceanWaves/CodexPet-XueYingDoll) | 洛克王国雪影娃娃的 Codex 桌面宠物 | 给自己写的一个小玩具 |

## 私有项目（面试可现场演示）

- **MemsAgent / EDS-Agent** —— 上面那个课题的工程实现：多 Agent 编排 + 真 MCP server + 知识层 + 审计插件，Python 33k 行 / Java 28k 行，54 个测试文件 494 条用例全过
- **DiffusionLearn** —— 原生 PyTorch 的 DDPM / DDIM 训练 + EMA + FID / KID 评估，带 CLI 与 pytest

## 联系方式

- 邮箱：[1018897320@qq.com](mailto:1018897320@qq.com)
