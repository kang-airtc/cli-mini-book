# 第08章 把wheel挂上GitHub Releases

> 作者：**光谷老亢**　|　源码地址：[https://github.com/kang-airtc/cli-mini-book](https://github.com/kang-airtc/cli-mini-book)

上一章产出了一份 my_agent_python_cli-1.0.0-py3-none-any.whl，但它还只是本机的一个文件。要让别人安装，需要给它一个稳定、可访问的 HTTPS 地址。最直接的两条路径是 PyPI 与 GitHub Releases。PyPI 是 Python 生态的中央仓库，类似 npmjs；GitHub Releases 则是任意 Git 仓库的版本标签下挂资产文件。本章选 GitHub Releases，原因有三：私有项目可以挂在私有仓库、不需要 PyPI 账号与审核、与 Git 标签天然绑定便于追溯。

## 8.1 Release的概念结构

### 8.1.1 三层结构：tag、release、assets

![图8-1 GitHub Release的资产关系结构](../figures/fig_08_01.png)

如图 8-1 所示，一个 GitHub Release 由三层构成：Git 标签（tag）、Release 元数据、附加资产（assets）。Tag 是 Git 仓库里的一个不可变指针，指向某个 commit；Release 是基于 tag 建立的对外发布对象，带有标题、描述、是否预发布等元数据；assets 是用户实际下载的产物，可以是 .whl、二进制、ZIP、安装脚本等任意文件。

三层结构带来的好处是版本追溯天然完整：读者拿到一个 my_agent_python_cli-1.0.0-py3-none-any.whl，可以通过对应的 v1.0.0 tag 找到精确的 commit、commit 找到代码、commit 关联的 PR 找到当时的讨论。这一链条是 PyPI 单纯上传 wheel 不具备的优势。

### 8.1.2 与PyPI的对比

PyPI 与 GitHub Releases 在分发能力上各有侧重，关键差异如表 8-1 所示。

**表 8-1 PyPI与GitHub Releases的对比**

| 对比维度 | PyPI | GitHub Releases |
|---------|------|----------------|
| 适用项目 | 公开包，希望进入 pip 搜索结果 | 任意项目，含私有 |
| 账号要求 | PyPI 账号 + 2FA | GitHub 账号 |
| 包名占坑 | 全局唯一，先到先得 | 不受全局命名限制 |
| 撤销难度 | 几乎不可撤销 | 可随时删除 Release |
| 与代码的绑定 | 仅上传产物 | 与 tag、commit 强绑定 |
| 适合Agent CLI | 面向广泛开发者 | 内部、私有、控制感强 |

如表 8-1 所示，GitHub Releases 更适合需要保留发布节奏完全控制权的项目，而 PyPI 适合希望被 pip search 发现的公开包。许多 Agent CLI 项目同时使用两条路径：稳定版上传 PyPI、Beta 与企业定制版只挂 GitHub Releases。

## 8.2 通过gh命令创建Release

### 8.2.1 gh CLI的安装与登录

gh 是 GitHub 官方 CLI，覆盖了仓库、Issue、PR、Release 的所有 API 操作。它本身就是上一章讨论过的“平台聚合时代”CLI 的典型。安装与登录命令如下。

```bash
# macOS 用 Homebrew 装
brew install gh

# 登录 GitHub
gh auth login

# 验证身份
gh auth status
```

`gh auth login` 会引导读者完成 OAuth 授权，可选 HTTPS 或 SSH 协议、可选浏览器或 token 模式。CI 环境则通过 GH_TOKEN 环境变量注入个人访问令牌。

### 8.2.2 打tag与推送

在创建 Release 前，需要先有一个对应的 Git tag。tag 名通常用 v 前缀加 semver 版本号。下面的命令演示从本地打 tag 到推到远程的完整序列。

```bash
# 确保工作树干净
git status

# 打 tag（带注释，便于在 GitHub 上显示）
git tag -a v1.0.0 -m "Release v1.0.0: initial public release"

# 推送 tag 到远程
git push origin v1.0.0
```

`git tag -a` 创建的是带注释 tag（annotated tag），相对轻量 tag（`git tag v1.0.0`）多了作者、日期、注释信息，是 Release 场景的推荐做法。

### 8.2.3 创建Release并上传wheel

tag 推送完成后，gh release create 一行命令同时建立 Release 元数据并上传 wheel。

```bash
# 创建 Release 并附加 wheel
gh release create v1.0.0 \
  dist/my_agent_python_cli-1.0.0-py3-none-any.whl \
  --title "my-agent-python-cli 1.0.0" \
  --notes "Initial release. Install via curl install.sh"

# 验证 Release 已创建
gh release view v1.0.0
```

命令第二行的 wheel 路径就是上传的资产。gh release create 支持一次性传多个文件，例如同时挂上不同平台的 wheel、源码 tar 包、install.sh 等。`--notes` 是 Release 描述，支持 Markdown 语法；当内容较长时，可以改用 `--notes-file release-notes.md`。

![图8-2 用户从GitHub Release安装my-agent-python-cli的完整链路](../figures/fig_08_02.png)

如图 8-2 所示，Release 一旦创建，用户机器就可以通过稳定 URL 下载并安装。

### 8.2.4 用pip直接装GitHub Release

下面这条命令演示了如何让用户从 GitHub Release 直接安装 wheel，跳过手动下载步骤。

```bash
# 从 Release 的固定版本 URL 安装
pip install \
  https://github.com/<owner>/my-agent-python-cli/releases/download/v1.0.0/my_agent_python_cli-1.0.0-py3-none-any.whl

# 验证命令可用
my-agent-py --help
```

URL 模式是固定的：`https://github.com/<owner>/<repo>/releases/download/<tag>/<filename>`。读者一旦发布过一次，下次更新只需要替换 tag 与文件名两段。

## 8.3 稳定URL与latest指针

### 8.3.1 固定版本URL与latest区别

GitHub Releases 提供两种 URL 形式：固定版本 URL 与 latest URL。前者指向具体 tag、永不变化；后者由 GitHub 动态解析为当前最新的 Release。两者的差异如下。

```text
# 固定版本（推荐生产环境）
https://github.com/<owner>/<repo>/releases/download/v1.0.0/<file>

# latest 指针（适合提供"始终最新版"入口）
https://github.com/<owner>/<repo>/releases/latest/download/<file>
```

`latest/download/<file>` 中的 `<file>` 不需要包含版本号，GitHub 会在响应里自动 redirect 到最新 Release 的同名文件。这个机制对 install.sh 很有用：脚本不需要硬编码版本号，跟随项目演进自动安装新版。

> 注意：latest URL 只能用于读者完全信任的项目。给企业用户提供这种 URL 时要慎重——一次错误的 Release 推送会立即影响所有现存用户。生产环境的最佳实践是固定版本，让用户主动升级。

### 8.3.2 预发布与草稿

并非每个 tag 都要立刻对外公开。gh release create 支持两种安全机制。

```bash
# 草稿：只有项目成员能看到
gh release create v1.1.0-rc1 dist/*.whl --draft

# 预发布：对外可见但标记为非稳定
gh release create v1.1.0-rc1 dist/*.whl --prerelease
```

草稿（draft）适合发布前的内部验证，对外完全不可见；预发布（prerelease）对外公开但不会影响 latest 指针——latest 始终指向最近一个非预发布 Release。Agent CLI 通常用预发布走 RC 渠道，让早期用户尝鲜，正式版再标记为 latest。

## 8.4 自动化Release流程

### 8.4.1 GitHub Actions触发

手工每次 build + create release 既容易出错又拖慢节奏。绝大多数项目把这个流程交给 GitHub Actions。下面是一段最小工作流配置，触发条件是推送以 v 开头的 tag。

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags:
      - 'v*'

jobs:
  build-and-release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.10'
      - name: Build wheel
        run: |
          pip install build
          python -m build --wheel
      - name: Create Release
        run: |
          gh release create ${{ github.ref_name }} dist/*.whl \
            --title "${{ github.ref_name }}" \
            --generate-notes
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

`github.ref_name` 在 tag 推送场景下自动等于 tag 名（如 v1.0.0）。`--generate-notes` 让 gh 根据自上次 Release 以来的 commit 自动生成 Release 描述，初稿质量已经够用，必要时再人工编辑。

### 8.4.2 多平台wheel的并行构建

如果 CLI 依赖了 C 扩展，需要为每个平台构建独立 wheel。GitHub Actions 的 matrix 机制可以并行触发多组构建。

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, macos-latest, windows-latest]
    python: ['3.10', '3.11', '3.12']
runs-on: ${{ matrix.os }}
```

这段配置会展开为 9 个并行任务，每个任务独立构建并上传对应平台与 Python 版本的 wheel。my-agent-python-cli 是纯 Python，不需要 matrix。但读者如果将来扩展到包含 C 扩展，这是标准做法。

> 注意：GITHUB_TOKEN 是 GitHub Actions 自动注入的临时令牌，默认权限有限，无法对仓库做高敏操作。如果工作流需要更高权限（例如跨仓库推送），需要在仓库设置里手动配置 PAT（Personal Access Token）或使用 GitHub Apps。

## 8.5 本章小结

至此读者已经把 my-agent-python-cli 的 wheel 挂到了 GitHub Releases。完整流程经过：本地 build、git tag、推送 tag、gh release create + 上传 wheel、用 pip 从 Release URL 直接安装。GitHub Actions 让这一切自动化，开发者只需要 `git tag v1.0.1 && git push origin v1.0.1`，剩下交给 CI。

下一章把发布链路的最后一公里打通：写一个 install.sh 脚本，让用户敲一行 `curl ... | bash` 就能装上 my-agent-python-cli，自动处理平台探测、Python 版本校验、PATH 提示等所有细节。这是绝大多数 Agent CLI 实际对外提供的安装入口。
