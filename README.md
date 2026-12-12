# Omnissiah Link 战队 · 2027 赛季电控组招新考核

浙江水利水电学院 Omnissiah Link 战队 · RoboMaster 电控方向

📄 **考核题全文：[2027赛季电控组招新考核题.pdf](./2027赛季电控组招新考核题.pdf)**

⏰ **截止时间：2027 年 2 月 21 日 23:59**（以提交 Issue 的创建时间为准）

---

## 题目概要

考核题无论完成度高低均可提交，完整要求以 PDF 为准。

| 任务 | 内容 | 需要提交 |
| --- | --- | --- |
| 任务01：Frameworks | 参考跃鹿 basic_framework 编写分层框架（UART/CAN/I2C/SPI、错误码、跨型号移植等） | 代码 + 开发文档 + AI Agent Session 记录 |
| 任务02：Gimbal Master | yaw-pitch 二轴自稳云台，BMI088 上电自校准与零漂抑制，蓝牙控制，上位机调参 | 代码 + 电气拓扑图 + 开发文档 + 演示视频 |

---

## 怎么提交

本次考核通过 GitHub 提交，流程只有两步：

1. 把作品放进**你自己的** GitHub 仓库；
2. 在**本仓库**开一个 Issue，告诉我们仓库地址。

> 不需要 fork 本仓库，也不需要发 Pull Request。

### 第 1 步：建好你自己的仓库

1. 注册 / 登录 GitHub，右上角 **+ → New repository**，起个名字（例如 `OL-2027-EC`）。
   - **Public（公开）** 或 **Private（私有）** 都可以。
   - 选私有的话：进入仓库 **Settings → Collaborators → Add people**，邀请 `olzjweu-design`，否则我们看不到。
2. 在本地开发时**边做边提交**，不要最后一次性上传：

   ```bash
   git clone https://github.com/你的用户名/OL-2027-EC.git
   cd OL-2027-EC
   # ……写代码、写文档……
   git add .
   git commit -m "feat(bsp): 完成 CAN 中断收发封装"
   git push
   ```

   我们会看 commit 记录，只有一个“最终版”提交的不接受。

3. 推荐的目录结构（不强制）：

   ```text
   OL-2027-EC/
   ├── README.md            # 作品首页：完成了什么、文档入口、视频链接
   ├── task01-framework/    # 任务01 工程
   ├── task02-gimbal/       # 任务02 下位机工程
   ├── host-tool/           # 任务02 上位机
   ├── docs/                # 开发文档（Markdown）、架构图、电气拓扑图、测试数据
   └── ai-sessions/         # 与 AI Agent 的对话记录
   ```

### 第 2 步：在本仓库开 Issue

1. 打开本仓库的 **[Issues](../../issues) → New issue → 选择「考核提交」**。
2. 填写姓名、作品仓库链接、**最终 commit 的 SHA**，并在说明里写清楚完成了哪些内容，点击提交。
3. 每人只开一个 Issue。需要更新时，直接在自己的 Issue 下回复新的 commit SHA（截止前有效）。

**Issue 是公开的，不要填手机号、学号、QQ 等个人信息。**

---

## 各项材料怎么准备

### 开发文档

- 使用 Markdown，放在 `docs/` 目录，在仓库 README 里放入口链接。
- 包含方案选择、关键参数、测试数据与问题记录。任务01 还需要架构图、目录说明、接口说明、移植步骤。

### AI Agent Session 记录

把你和 AI 的完整对话放进 `ai-sessions/`，我们关注的是你怎么提问、怎么判断 AI 的回答、怎么验证。常见导出方式：

| 工具 | 导出方式 |
| --- | --- |
| Claude Code | 会话中输入 `/export`，保存为文本文件 |
| Cursor / Copilot Chat 等 IDE 插件 | 聊天面板中的 Export / Copy 全部对话，粘贴成 `.md` |
| ChatGPT / Claude / Kimi / 豆包 / DeepSeek 等网页版 | 使用“分享”生成链接写进 `ai-sessions/README.md`，并另存一份文本或截图（链接可能失效） |

提交前**务必删除 API Key、Token、账号密码**等敏感信息。

### 演示视频（任务02）

- **不要把视频直接 commit 进仓库**（GitHub 单文件超过 100 MB 会被拒绝，大文件也会让仓库很难克隆）。
- 二选一：
  - 上传到 **B 站**，把视频链接写进 README；
  - 在你的仓库 **Releases → Draft a new release** 中把视频作为附件上传（单个附件最大 2 GB），把下载链接写进 README。
- 视频需包含：静止自稳、蓝牙指向、上位机在线调参。

---

## 常见问题

**截止后还能继续 push 吗？**
可以，但评分以你 Issue 里填写的 commit 为准，截止后的改动不计分。

**只完成了一部分可以交吗？**
可以，考核题无论完成度高低均可提交，请在 Issue 的“完成情况说明”里写清楚完成到哪一步。

**两项任务要分两个仓库吗？**
不用，放在同一个仓库的不同目录即可，只开一个 Issue。

**规则或任务有疑问？**
请询问学长学姐。

---

©2026 浙江水利水电学院 Omnissiah Link 战队
