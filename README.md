# Agent CLI 实战小册

作者：**亢AIRTC**

请关注 B站 [亢AIRTC](https://space.bilibili.com/394612055) 视频教程，学习更多 AI、RTC 等知识。

---

## 简介

本书围绕一个核心问题展开：在 Agent 时代，为什么 Claude Code、OpenCode、Codex、Gemini CLI 这些头部 AI 编程产品都不约而同地选择了命令行作为主分发形态？

带着这个问题，本书从零搭建两条独立可发布的 CLI 工具链——Node.js 与 Python，一步步走完安装、构建、打包、发布、分发、再到把 Agent 能力装进 CLI 的完整旅程：

- 拆解 `npm install -g`、`pip install`、`curl | bash` 这一行命令背后的真实链路
- 用 Node.js 从空目录构建第一个 CLI，再发布到 npmjs
- 用 ANSI、动画、布局技术让 CLI 长得像 Claude Code
- 用 Python `click` + `rich` 重做一遍，对比两条生态的工程取舍
- 打 wheel、挂 GitHub Releases、写 `install.sh`，让用户一行装上
- 最后把 LLM Agent 真正装进 CLI，让命令行成为 Agent 的入口

读者跟随章节动手，最终在本机产出两套可被全网安装的 Agent CLI 工具。

## 目录

| 章节 | 标题 | 内容简介 |
|------|------|---------|
| 第01章 | Agent 时代为什么还要 CLI | 头部 Agent 产品的共同形态，CLI 作为人机双向接口的本质 |
| 第02章 | 一行安装命令背后发生了什么 | 拆解 `npm install -g`、`pip install`、`curl \| bash` 的执行链路 |
| 第03章 | 从空目录到第一个 Node CLI | TypeScript + commander，从 `npm init` 到本地可执行命令 |
| 第04章 | 发布到 npmjs 让世界装上 | package.json 配置、版本号语义、`npm publish` 全流程 |
| 第05章 | 让 CLI 长得像 Claude Code | ANSI 转义、Spinner、彩色布局，把命令行做成界面 |
| 第06章 | 换 Python 重做一遍 click 与 rich | Python 侧用 click + rich 重写 CLI，与 Node 方案对照 |
| 第07章 | 打包成 whl 文件 | setup.py、pyproject.toml、wheel 与 sdist 的区别与构建 |
| 第08章 | 把 wheel 挂上 GitHub Releases | 用 GitHub Releases 分发安装包，绕开 PyPI 也能让用户装上 |
| 第09章 | 写好 install.sh 让用户一行装上 | 平台探测、版本拉取、PATH 注入，curl 一键安装脚本工程化 |
| 第10章 | 把 Agent 装进 CLI | 在 CLI 里接 LLM、做工具调用，让命令行成为 Agent 的入口 |

## 配套源码

- **本书源码**：[https://github.com/kang-airtc/cli-mini-book](https://github.com/kang-airtc/cli-mini-book)
- Demo 代码在 `agent-cli-demo/` 目录，分 `my-agent-node-cli/` 与 `my-agent-python-cli/` 两条生态线，独立可运行

## 环境要求

| 依赖 | 版本 |
|------|------|
| Node.js | 18+ |
| Python | 3.10+ |
| Git | 任意近版本 |

## 快速开始

```bash
# Node 侧 demo
cd agent-cli-demo/my-agent-node-cli
npm install
npm run build
node dist/cli.js --help

# Python 侧 demo
cd agent-cli-demo/my-agent-python-cli
pip install -r requirements.txt
python -m src --help
```

完整发布与分发流程详见第04章（npm）、第07–09章（wheel / Releases / install.sh）。
