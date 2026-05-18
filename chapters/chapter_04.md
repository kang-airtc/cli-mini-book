# 第04章 发布到npmjs让世界装上

> 作者：**光谷老亢**　|　源码地址：[https://github.com/kang-airtc/cli-mini-book](https://github.com/kang-airtc/cli-mini-book)

上一章结束时，my-agent 已经能在本机通过 `npm install -g .` 全局调用。但这条命令依赖项目目录的物理位置，无法让别的开发者复用。要让任意一台联网的电脑都能 `npm install -g my-agent-node-cli` 装上，需要把这份代码推送到 npm 公共注册表。这一过程操作量不大，但每一步都涉及不可撤销的副作用：账号公开、包名抢占、版本号永久占用。下文按账号准备、发布前自检、首次发布、验证四个阶段展开。

## 4.1 账号与登录

### 4.1.1 注册npm账号

发布前需要一个 npm 账号。注册入口在 npmjs.com，需要邮箱激活和双因素验证（Two-Factor Authentication，2FA）。笔者建议开启 2FA 后再做任何发布操作，否则一旦 token 泄漏，攻击者可以无限制地往读者的命名空间发布恶意版本。

### 4.1.2 本地登录

注册完成后，在本地终端登录账号。登录命令如下。

```bash
# 登录 npm 公共注册表
npm login

# 验证当前登录身份
npm whoami
```

`npm login` 默认会打开浏览器完成 OAuth 授权，旧版本则在终端依次询问用户名、密码、邮箱、一次性验证码。`npm whoami` 返回当前登录用户名，是发布前的最简单自检手段。

> 注意：CI 环境无法走浏览器登录，需要使用 npm 后台生成的访问令牌（access token）。在 CI 中通常通过环境变量 NPM_TOKEN 注入，然后用 `npm config set //registry.npmjs.org/:_authToken=${NPM_TOKEN}` 完成认证。令牌应当使用 publish 权限而非全权限，并设置较短有效期。

## 4.2 发布前自检

### 4.2.1 包名查重与命名约定

npm 注册表里的包名是全局唯一的，先到先得。读者起的名字越通用，被占用的概率越高。检查方法是 `npm view`。

```bash
# 查包名是否已被注册
npm view my-agent-node-cli

# 已被注册时返回包元信息
# 未注册时返回 404 与 "Not found"
```

返回 404 表示包名可用。返回元信息表示已被占用，此时需要换名字或者使用作用域包（scoped package）。作用域包的形式是 `@username/pkg-name` 或 `@org-name/pkg-name`，命名冲突只在作用域内成立。绝大多数 Agent 厂商都采用作用域包，例如 @anthropic-ai/claude-code 与 @openai/codex。作用域包的另一个优点是搜索结果里能直接看出归属方。

### 4.2.2 关键字段检查

发布前最容易出问题的是 package.json 字段配置不完整。发布前必须确认的字段如表 4-1 所示。

**表 4-1 npm包发布前的关键字段检查清单**

| 字段 | 作用 | 常见错误 |
|------|------|---------|
| name | 包名 | 与已发布包重名、含大写字母 |
| version | 版本号 | 未递增、不符合 semver 语义 |
| main | 入口文件 | 指向源码而非编译产物 |
| bin | 可执行命令映射 | 路径错误或文件不存在 |
| files | 发布时打包的目录 | 漏掉 dist、误包含 src |
| repository | 源码仓库地址 | 缺失或写错 URL |
| license | 开源协议 | 缺失会触发 npm 警告 |

如表 4-1 所示，文件包含范围（files 字段）是最容易忽略的一项。漏掉 dist 会导致用户装到一个没有入口文件的空壳包，多包含 src 又会显著膨胀分发产物。建议在 files 里只列必要项，禁用 `.npmignore` 作为唯一过滤手段。

### 4.2.3 dry run预演

`npm publish --dry-run` 会执行发布流程的所有步骤但不真正上传，输出哪些文件会进入分发产物、总大小、解压后大小等关键信息。该命令是发布前最有效的最后一道自检。

```bash
# 预演发布，不实际推送
npm publish --dry-run

# 输出示例（节选）：
# Tarball Contents
# 1.2kB dist/cli.js
# 0.4kB package.json
# 0.3kB README.md
# Package size: 1.9 kB
# Unpacked size: 1.9 kB
# Total files: 3
```

读者应当反复确认 Tarball Contents 里只包含 files 字段允许的目录、unpacked size 在合理范围（一个 CLI 通常应该控制在 100KB 以内，多出来的内容往往是误打包的 node_modules 或源码）。

## 4.3 首次发布与验证

### 4.3.1 npm publish

确认 dry run 输出无误后，正式发布只需要一行命令。

```bash
# 公共发布
npm publish

# 作用域包默认是私有，要公开发布需要加 --access public
npm publish --access public
```

![图4-1 npm包发布的端到端流程](../figures/fig_04_01.png)

如图 4-1 所示，整个发布流程经过四个节点：本地打包（生成 tarball）→ 上传到 npm registry → registry 索引更新 → 用户机器的 npm install 能够命中。从 npm publish 命令成功到全球 CDN 完成同步，通常在几秒到一分钟之间。

### 4.3.2 验证发布结果

发布完成后，可以通过几种方式验证。

```bash
# 1. 查看发布到 registry 的元信息
npm view my-agent-node-cli

# 2. 看具体的 tarball 下载 URL
npm view my-agent-node-cli dist.tarball

# 3. 在另一台机器或者新目录里测试安装
mkdir /tmp/test-install && cd /tmp/test-install
npm install -g my-agent-node-cli
my-agent hello --name World
```

第 3 步是最关键的端到端验证：用另一台机器或者新建一个干净目录，确认安装与调用都正常。这一步能够暴露所有“本机能跑、别的机器跑不起来”类问题，例如 files 字段漏配、依赖包没列入 dependencies 等。

> 注意：发布到 npm 是不可撤销的。一旦发布成功，包名与该版本号永久占用。即便使用 `npm unpublish` 删除（且只允许在发布后 72 小时内），版本号也无法被复用，新版必须递增。这与 Git 的“commit 永久存在”是不同维度的约束：commit 还能 force push 覆盖，npm 版本号一旦占用就是占用。

### 4.3.3 版本递增

发布的下一个版本时，version 字段必须严格大于当前最新版本。推荐使用 `npm version` 命令而非手动编辑 package.json。

```bash
# 发布补丁版本（1.0.3 → 1.0.4）
npm version patch && npm publish

# 发布小版本（1.0.4 → 1.1.0）
npm version minor && npm publish

# 发布大版本（1.1.0 → 2.0.0）
npm version major && npm publish
```

`npm version` 会自动修改 package.json 的 version 字段、提交一个 Git commit、打一个对应的 tag。读者只要把这条命令与 `git push --tags` 结合，发布过程同时也是版本追溯过程，事后排查“哪个版本对应哪段代码”变得直接。

## 4.4 误发与撤销

### 4.4.1 unpublish窗口

如果发布后立刻发现错误（例如把测试代码或敏感信息打进了 tarball），还有一个 72 小时的窗口可以撤销。

```bash
# 撤销整个包（72 小时内）
npm unpublish my-agent-node-cli --force

# 只撤销某个特定版本
npm unpublish my-agent-node-cli@1.0.4
```

超过 72 小时后，npm 不再允许 unpublish。这一限制是为了保护下游依赖：如果一个被广泛依赖的包随意撤销旧版本，会导致大量项目构建失败。Agent CLI 通常没有大量下游依赖，但仍需谨慎使用 unpublish。

### 4.4.2 用deprecate代替撤销

更稳妥的做法是 `npm deprecate`，它不删除版本，而是为该版本标记一条弃用提示。用户安装时会看到警告，但已有用户不受影响。

```bash
# 把 1.0.4 标记为不推荐使用
npm deprecate my-agent-node-cli@1.0.4 "该版本存在配置错误，请升级到 1.0.5 或更高"
```

deprecate 没有时间窗口限制，是处理“已发布但有问题”场景的首选。读者可以把它当成 npm 版本号的“软撤回”。

## 4.5 本章小结与下一步

至此读者已经把 my-agent-node-cli 发布到 npmjs，全世界的开发者都能用 `npm install -g my-agent-node-cli` 装上。发布过程涉及的所有要点都已经走过：账号准备、2FA 安全、包名查重、关键字段确认、dry run 预演、版本递增、误发处理。

下一章不再扩大分发范围，而是回过头来打磨 CLI 自身的命令布局，让它看起来更像 Claude Code、OpenCode 等成熟产品。读者将学会用 commander 组织子命令分组、设计稳定的退出码、提供 `--output json` 让 CLI 同时友好于人类与 Agent 调用。
