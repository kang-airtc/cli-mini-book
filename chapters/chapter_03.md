# 第03章 从空目录到第一个Node CLI

> 作者：**光谷老亢**　|　源码地址：[https://github.com/kang-airtc/cli-mini-book](https://github.com/kang-airtc/cli-mini-book)

读者多半已经用 Node.js 写过一些工具脚本，运行方式是 `node my-script.js`。把同样的逻辑改造成可全局调用的 CLI，需要做的事情并不多，但每一步都对应一个具体的约定：package.json 里的 bin 字段、入口文件顶部的 shebang、commander 的子命令注册、TypeScript 的编译产物路径、npm install -g . 做本地链接。下文按这一顺序，从空目录起步搭出 agent-cli-demo 仓库里 my-agent-node-cli 子项目的最小骨架。

## 3.1 从脚本到CLI的边界

### 3.1.1 直接调用脚本的三个限制

`node my-script.js` 这种调用方式在三种场景下会很别扭。第一，脚本路径必须显式给出，没有进入 PATH 的方式，意味着读者每次都要 cd 到正确目录。第二，无法表达多个子命令，所有逻辑挤在一个文件里靠 `process.argv` 解析。第三，分发难度高：把脚本发给同事，对方要先装好 Node.js，再约定脚本放在哪个路径下，最后还要手动 chmod 加可执行权限。

CLI 形态把上述三件事一次性解决：注册全局命令名、用子命令树承载多种操作、用包管理器一行安装。

### 3.1.2 CLI形态的核心约定

要把 Node 脚本变成 CLI，本质上要满足三个约定。第一，package.json 的 bin 字段声明命令名与入口文件。第二，入口文件第一行必须是 shebang，告诉操作系统用 Node 解释器执行。第三，文件需要可执行权限。读者只要把这三件事做对，npm 在安装时会自动建立软链接，让命令进入全局 PATH。

## 3.2 项目骨架与package.json

### 3.2.1 初始化项目

新建一个空目录并完成 npm 初始化，命令如下。

```bash
mkdir my-agent-node-cli && cd my-agent-node-cli
npm init -y
```

`npm init -y` 会生成一份带默认值的 package.json。下面在它的基础上补 bin、files、main 等字段，使其成为一个标准的 CLI 包定义。

### 3.2.2 bin字段的核心作用

bin 字段决定了 npm 在安装时创建哪些可执行软链接。下面这份 package.json 是 my-agent-node-cli 子项目的实际内容，重点观察 bin 字段的语义。

```json
{
  "name": "my-agent-node-cli",
  "version": "1.0.3",
  "description": "A TypeScript CLI tool",
  "main": "dist/cli.js",
  "files": ["dist", "README.md"],
  "bin": {
    "my-agent": "./dist/cli.js"
  },
  "scripts": {
    "build": "tsc",
    "dev": "ts-node src/cli.ts"
  },
  "dependencies": {
    "commander": "^11.0.0"
  }
}
```

bin 字段的 key 是用户安装后在终端敲的命令名，value 是入口文件的相对路径。读者执行 `npm install -g .` 后，npm 会在全局 bin 目录创建一个名为 my-agent 的软链接，指向 dist/cli.js。从此 my-agent 就是全局可调用的命令。

files 字段列出发布到 npm 时实际打包的目录，避免源码 src、构建配置 tsconfig.json 等无用文件进入分发产物。后续章节做正式发布时会详细讨论。

### 3.2.3 shebang与可执行权限

入口文件 dist/cli.js 的第一行必须是 shebang，告诉操作系统用什么解释器执行该文件。Node CLI 的标准写法如下。

```javascript
#!/usr/bin/env node
```

`env node` 而不是直接写 /usr/bin/node 的好处是跨发行版与跨用户安装路径兼容。npm 在创建软链接时会自动给目标文件加 0755 权限，因此读者不需要手动 chmod。但如果是 TypeScript 项目，shebang 写在 src/cli.ts 里，需要 TypeScript 编译器保留这一行。

> 注意：tsc 默认不会保留 shebang，因为它把这一行当作非法语法直接报错。解决办法是把 shebang 写在 src/cli.ts 的最顶部，并在 tsconfig.json 里开启 `"removeComments": false`。tsc 5.0 及以上版本会将顶部 shebang 当作特殊注释保留到编译产物中。

## 3.3 用commander写第一个子命令

### 3.3.1 安装commander

commander 是 Node.js 生态最常用的 CLI 框架，提供子命令、选项、参数、帮助文本自动生成等基础能力。安装命令如下。

```bash
npm install commander
npm install -D typescript ts-node @types/node
```

第二行装的是开发期依赖：TypeScript 编译器、ts-node（直接运行 .ts 文件，开发阶段用）、@types/node（Node 内置 API 的类型声明）。

### 3.3.2 hello子命令的最小实现

下面这段代码是 src/cli.ts 的最小骨架，定义了一个 hello 子命令，演示 commander 的核心 API。

```typescript
#!/usr/bin/env node
import { Command } from 'commander';

const program = new Command();

program
  .name('my-agent')
  .description('My Agent CLI demo')
  .version('1.0.0');

program
  .command('hello')
  .description('Say hello')
  .option('-n, --name <name>', '指定名字', 'World')
  .action((options) => {
    console.log(`Hello, ${options.name}!`);
  });

program.parse();
```

代码骨架由四块构成：创建 Command 实例、设置元信息、注册子命令、调用 parse 触发解析。program.parse() 不带参数时默认使用 process.argv，commander 会自动匹配子命令并调用对应的 action 回调。

### 3.3.3 选项与参数的区别

commander 把命令行输入区分为选项和参数。option 用 `-x, --xxx` 语法声明，对应命令行里的 `--name Alice` 或 `-n Alice`。argument 用尖括号或方括号声明位置参数，对应命令行里直接跟在子命令后面的值。下面是一个同时使用两者的例子。

```typescript
program
  .command('chat')
  .description('开始对话')
  .argument('[message]', '初始消息')
  .option('--stdin', '从标准输入读取上下文')
  .action((message, options) => {
    if (options.stdin) {
      // 从 process.stdin 读取
    }
    console.log('You said:', message ?? '(empty)');
  });
```

![图3-1 Node CLI项目目录结构](../figures/fig_03_01.png)

如图 3-1 所示，至此项目的核心目录已经成形：src/cli.ts 是源码、dist/cli.js 是编译产物、node_modules 是依赖、package.json 是清单。

## 3.4 TypeScript编译与本地链接

### 3.4.1 tsconfig的关键配置

src/cli.ts 是 TypeScript 文件，运行前需要先编译为 JavaScript。tsconfig.json 的最小配置如下。

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true
  }
}
```

outDir 指定产物输出到 dist 目录，与 package.json 的 bin 字段路径对应。rootDir 限定源码范围，避免 tsc 误编译 node_modules 里的文件。module 选 commonjs 是 Node 生态的传统选择，对应入口文件用 require。

### 3.4.2 本地链接验证

每次代码改动后，执行 `npm run build` 触发 tsc 编译，然后用 `npm install -g .` 把当前目录作为一个包做全局安装。安装完成后，读者就能在任意路径下敲 my-agent 验证效果。下面给出完整的本地验证命令序列。

```bash
# 1. 开发期直接跑（不需要编译）
npm run dev -- hello --name Alice

