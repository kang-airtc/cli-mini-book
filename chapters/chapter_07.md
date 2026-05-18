# 第07章 打包成whl文件

> 作者：**光谷老亢**　|　源码地址：[https://github.com/kang-airtc/cli-mini-book](https://github.com/kang-airtc/cli-mini-book)

Node 项目走 `npm publish` 一步到位，Python 项目则需要先把源码打成一个产物再考虑分发。这个产物在 Python 生态里有两种形式：源码分发包（sdist，扩展名为 .tar.gz）与轮子分发包（wheel，扩展名为 .whl）。绝大多数现代 Agent CLI 选择 wheel，因为它在安装时不需要构建步骤、跨平台兼容性强、文件名包含完整的环境约束。下文从 wheel 的概念入手，演示如何把上一章实现的 my-agent-python-cli 打包成一个 .whl 文件，并在本地验证安装。

## 7.1 wheel是什么

### 7.1.1 wheel相对于源码的优势

Python 早期的分发方式是 sdist，本质上是源码 tar 包。用户安装时需要在本机执行 setup.py，触发编译扩展、生成元数据等步骤。这一过程不仅慢，还要求用户环境里有完整的构建工具链（C 编译器、Python 头文件等）。wheel 把这些步骤提前到打包阶段：构建者一次性产出包含编译产物与元数据的 ZIP 文件，用户安装时只做解压与拷贝，无需构建。

对一个纯 Python 实现的 Agent CLI 而言，wheel 的安装速度比 sdist 快一个数量级，且不依赖用户机器的构建环境。这是 PyPI 上几乎所有现代项目都同时上传 sdist 与 wheel 的原因。

### 7.1.2 wheel的文件名编码

wheel 文件名遵循严格的命名规范，包含发行版名、版本号、Python 标签、ABI 标签、平台标签五段，由短横线分隔。下面是 my-agent-python-cli 打包后的实际文件名。

```text
my_agent_python_cli-1.0.0-py3-none-any.whl
```

五段含义如下：
- `my_agent_python_cli`：发行版名（distribution name），下划线版的包名
- `1.0.0`：版本号
- `py3`：Python 标签，表示兼容任意 Python 3.x
- `none`：ABI 标签，none 表示与具体 ABI 无关
- `any`：平台标签，any 表示纯 Python、平台无关

最后两段是 Agent CLI 项目最容易关心的点。py3-none-any 意味着这是一个“通用 wheel”，一份产物可以装到 macOS、Linux、Windows 上的任意 Python 3.x 环境。如果 CLI 依赖了 C 扩展，平台标签会变成 manylinux2014_x86_64、macosx_11_0_arm64 等，每个平台都需要单独打一个 wheel。

> 注意：发行版名里的短横线在 wheel 文件名中会被替换为下划线，因为短横线是文件名分隔符。读者在 setup.py 里写 `name="my-agent-python-cli"`，wheel 文件名会自动变成 `my_agent_python_cli`。安装命令仍然用短横线版包名，命名映射对读者完全透明。

## 7.2 从源码到wheel的构建流程

### 7.2.1 build工具链

构建 wheel 的官方推荐工具是 build 包，由 PyPA（Python Packaging Authority）维护。它会在隔离环境里运行 setup.py 或 pyproject.toml，避免源码目录里的状态污染。安装与使用命令如下。

```bash
# 安装构建工具
pip install build

# 在项目根目录执行构建
python -m build

# 只构建 wheel（不构建 sdist）
python -m build --wheel
```

`python -m build` 默认会同时产出 sdist 与 wheel 两份产物，分别放在 dist/ 目录下。如果只关心 wheel，加 `--wheel` 标志可以省去 sdist 构建时间。

### 7.2.2 构建产物结构

![图7-1 Python包构建产物的目录结构](../figures/fig_07_01.png)

如图 7-1 所示，构建完成后项目根目录下会出现两个新目录：build/ 是构建过程的中间产物（可安全删除），dist/ 是最终交付物。下面用命令实际查看构建产出。

```bash
# 项目根目录执行
python -m build --wheel

# 查看产出
ls -lh dist/
# 输出示例
# my_agent_python_cli-1.0.0-py3-none-any.whl  6.2K
```

dist/ 目录是后续上传 PyPI 或挂到 GitHub Releases 时需要的源材料。一份 6.2KB 的 wheel 已经包含了 my-agent-python-cli 的全部代码、元数据、entry_points 声明、依赖列表。

### 7.2.3 wheel内部结构

wheel 本质上是一个 ZIP 文件，可以直接用 unzip 工具查看内部结构。下面这段命令展示了 wheel 解压后的目录布局。

```bash
# 解压查看（不修改原 wheel）
mkdir /tmp/wheel-inspect && cd /tmp/wheel-inspect
unzip <project>/dist/my_agent_python_cli-1.0.0-py3-none-any.whl
ls -R
# 输出示例
# my_agent_python_cli-1.0.0.dist-info/
#   METADATA
#   WHEEL
#   RECORD
#   entry_points.txt
# src/
#   __init__.py
#   cli.py
```

`.dist-info` 目录存放包元数据：METADATA 是 setup.py 信息的 INI 化版本、WHEEL 是 wheel 协议版本、RECORD 列出所有文件与哈希、entry_points.txt 是从 setup.py 的 entry_points 提取出来的命令注册声明。pip 安装该 wheel 时正是依据 RECORD 把文件拷贝到 site-packages，并据 entry_points.txt 生成命令包装脚本。

## 7.3 本地验证已构建的wheel

### 7.3.1 干净环境验证

构建完成后，最关键的一步是验证 wheel 在干净环境里能正常安装与运行。下面这段命令演示完整的本地端到端验证。

```bash
# 1. 新建一个用于验证的虚拟环境
python3 -m venv /tmp/verify-venv
source /tmp/verify-venv/bin/activate

# 2. 从本地 wheel 安装
pip install <project>/dist/my_agent_python_cli-1.0.0-py3-none-any.whl

# 3. 验证命令可用
my-agent-py --help
my-agent-py hello --name Verify

# 4. 验证 entry_points 注册的命令路径
which my-agent-py

# 5. 清理
deactivate && rm -rf /tmp/verify-venv
```

步骤 4 的输出会落在 /tmp/verify-venv/bin/my-agent-py，证明 pip 已经正确读取 wheel 内的 entry_points.txt 并生成包装脚本。

### 7.3.2 与editable安装的差异

上一章用过 `pip install -e .`，那是 editable 模式，源码改动立即生效。从 wheel 安装则是完整安装：pip 拷贝文件到 site-packages，再生成命令脚本。两者最直观的差别是源码与已安装包之间没有联动，源码改动需要重新构建 wheel 才能反映。

```bash
# editable 安装：源码改了立即生效
pip install -e .

# 从 wheel 安装：源码改了需要重新 build + 重新 install
pip install dist/my_agent_python_cli-1.0.0-py3-none-any.whl --force-reinstall
```

实际工程里两种模式各有用途：开发期用 editable 模式快速迭代、发布前用 wheel 模式做最终验证。

> 注意：从 wheel 安装时建议加 `--force-reinstall` 或 `--upgrade`。否则当 wheel 的版本号与已装版本相同时，pip 默认会跳过安装（认为已经装好），导致读者修改了代码但旧版本仍在生效。这种“沉默跳过”是 wheel 验证阶段最常见的迷惑源。

## 7.4 排除__pycache__与其他垃圾

### 7.4.1 默认的打包范围

`setuptools.find_packages()` 默认会扫描整个项目目录，把所有含 `__init__.py` 的目录都当作 Python 包。这一行为在简单项目里没问题，但稍微复杂的项目里容易把测试目录、临时脚本、构建中间产物误打入 wheel。

```python
# 不推荐：扫描全部
packages=find_packages()

# 推荐：显式排除测试与脚本
packages=find_packages(exclude=["tests*", "scripts*", "docs*"])
```

更彻底的方式是改用 `find_packages(include=["src*"])`，只允许 src 目录及其子包进入 wheel。这种“白名单”思路对长期维护更友好，新增目录不会自动被打包。

### 7.4.2 MANIFEST.in的作用

非 .py 文件（如 README、LICENSE、配置文件模板）默认不会进入 wheel。如果需要包含，要么在 setup.py 的 `package_data` 字段声明，要么用 MANIFEST.in 文件指定。MANIFEST.in 的语法极简，下面是一个典型例子。

```text
include README.md
include LICENSE
recursive-include src/templates *.json
recursive-exclude tests *
global-exclude __pycache__
global-exclude *.pyc
```

`global-exclude __pycache__` 与 `global-exclude *.pyc` 是几乎所有 Python 项目都应该加的两行，防止运行过程产生的 .pyc 缓存进入 wheel。

> 注意：读者也可以用 `python -m build` 的 verbose 输出反复检查产出。在 dist/*.whl 上跑 `unzip -l dist/*.whl` 会列出 wheel 内的所有文件，肉眼能看到的目录就是用户最终装到 site-packages 的内容。每次发布前做一次这种检查，能避免大多数“无意中打包了敏感文件”的事故。

## 7.5 本章小结

至此 my-agent-python-cli 已经具备了一份可分发的 wheel 产物。读者掌握了 wheel 的五段命名规则、build 工具链的使用方式、本地干净环境验证流程、以及如何精确控制打包范围。

下一章把这份 wheel 挂到 GitHub Releases，让全世界开发者可以用 `pip install <github-url>` 一行装上，跳过 PyPI 的审核与命名占坑流程。这条路径对 Agent CLI 项目特别合适：私有项目、企业内部分发、以及希望保留对发布节奏完全控制的情况，都更倾向 GitHub Releases 而非 PyPI。
