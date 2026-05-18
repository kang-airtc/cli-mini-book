# 第09章 写好install.sh让用户一行装上

> 作者：**光谷老亢**　|　源码地址：[https://github.com/kang-airtc/cli-mini-book](https://github.com/kang-airtc/cli-mini-book)

读者可能会对 `curl -fsSL https://opencode.ai/install | bash` 这种安装方式感到不安：把一段未经审查的远端脚本直接交给 Shell 执行，看起来风险很大。事实是，无论 Homebrew、rustup、nvm 还是 Claude Code，几乎所有现代 Agent CLI 都把 curl 管道脚本作为对外的主要安装入口。原因不在于安全侥幸，而在于一份认真编写的 install.sh 能极大降低用户的接入摩擦。本章基于 agent-cli-demo 仓库的 install.sh，拆解一份生产级安装脚本的全部要素，并把课程现场踩过的实际问题逐一展开。

## 9.1 安装脚本的核心职责

### 9.1.1 install.sh要完成的事

![图9-1 install.sh的执行决策树](../figures/fig_09_01.png)

如图 9-1 所示，一份完整的 install.sh 在执行过程中至少要回答四个问题：当前平台与架构是什么、必要前置依赖（Python、curl）是否齐备、产物从哪个 URL 下载、装到哪个目录并怎么暴露到 PATH。每个问题都对应一段判断逻辑，缺任何一段都会让安装在某些环境失败。

### 9.1.2 标准的脚本骨架

下面是 agent-cli-demo 仓库 install.sh 的骨架结构，省略了具体提示文本，便于读者建立整体心智模型。

```bash
#!/bin/bash
set -e

REPO="xwzai/my-agent-python-cli"
VERSION="v1.0.0"
PACKAGE_NAME="my_agent_python_cli-1.0.0-py3-none-any.whl"

detect_platform   # 探测 macOS/Linux/Windows
check_python      # 校验 Python 3.7+
download_wheel    # 从 GitHub Release 下载
install_wheel     # pip install
verify_install    # which my-agent-py
print_path_hint   # 提示 PATH 配置
```

`set -e` 让脚本遇到任意一行非零退出码立即中止，避免错误被沉默吞掉。`REPO`、`VERSION`、`PACKAGE_NAME` 三个变量在脚本顶部集中维护，便于后续版本升级时只改一处。下文按四个职责逐一展开实现。

## 9.2 平台与依赖探测

### 9.2.1 操作系统与架构

bash 内置的 uname 命令提供了 OS 与 CPU 架构信息。下面的代码片段来自 install.sh，演示如何把 uname 输出归一化为 PLATFORM、ARCH 两个变量。

```bash
detect_platform() {
    OS="$(uname -s)"
    case "${OS}" in
        Linux*)     PLATFORM='Linux';;
        Darwin*)    PLATFORM='macOS';;
        CYGWIN*|MINGW*|MSYS*) PLATFORM='Windows';;
        *)          PLATFORM='UNKNOWN';;
    esac

    if [ "${PLATFORM}" = "UNKNOWN" ]; then
        printf "不支持的平台：${OS}\n"
        exit 1
    fi

    echo "检测到平台：${PLATFORM}"
}
```

case 模式里末尾的 `*` 让 Linux、CYGWIN 等前缀匹配能容忍尾部内容（例如 Linux-amd64）。Windows 平台在 Git Bash、MSYS2、Cygwin 三种环境下 uname 输出不同，三条分支并列覆盖。一旦遇到识别不出来的平台，直接 exit 1 比继续往下走更稳妥。

### 9.2.2 Python版本校验

my-agent-python-cli 要求 Python 3.7+。脚本需要先确认 python3 或 python 命令可用，再调用 `--version` 解析出版本号比较。下面是 install.sh 里 check_python 函数的核心逻辑。

```bash
check_python() {
    if command -v python3 &> /dev/null; then
        PYTHON_CMD="python3"
    elif command -v python &> /dev/null; then
        PYTHON_CMD="python"
    else
        echo "未检测到 Python。请先安装 Python 3.7 或更高版本"
        echo "下载地址：https://www.python.org/downloads/"
        exit 1
    fi

    PY_VER=$(${PYTHON_CMD} --version 2>&1 | grep -oE '[0-9]+\.[0-9]+' | head -1)
    echo "检测到 Python ${PY_VER}（命令：${PYTHON_CMD}）"
}
```

`command -v` 是检测命令存在的标准方式，比 `which` 更可移植。优先尝试 python3 而不是 python 是因为 macOS 与许多 Linux 发行版上 `python` 仍指向 Python 2.x，而 Agent CLI 几乎不可能跑在 Python 2 上。`2>&1` 把标准错误合并到标准输出，让后续 grep 能解析。

> 注意：python3 与 python 在不同系统上的对应关系混乱。Debian/Ubuntu 把 python 留给 Python 2、把 python3 留给 Python 3；某些 docker 镜像里又只有 python；Windows 上常常两者都不存在。脚本必须把这两个候选都尝试一遍，并显示当前使用的命令，便于读者后续排错。

## 9.3 下载、安装、验证

### 9.3.1 从GitHub Release下载wheel

平台与 Python 都就绪后，从 GitHub Release 下载对应 wheel。url 拼接、目录建立、curl 调用如下。

```bash
download_wheel() {
    URL="https://github.com/${REPO}/releases/download/${VERSION}/${PACKAGE_NAME}"
    TMP_DIR=$(mktemp -d)
    OUT="${TMP_DIR}/${PACKAGE_NAME}"

    echo "下载 ${PACKAGE_NAME} ..."
    if ! curl -fsSL "${URL}" -o "${OUT}"; then
        echo "下载失败。请检查网络或确认 Release 已发布：${URL}"
        exit 1
    fi
    echo "下载完成：${OUT}"
}
```

`mktemp -d` 在系统临时目录建一个唯一子目录，避免和已有文件冲突，脚本退出时由系统自动清理。`curl -fsSL` 四个标志的含义是：`-f` 在 HTTP 错误时返回非零退出码、`-s` 静默模式、`-S` 出错时仍打印错误信息、`-L` 跟随重定向。`-fsS` 三个标志要一起使用，单独 `-s` 会在 404 时静默成功，是常见的隐藏 bug 来源。

### 9.3.2 pip install与升级处理

下载完成后，调用 pip 安装 wheel。需要考虑两种边界情况：用户已经装过旧版本、用户的 Python 装在权限受限的位置。

```bash
install_wheel() {
    echo "安装 ${PACKAGE_NAME} ..."

    PIP_ARGS="--upgrade"
    # 非 root 用户在系统 Python 上加 --user
    if [ "$(id -u)" -ne 0 ] && [ "${PYTHON_CMD}" = "python3" ]; then
        PIP_ARGS="${PIP_ARGS} --user"
    fi

    if ! ${PYTHON_CMD} -m pip install ${PIP_ARGS} "${OUT}"; then
        echo "pip 安装失败"
        exit 1
    fi
    echo "安装完成"
}
```

`--upgrade` 让 pip 在已存在同名包时升级到新版本，避免上一章提到的“沉默跳过”问题。`--user` 让 pip 把包装到用户级目录而非系统 site-packages，绕开权限不足。root 用户或在 venv 内运行时不需要 `--user`。

### 9.3.3 PATH提示与验证

pip 在用户级目录安装时，可执行文件落到 `~/.local/bin`（macOS/Linux）或 `%APPDATA%\Python\Scripts`（Windows）。如果用户 PATH 里没有这些目录，安装成功后仍然找不到命令。脚本必须主动检测并提示。

```bash
verify_install() {
    if command -v my-agent-py &> /dev/null; then
        echo "✓ 安装成功，可以使用以下命令："
        echo "    my-agent-py --help"
        return
    fi

    USER_BIN="$(${PYTHON_CMD} -m site --user-base)/bin"
    cat <<EOF

安装已完成，但 my-agent-py 不在当前 PATH 中。
请把以下行追加到 Shell 配置文件（.zshrc 或 .bashrc）：

    export PATH="${USER_BIN}:\$PATH"

然后重新打开终端或执行 source ~/.zshrc，再运行：

    my-agent-py --help

EOF
}
```

`<<EOF` 是 heredoc 语法，让多行文本原样输出。这一段是用户体验的关键：即便所有自动化都成功完成，最后给出明确的下一步操作能节省大量“为什么命令找不到”类的反馈。

## 9.4 课程现场的实际报错与定位

### 9.4.1 三类典型错误

笔者在课程现场带着学员跑这套安装脚本，反复遇到三类报错。读者可能也会碰到，故把现象、定位思路、解法整理如表 9-1 所示。

**表 9-1 install.sh运行中的典型报错与定位思路**

| 现象 | 原因 | 定位命令 | 修法 |
|------|------|---------|------|
| Permission denied | 装到系统 site-packages 无权限 | id -u；ls -la /usr/lib/python3 | 加 --user 或 sudo |
| command not found（安装后） | ~/.local/bin 不在 PATH | echo $PATH；ls ~/.local/bin | export PATH 追加 |
| ModuleNotFoundError: src | wheel 内部模块路径错位 | unzip -l xxx.whl | 修 setup.py packages 字段 |

如表 9-1 所示，三类错误的共同特征是脚本本身执行成功（exit 0），但命令并未真正可用。这正是 install.sh 必须主动 verify_install 的原因。

![图9-2 install.sh常见错误的定位流程](../figures/fig_09_02.png)

如图 9-2 所示，对每一类错误，应当从“现象→ 定位命令→ 收集证据→ 修法”四步走，而不是凭直觉猜。这套流程对 Agent CLI 的所有用户报障都适用。

### 9.4.2 设置脚本的可调试性

实际生产中的 install.sh 还需要支持调试输出。常见做法是引入 `VERBOSE` 环境变量。

```bash
log_debug() {
    [ "${VERBOSE:-0}" = "1" ] && echo "[debug] $*" >&2
}

# 调用示例
log_debug "PLATFORM=${PLATFORM}"
log_debug "PYTHON_CMD=${PYTHON_CMD}"
log_debug "URL=${URL}"
```

用户在出问题时只需要 `VERBOSE=1 curl -fsSL <url> | bash` 即可获取详细日志。所有调试输出都走 stderr（`>&2`），避免污染标准输出。

> 注意：很多教程会写 `curl -sSL ... | bash`，注意这里少了 `-f`。少了 `-f` 后 curl 在 HTTP 404 时仍以退出码 0 退出，把 GitHub 返回的“Not Found”HTML 当作脚本传给 bash，结果用户看到一堆“syntax error”。读者写 install.sh 时务必使用 `-fsSL` 四个标志的完整组合。

## 9.5 安全性的几条底线

### 9.5.1 协议、域名、哈希校验

`curl ... | bash` 模式的安全性建立在三条底线上。第一，URL 必须是 HTTPS，禁止 HTTP——明文传输的脚本极易被中间人替换。第二，域名必须是项目官方域名，不能是任何镜像、第三方聚合站或短链接。第三，对于关键发布，提供 SHA256 哈希校验。

```bash
# 推荐用户在敏感环境采用如下流程
curl -fsSL https://opencode.ai/install -o /tmp/install.sh
shasum -a 256 /tmp/install.sh
# 把输出与官方公布的哈希对比，一致后再执行
bash /tmp/install.sh
```

这一流程虽然多两步，但完全消除了 curl 管道执行的“未审查就运行”风险。Agent CLI 厂商在文档里建议两种调用方式：日常用 curl 管道、敏感环境用三步法。

### 9.5.2 设置脚本的不可变性

每个 install.sh 都应当显式声明它的目标版本号（如 `VERSION="v1.0.0"`），而不是动态拉 latest。这一点与上一章讨论的 latest URL 风险对应：脚本本身也是一种契约，用户预期“今天跑和明天跑结果一致”。如果脚本内部硬编码动态 URL，一次坏的 Release 推送会立刻影响所有正在跑脚本的用户。

> 注意：CI 流水线里调用 install.sh 时，建议总是用固定版本号，把“始终最新版”留给开发者自己手动升级的场景。CI 失败时第一时间能复现的前提是各依赖版本完全可重放。

## 9.6 本章小结

至此读者已经掌握了一份生产级 install.sh 的全部要素：平台与依赖探测、可靠下载、智能安装、PATH 验证、错误定位、安全底线。这份脚本配合上一章的 GitHub Releases，就构成了 my-agent-python-cli 完整的对外分发链路。用户只需要一行 `curl -fsSL <url> | bash`，从空白机器到能跑命令，全程不到 30 秒。

下一章是本书的总结，把前九章打通：从 Agent 时代 CLI 的设计意图、到两种语言的实现路径、再到三种分发渠道，把整本书的认识地图收束起来，并展望读者如何把这套手艺接入到真正的 Agent 项目里。