# 2. 编译到 dist 目录
npm run build

# 3. 把当前目录作为包做全局安装
npm install -g .

# 4. 在任意路径调用
cd ~ && my-agent hello --name Bob

# 5. 卸载
npm uninstall -g my-agent-node-cli
```

第 1 步的 `--` 是 npm 的语法，表示 `--` 后面的参数透传给 dev 脚本，不是 npm 自己消费。这一点初学者经常忽略，导致选项被 npm 吞掉。

### 3.4.3 验证软链接位置

执行完 `npm install -g .` 后，可以查看全局 bin 目录验证链接是否创建成功。

```bash
ls -l $(npm config get prefix)/bin/my-agent
```

输出会显示 my-agent 是一个软链接，指向项目目录下的 dist/cli.js。这正是前一章讲到的 npm 全局安装机制的实地验证。

> 注意：本地链接还有另一种方式 `npm link`，它会先在源项目目录建立全局符号链接，再在使用项目中通过 `npm link <pkg-name>` 引用。`npm install -g .` 更直接，适合开发期反复验证；`npm link` 更适合多项目共享调试。两者卸载方式略有差异，混用容易残留链接，建议在一个项目里只选一种。

## 3.5 易出错点与Agent调用视角

### 3.5.1 Windows平台shebang的失效

shebang 是 Unix 约定，Windows 的 cmd 与 PowerShell 并不识别 `#!/usr/bin/env node`。npm 在 Windows 上安装全局包时，会同时生成 .cmd 与 .ps1 包装脚本，由这些包装脚本调用 node 执行入口文件。换言之，Windows 用户敲 my-agent 实际上运行的是 my-agent.cmd，而不是 my-agent 文件本身。这一机制对读者透明，但调试时偶尔需要意识到包装层的存在。

### 3.5.2 编译产物路径不匹配

最常见的错误是 package.json 里 bin 字段写了 ./dist/cli.js，但 tsc 实际把产物输出到了项目根目录或别处。读者应当反复确认两个事实：tsconfig 的 outDir 与 bin 路径一致、tsc 编译没有报错。若 bin 指向的文件不存在，npm install -g . 不会立刻报错，但执行命令时会得到 “command not found” 或 “ENOENT”。

### 3.5.3 退出码与Agent调用

CLI 不仅给人用，也要给程序用。一个被 Agent 调用的 CLI，关键之一是退出码的语义稳定：成功返回 0，参数错误返回 2，运行时错误返回 1。commander 默认在解析失败时返回 1。如果读者要被另一个 Agent 编排调用，建议在 action 回调里显式 `process.exit(0)` 或 `process.exit(<非零>)`，避免依赖运行时默认行为。

> 注意：被 Agent 调用的 CLI，错误信息应当写到标准错误流（process.stderr），而不是混在标准输出（process.stdout）里。这样 Agent 在解析输出时只需要读 stdout，不会被错误日志干扰。这是给程序看的 CLI 与给人看的 CLI 在输出契约上的关键差异。

## 3.6 本章小结

至此读者已经拥有一个能用 `npm install -g .` 装到全局、用 my-agent hello 调用的 Node CLI。这一过程涉及的所有约定都已逐一打通：bin 字段对应命令名、shebang 让操作系统知道用 Node 解释、commander 提供子命令骨架、tsc 把 TypeScript 编译到 dist、`npm install -g .` 把项目目录链接到全局 bin。

下一章把这份本地能跑的 CLI 发布到 npmjs，让全世界的开发者都能用 `npm install -g my-agent-node-cli` 装上。发布的关键不在于命令复杂，而在于版本号管理、包名查重、发布前的字段检查等几处细节。
