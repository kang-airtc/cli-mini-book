# 第02章 一行安装命令背后发生了什么

> 作者：**光谷老亢**　|　源码地址：[https://github.com/kang-airtc/cli-mini-book](https://github.com/kang-airtc/cli-mini-book)

读者敲下 `npm install -g claude-code` 或 `curl -fsSL https://opencode.ai/install | bash` 之后，几秒钟过去，终端里就能直接调用一个全新命令。这中间发生的事情远比表面看起来复杂：包从哪里下载、解压到了哪个目录、为什么以后在任何目录都能调用、卸载时要清理哪些痕迹。下文把这两条分发渠道的关键环节拆开，便于读者后续设计自己的 CLI 时做出合理选择。

## 2.1 npm渠道的安装路径

### 2.1.1 npm registry的角色

读者敲 `npm install -g <pkg>` 时，npm 客户端做的第一件事是去 registry 查询包元数据。默认 registry 是 https://registry.npmjs.org，国内常见的镜像是 https://registry.npmmirror.com。registry 本质上是一个静态文件服务器：每个包对应一个 JSON 文档，列出所有版本号、依赖、tarball 下载链接。

下面的命令可以查看一个真实包的元数据片段，便于建立直观印象。

```bash
# 查看 npm 包的元信息
npm view @anthropic-ai/claude-code

# 只看最新版本号与 tarball 地址
npm view @anthropic-ai/claude-code dist.tarball version
```

输出里最关键的两条信息是 version（版本号）和 dist.tarball（压缩包的 HTTPS 下载地址）。npm 客户端拿到这两条信息后，下载 tarball、校验完整性、解压到全局目录。

### 2.1.2 全局安装目录与PATH链接

![图2-1 npm全局安装的数据流](../figures/fig_02_01.png)

如图 2-1 所示，npm 全局安装的核心在于全局 prefix 目录与 PATH 链接两步。

每台机器的全局 prefix 目录可以通过命令查询。该目录是 npm 全局安装的根，下面有 `lib/node_modules` 与 `bin` 两个子目录。

```bash
# 查看本机 npm 全局根目录
npm config get prefix

# 列出全局已安装的包目录
ls $(npm config get prefix)/lib/node_modules

# 列出可执行命令的链接目录
ls $(npm config get prefix)/bin
```

包内容会被解压到 `lib/node_modules/<pkg-name>/` 下，与本地项目里的 `node_modules` 结构完全一致。差别在于 npm 会读取 `package.json` 里的 bin 字段，把对应入口文件软链接到全局 bin 目录，并加上可执行权限。Shell 的 PATH 环境变量包含了该 bin 目录，因此读者在任何路径下敲产品名都能命中。

> 注意：macOS 上通过 Homebrew 安装的 Node.js 与通过 nvm 安装的 Node.js，prefix 目录完全不同。前者通常在 /opt/homebrew/lib/node_modules，后者在 ~/.nvm/versions/node/<ver>/lib/node_modules。同一台机器切换 Node 版本时，全局包不会自动迁移，需要重新安装。

### 2.1.3 卸载与版本切换

卸载只是反向执行上述过程：删除 lib/node_modules 下的包目录，移除 bin 目录里的软链。`npm uninstall -g <pkg>` 一行完成。

版本切换则需要先卸载再装目标版本，或使用 npm 自带的 `npm install -g <pkg>@<version>` 直接覆盖。npm 默认只保留一个全局版本，不像 Python 的 pyenv 或 Node 的 nvm 那样支持并存。这一限制对 Agent CLI 来说一般不是问题，因为读者通常希望全局只保留最新版。

## 2.2 curl渠道的安装路径

### 2.2.1 GitHub Releases作为分发源

curl 渠道的核心思想是绕开包注册表，直接从一个稳定的 HTTPS 地址下载二进制或安装脚本。绝大多数 Agent CLI 选择 GitHub Releases 作为分发源，因为它具备三个关键属性：稳定的 URL、可附加任意大小的资产文件、与 CI 流水线天然衔接。

一个标准的 GitHub Release 资产 URL 形如下面这样。

```text
https://github.com/<owner>/<repo>/releases/download/v1.0.0/myagent-v1.0.0-darwin-arm64.tar.gz
```

URL 中的 v1.0.0 是 Git 标签，发布者通过打 tag 并附加二进制资产来创建 Release。详细的发布操作放在后续章节展开，本章关注的是用户侧的安装链路。

### 2.2.2 install.sh的核心职责

![图2-2 curl install脚本的决策流程](../figures/fig_02_02.png)

如图 2-2 所示，一个最小化的 install.sh 至少要完成四件事：探测系统与架构、选择对应的资产、下载并校验、放到合适的目录并加可执行权限。

下面的代码片段来自 agent-cli-demo 仓库的 install.sh，展示了系统探测的核心逻辑。

```bash
# 探测操作系统
OS="$(uname -s)"
case "${OS}" in
    Linux*)     PLATFORM='Linux';;
    Darwin*)    PLATFORM='macOS';;
    CYGWIN*|MINGW*|MSYS*) PLATFORM='Windows';;
    *)          PLATFORM='UNKNOWN';;
esac

# 探测 CPU 架构
ARCH="$(uname -m)"
```

PLATFORM 与 ARCH 两个变量决定了后续拼接哪一个 Release 资产 URL。一份典型的 Agent CLI 通常会预先为 darwin-arm64、darwin-x64、linux-x64、linux-arm64 等多个平台分别打包二进制或 wheel，由脚本根据探测结果选取对应资产。下面这段代码示意了基于 PLATFORM 与 ARCH 拼接 URL 的方式。

```bash
# 根据探测结果拼接 Release 资产 URL
VERSION="v1.0.0"
REPO="myorg/myagent"
ASSET="myagent-${VERSION}-${PLATFORM}-${ARCH}.tar.gz"
URL="https://github.com/${REPO}/releases/download/${VERSION}/${ASSET}"

# 下载并解压到用户级 bin 目录
curl -fsSL "${URL}" | tar -xz -C "${HOME}/.local/bin"
```

读者可以注意到，整段安装逻辑核心不过十几行 Shell，但对 PLATFORM 与 ARCH 命名约定的依赖很强。后续章节会专门讨论资产命名的规范化。

### 2.2.3 安装目录的选择

下载后的产物需要放到 PATH 涵盖的目录。常见选择有两类。一类是系统级目录如 /usr/local/bin，覆盖所有用户，但需要 sudo 权限。另一类是用户级目录如 ~/.local/bin 或 ~/.<product>/bin，不必 sudo，但读者首次安装时如果该目录尚未加入 PATH，需要手动追加到 Shell 配置文件。

> 注意：写 install.sh 时，建议优先选用户级目录并自动检测 PATH 是否包含目标路径，未包含时打印追加指引而不是静默失败。许多用户首次安装后发现命令找不到，正是因为脚本默认装到 ~/.local/bin 但用户的 Shell 配置里没有加入该路径。

## 2.3 两种渠道的对比与选型

把上述两条路径对照看，差异集中在四个维度，如表 2-1 所示。

**表 2-1 npm渠道与curl渠道的对比**

| 对比维度 | npm渠道 | curl渠道 |
|---------|--------|---------|
| 前置依赖 | 用户机器需有 Node.js 与 npm | 仅需 curl 与 Shell |
| 跨语言性 | 仅适合 Node.js 实现的 CLI | 任何语言都可分发 |
| 版本管理 | npm 自带，可指定版本号 | 需自行维护 tag 与 URL |
| 镜像与代理 | 可切换 registry，国内镜像成熟 | 依赖 GitHub 可达性 |
| 卸载彻底度 | npm uninstall 一行清理 | 需手动删二进制与配置目录 |

如表 2-1 所示，npm 渠道在版本管理和卸载体验上更成熟，但要求用户预装 Node.js。curl 渠道与具体语言无关，但每次发布都需要维护跨平台资产。这就解释了一个常见现象：以 Node.js 实现的 Agent CLI 默认走 npm 渠道，而以 Go、Rust、Python 实现的 CLI 默认走 curl 渠道。

笔者在为团队推内部 Agent CLI 时观察到，两种渠道并不互斥。一份成熟的 Agent CLI 项目通常同时提供两条路径：核心用户从 npm 装、对 npm 不熟悉的用户从 curl 装、CI 流水线从 GitHub Release 直接下载二进制。三种使用场景共用同一份发布产物，只是入口不同。

> 注意：选 npm 还是 curl 的另一条决策线索是目标用户群体。如果目标用户大部分是前端工程师、Node 生态熟悉者，优先做 npm 包。如果目标用户跨语言、跨技术栈，curl 一行安装的接入成本更低。

## 2.4 本章小结与下一步

回到本章开头的问题，一行安装命令背后发生的事情可以归纳为三段：先从某个稳定源获取包元数据与产物、把产物落到本机一个特定目录、再让 Shell 通过 PATH 能找到入口可执行文件。npm 把这三段都包进了一行命令里，curl 渠道则需要 install.sh 显式实现每一段。

下一章开始动手做实事。读者将基于 Node.js 与 commander，从空目录起步搭出一个最小可运行的 CLI，跑通本地 `npm install -g .` 的本地链接，并验证 `bin` 字段、shebang、TypeScript 编译产物路径这些容易出错的点。这一过程会把本章讲到的全局目录、PATH 链接亲手走一遍，加深印象。
