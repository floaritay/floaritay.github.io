# DeepSeek Harness

## 参考资料

- https://deepseek-harness.github.io/deepseek-harness/reference/
- https://deepseek-harness.github.io/deepseek-harness/develop/basic/

# 目录

- [1 配置体系与目录结构](#1-配置体系与目录结构)
  - [1.1 程序本体](#11-程序本体)
  - [1.2 用户级配置](#12-用户级配置)
    - [1.2.1 可选兼容根目录](#121-可选兼容根目录)
  - [1.3 项目级配置](#13-项目级配置)
  - [1.4 规则与技能的加载优先级](#14-规则与技能的加载优先级)
  - [1.5 DSH 不支持的约定](#15-dsh-不支持的约定)
- [2 插件基础](#2-插件基础)
  - [2.1 插件与最小文件结构](#21-插件与最小文件结构)
  - [2.2 三种形态](#22-三种形态)
  - [2.3 本地加载：--patch 覆盖层](#23-本地加载--patch-覆盖层)
  - [2.4 生命周期（Fiber）](#24-生命周期fiber)
  - [2.5 资源自动清理](#25-资源自动清理)
  - [2.6 插件配置与热替换](#26-插件配置与热替换)
- [3 依赖与服务](#3-依赖与服务)
  - [3.1 内置服务](#31-内置服务)
  - [3.2 声明依赖（inject）](#32-声明依赖inject)
  - [3.3 可选依赖](#33-可选依赖)
- [4 对外暴露能力](#4-对外暴露能力)
  - [4.1 用 defineTool 注册工具](#41-用-definetool-注册工具)
  - [4.2 工具字段与示例](#42-工具字段与示例)
  - [4.3 规范值 canonical value](#43-规范值-canonical-value)
  - [4.4 用 Service 基类提供命名服务](#44-用-service-基类提供命名服务)
  - [4.5 消费与类型声明](#45-消费与类型声明)
- [5 插件间协作](#5-插件间协作)
  - [5.1 事件机制](#51-事件机制)
    - [5.1.1 五种分发模式](#511-五种分发模式)
    - [5.1.2 监听与触发](#512-监听与触发)
    - [5.1.3 事件类型安全](#513-事件类型安全)
  - [5.2 服务隔离](#52-服务隔离)
  - [5.3 scope 作用域](#53-scope-作用域)
  - [5.4 shadowing 与 restriction](#54-shadowing-与-restriction)
- [6 能力可替换机制](#6-能力可替换机制)
- [7 Bundle 与 Profile](#7-bundle-与-profile)
  - [7.1 概念对比](#71-概念对比)
  - [7.2 Bundle 的文件结构](#72-bundle-的文件结构)
  - [7.3 Profile 的文件结构](#73-profile-的文件结构)
  - [7.4 安装与配置加载顺序](#74-安装与配置加载顺序)
  - [7.5 检查生效配置与移除](#75-检查生效配置与移除)
- [8 插件分发](#8-插件分发)
  - [8.1 三种途径概览](#81-三种途径概览)
  - [8.2 npm 与 tarball](#82-npm-与-tarball)
  - [8.3 Git 安装](#83-git-安装)
- [9 概念快速对照](#9-概念快速对照)

---

# 1 配置体系与目录结构

DSH 的配置分为「程序本体」「用户级配置」「项目级配置」三层。

## 1.1 程序本体

DSH 的安装目录：

```text
D:\DSH\
├─ DeepSeek Harness.exe
├─ resources\
│  ├─ app.asar              # 打包后的主程序，日常不要直接修改
│  └─ app.asar.unpacked\    # 随包的解包资源
├─ locales\                 # 界面语言资源
├─ *.dll                    # Electron / Chromium 运行库
└─ version
```

运行时依赖（Python、Node 等）：

```text
C:\Users\user\.dsh\dsh-runtimes\
```

## 1.2 用户级配置

对整个 DSH 生效，不限于某个项目：

```text
C:\Users\user\.dsh\
├─ AGENTS.md                # 用户全局指令 / 规则
├─ skills\                  # 用户全局技能
│  └─ skill\
│     ├─ SKILL.md           # 技能说明与操作流程
│     └─ scripts\
├─ sessions\                # 会话记录
├─ attachments\             # 聊天附件、图片等
├─ storages\                # DSH 内部存储
├─ profiles\                # 配置档案
├─ cache\                   # 缓存
├─ llm-deepseek\            # 模型相关配置/缓存
├─ dsh-runtimes\            # 内置 Python / Node 运行时
├─ .anonymous-user-id
└─ .credentials.yaml        # 凭据文件，不要提交或分享
```

### 1.2.1 可选兼容根目录

DSH 还会读取共享 agents 根目录：

```text
C:\Users\user\.agents\
├─ AGENTS.md                # 可选的第二份全局规则
└─ skills\                  # 可选的第二技能根，优先级低于 .dsh\skills
```

## 1.3 项目级配置

```text
D:\WorkSpace\
├─ AGENTS.md                # 可选：项目规则
├─ .dsh\
└─ └─ skills\               # 可选：项目技能
```

项目级规则文件也可以使用以下命名：

```text
AGENTS.md
AGENTS.local.md
CLAUDE.md
CLAUDE.local.md
```

DSH 会从项目根目录向当前工作目录逐层加载，越靠近工作目录的规则优先级越高。

项目级技能目录：

```text
<项目根>\.dsh\skills\<技能名>\SKILL.md
<项目根>\.agents\skills\<技能名>\SKILL.md
```

## 1.4 规则与技能的加载优先级

#### 指令 / 规则

```text
用户全局 AGENTS.md
  → 共享 agents 根 AGENTS.md
    → 项目根 AGENTS.md
      → 子目录 AGENTS.md
        → AGENTS.local.md / CLAUDE.local.md
```

越具体、越靠近当前工作目录的规则优先级越高。

#### 技能

```text
项目 .dsh/skills
  → 项目 .agents/skills
    → 自定义技能目录
      → 用户 .dsh/skills
        → 用户 .agents/skills
```

同名技能按上述顺序取优先级最高的一份。

## 1.5 DSH 不支持的约定

```text
MEMORY.md                 不存在
DSH 自己的 .rules/ 目录   不存在
Agent.md                  不存在
rules/                  不会被加载
@path 导入                不会展开
```

---

# 2 插件基础

插件是扩展 DSH 能力的基本单元。一个插件是一个导出 apply 函数的 TypeScript 模块，框架在加载插件时调用 apply，并传入一个 ctx（Context），通过 ctx 注册能力，比如事件监听、工具、LLM 适配器。

- ctx 是框架传给每个插件的上下文对象。
- ctx 既是注册能力的入口，也记录了插件注册的一切资源。

## 2.1 插件与最小文件结构

一个最小插件通常就是一个模块文件：

```text
my-plugin/
└── src/
│   └── index.ts   # 导出 apply(ctx)
└── cordis.yml     # patch 覆盖层：告诉框架插入哪个插件
```

插件代码本身只需要导出：

```ts
// index.ts
import type { Context } from '@deepseek-ai/cordis'

// name 是插件名，用于在日志与配置中标识这个插件
export const name = 'my-plugin'

// apply 是插件的入口：框架加载插件时调用它
export function apply(ctx: Context) {
  // 接下来向 ctx 注册工具、服务、事件等
  // 需要的依赖在 apply 执行前就已就绪
  console.log('[my-plugin] plugin loaded!')  // 加载时打印一行日志
}
```

对应地，`cordis.yml` 的作用是告诉框架"插入哪个插件、插件文件在哪"。它是一份 patch 覆盖层的 YAML 数组：

```yml
# my-plugin/cordis.yml
# 覆盖层：向启动的 profile 插入一条插件行
- insert:
    - id: hello
      # name 指向插件模块；本地调试用绝对源码路径
      name: '/absolute/path/to/my-plugin/src/index.ts'
```

其中 `id` 是这条插件行在配置里的标识（后续覆盖、热更新都靠它定位），`name` 是被加载的插件模块入口。这里的 `name` 用了绝对源码路径，只在本机有效；要分发就得打包成 Bundle 改成包名（见第 7 章）。

## 2.2 三种形态

除了函数形式，插件还支持对象形式和类形式。

```ts
// 对象形式：一个默认导出对象
import type { Context } from '@deepseek-ai/cordis'

export default {
  name: 'my-plugin',
  inject: ['tools'],
  apply(ctx: Context) {
    // ...
  },
}

// 类形式：Service 子类，可对外提供服务
import { Service, type Context } from '@deepseek-ai/cordis'

export default class MyService extends Service {
  static inject = ['tools']

  constructor(ctx: Context) {
    // 第一个参数是 ctx，第二个参数是服务名
    super(ctx, 'myService')
    // 同步初始化放在构造函数里
  }
}
```

| 形态 | 写法 | 适用场景 |
| :--- | :--- | :--- |
| 函数形式 | 导出独立的 `apply` 函数 | 大多数插件，最简单直接 |
| 对象形式 | `export default` 一个带 `name` / `inject` / `apply` 的对象 | 需要同时声明元信息时 |
| 类形式 | `export default` 一个 `Service` 子类 | 插件需要向其他插件提供服务时 |

## 2.3 本地加载：--patch 覆盖层

`--patch` 是一个命令行启动开关，用于**临时加一层本地插件**，适合开发调试。

### 什么是 patch / 覆盖层

DSH 加载插件不是"读一个总配置文件"，而是**从空根开始、按层叠加**出一棵插件树。每一层都是一个 **patch 覆盖层（overlay）**：即一份「patch 条目的 YAML 数组」，用 `insert` 插入插件行，或用插件 id 覆盖既有行。

`--patch` 的作用就是：**把某个 patch 文件塞进加载顺序的最高优先级层**，让它叠加进 profile，从而只对这一次启动生效、不写进你的 profile。因此：

- `--patch` 是「**从命令行录入一个覆盖层的入口**」，它本身不是文件；
- `--patch` 的**值**（`./my-plugin/cordis.yml`）才是覆盖层文件，它的内容格式与平时见到的 `cordis.patch.yml` 是**同一种**。

### 层级位置

在四层加载顺序里（见第 7 章），`--patch` 位于第 4 层、最后叠加，**优先级最高**——它会按插件 id **整行替换** profile、home、bundle 各层同 id 的那一行（不是深度合并）。所以一次性的本地覆盖用 `--patch` 很方便，且不留残余。

```shell
pnpm dsh web --patch ./my-plugin/cordis.yml
```
按代码，启动期间，终端会打印日志。

如果你自己写了一个插件，本地调试可以用 --patch；要分发给别人，就把它打包成 Bundle，再通过 `dsh plugin --profile <name> add` 装进某个 Profile。

## 2.4 生命周期（Fiber）

DeepSeek Harness 使用 Cordis 插件模型管理插件生命周期。每个插件实例都有一个对应的 Fiber，负责跟踪插件状态、依赖关系和需要清理的资源。

Fiber 是 Cordis 中表示一个插件运行实例的对象。当插件被加载时，框架会创建对应的 Fiber，用于管理插件的生命周期。主要负责：记录插件当前的生命周期状态、保存经过校验的插件配置、跟踪插件需要的服务依赖、管理插件注册的事件、工具和其他资源、在插件卸载时执行清理操作。

可以通过 ctx.fiber 获取当前插件所属的 Fiber：

```ts
export function apply(ctx: Context) {
  const fiber = ctx.fiber

  console.log(fiber.state) // fiber.state 表示当前生命周期状态
}
```

一个正常加载并最终卸载的插件，通常经历以下状态：

```txt
PENDING → LOADING → ACTIVE → UNLOADING → DISPOSED
```

一个正常加载的插件会从 PENDING 先进入 LOADING，执行 apply() 中的初始化操作，成功后进入 ACTIVE。当插件需要卸载时，会进入 UNLOADING，执行相应的资源清理，完成后进入 DISPOSED。如果初始化失败，插件可能进入 FAILED。

通过 Cordis 生命周期管理的注册，通常不需要开发者再手动编写对应的卸载逻辑。但对于直接使用 Node.js API 创建的定时器、文件监听器或网络连接，框架并不一定能够自动追踪，需要使用 ctx.effect() 显式管理。

```ts
// my-plugin/src/timer-plugin.ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'timer-plugin'

export function apply(ctx: Context) {
  ctx.effect(() => {
    // 创建定时器
    const timer = setInterval(() => {
      console.log('timer running')
    }, 1000)

    console.log('timer started')

    // 插件卸载时清理
    return () => {
      clearInterval(timer)
      console.log('timer stopped')
    }
  })
}
```

注意：ctx.effect() 中的初始化逻辑立即执行。ctx.effect() 返回的处置器在卸载时执行。

## 2.5 资源自动清理

通过 ctx 注册的任何东西——事件监听、工具、定时器——在插件卸载时都会被自动清理。不需要手动。因为所有通过 ctx 的注册都被记在插件的 Fiber 作用域里。卸载时，框架按注册顺序的逆序撤销它们。

下面这些操作都会被自动追踪和清理。

| 注册操作 | 卸载时的行为 |
| :--- | :--- |
| `ctx.on(event, handler)` | 事件监听自动移除 |
| `ctx.tools.register(tool)` | 工具注册自动撤销 |
| `ctx.llm.registerAdapter(names, adapter)` | LLM 适配器注册自动撤销 |
| `ctx.effect(() => cleanup)` | 告诉框架怎么清理不在上面列表里的资源，执行返回的 disposer 清理函数 |

插件可能注册多个需要清理的资源。在 Fiber 卸载时，处置器会按照注册顺序的逆序开始执行。

```ts
import type { Context } from '@deepseek-ai/cordis'

export function apply(ctx: Context) {
  ctx.effect(() => {
    console.log('注册资源 A')

    return () => {
      console.log('清理资源 A')
    }
  })

  ctx.effect(() => {
    console.log('注册资源 B')

    return () => {
      console.log('清理资源 B')
    }
  })
}
```

注册时先 A 后 B，卸载时先 B 后 A。

注意：多个异步处置器不保证按顺序逐个执行完毕。虽然处置器按照逆注册顺序开始调用，但多个异步处置器可能并发运行。如果清理步骤存在顺序依赖，应放到同一个异步处置器中，并使用 await 控制执行顺序。

除了依赖变化和热替换，Cordis 也支持主动卸载插件。通过 ctx.plugin() 加载插件时，可以获取对应的 Fiber，并在需要时调用 dispose()。

```ts
import type { Context } from '@deepseek-ai/cordis'

function myPlugin(ctx: Context) {
  console.log('child plugin loaded')

  ctx.effect(() => {
    return () => {
      console.log('child plugin cleaned up')
    }
  })
}

// 以下演示在已有 Context 中加载和卸载插件
async function demo(ctx: Context) {
  // 加载插件，得到 Fiber
  const fiber = ctx.plugin(myPlugin)

  // 手动卸载插件
  await fiber.dispose()

  console.log('child plugin disposed')
}
```

子插件：Cordis 允许插件通过 ctx.plugin() 加载其他插件。每个子插件拥有自己的 Fiber，可以独立管理生命周期和资源。

```ts
import type { Context } from '@deepseek-ai/cordis'

function childPlugin(ctx: Context) { // 定义子插件
  console.log('子插件加载')

  ctx.effect(() => {
    return () => {
      console.log('子插件清理')
    }
  })
}

export function apply(ctx: Context) {
  console.log('父插件加载')

  // 注册子插件，子插件可以是函数、对象或 Service 子类
  ctx.plugin(childPlugin)
}
```

## 2.6 插件配置与热替换

greet 工具把问候语写死在代码里，不同部署想换就得改代码。能否在 cordis.yml 中改变这个值，而不需要修改代码？接下来让插件接受 cordis.yml 传入的配置。

在插件中导出一个 Config 接口和同名的 Schemastery schema。默认值直接写在 schema 字段上。

```ts
// my-plugin/src/my-plugin.ts
import type { Context } from '@deepseek-ai/cordis'
import Schema from '@deepseek-ai/schemastery'

export const name = 'my-plugin'

// Config 接口：定义插件接受哪些配置项
export interface Config {
  greeting: string    // 问候语
  maxRetries: number  // 最大重试次数
  verbose?: boolean   // 是否输出详细日志（可选）
}

// 同名的 Config schema：默认值写在这里
export const Config: Schema<Config> = Schema.object({
  greeting: Schema.string().default('Hello'),
  maxRetries: Schema.number().default(3),
  verbose: Schema.boolean().default(false),
})

// apply 的第二个参数就是校验后的配置
export function apply(ctx: Context, config: Config) {
  // 打印的是用户传入的值或 schema 默认值
  console.log(config.greeting)
}
```

在 cordis.yml 里传入配置，加一个 config 字段：

```yml
# my-plugin/cordis.yml
- insert:
    - id: hello
      name: '/absolute/path/to/hello-plugin/src/my-plugin.ts'
      config:
        greeting: 'hello'
        maxRetries: 5
```

需要更严格的校验时，用 Schemastery 表达约束。

Schema 在插件加载时执行校验。如果配置不合法，插件会加载失败，并给出明确错误信息。

```ts
// my-plugin/src/validated-plugin.ts
import type { Context } from '@deepseek-ai/cordis'
import Schema from '@deepseek-ai/schemastery'

export const name = 'validated-plugin'

export interface Config {
  apiKey: string                 
  timeout: number                
  mode: 'fast' | 'accurate'     
}

export const Config = Schema.object({
  apiKey: Schema.string().required(),  // 必填
  timeout: Schema.number().default(30000),  // 超时毫秒数
  mode: Schema.union(['fast', 'accurate']).default('fast'),   // 只能取这两个值之一，默认 fast
})

export function apply(ctx: Context, config: Config) {
  // config 已经过校验，类型安全
}
```

凡是不同部署可能需要采用不同值的参数，都必须定义为配置字段。

配置变更会触发插件热替换（HMR）：修改 cordis.yml 中某个插件的 config 后，框架会卸载旧实例并加载新实例。由于注册都属于 effect 并会自动清理，替换后不会保留旧实例的注册。

---

# 3 依赖与服务

多数插件要声明依赖来使用某个服务。服务是一个插件向其他插件公开的命名能力。在 Harness 中，tools、llm、agents 都是服务，它们挂载在 ctx 上。

## 3.1 内置服务

| 内置服务 | 是什么 | 典型用法 |
| :--- | :--- | :--- |
| `ctx.tools` | 工具运行时（ToolRuntime） | 注册 / 调用工具 |
| `ctx.llm` | 大语言模型服务（LLM） | 注册适配器、发起模型请求 |
| `ctx.agents` | 智能体服务（Agent） | 管理子智能体 |

## 3.2 声明依赖（inject）

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'my-tool-plugin'
// 声明依赖：需要 tools 服务
export const inject = ['tools']

export function apply(ctx: Context) {
  // apply 执行时，inject 声明的服务一定已经全部就绪
  ctx.tools.register(/* ... */)
}
```

如果某个服务还没就绪，插件不会执行，也不报错。它的 Fiber 会停在 PENDING 状态，等服务出现。服务出现后变为 LOADING，执行 apply，变为 ACTIVE 状态。

## 3.3 可选依赖

如果某个服务可用可不用，用可选依赖：不写 inject，在使用处用 ctx.get() 查询。

```ts
import type { Context } from '@deepseek-ai/cordis'

export function apply(ctx: Context) {
  // metrics 服务可能在也可能不在
  const metrics = ctx.get('metrics')
  // 可选链：不存在就跳过，不报错
  metrics?.record('plugin_loaded', 1)
}
```

如果依赖的服务消失（例如提供方被替换时），插件会被自动卸载（ACTIVE → DISPOSED），待服务恢复后重新加载。

---

# 4 对外暴露能力

插件对外提供能力，主要有两种方式：把函数暴露成模型可调用的工具（defineTool），或向其他插件提供命名服务（Service 基类）。

## 4.1 用 defineTool 注册工具

在 dsh 里，工具通过 ctx.tools.register 注册到工具注册表。

defineTool 是定义工具的 DSL，它接收一个对象，描述工具的全部信息。

| 字段 | 作用 | 说明 |
| :--- | :--- | :--- |
| `name` | 工具名 | 模型用它发起调用 |
| `description` | 工具说明 | 告诉模型这个工具做什么 |
| `parameters` | 入参 schema | 类型化定义，`defineTool` 据此推导并校验 `args` |
| `output.schema` | 返回值 schema | 声明 `execute` 返回的规范值类型 |
| `output.render` | 结果格式化 | 把规范值转成面向模型的内容 |
| `execute` | 工具实现 | 真正执行逻辑，返回规范值 |

## 4.2 工具字段与示例

```ts
// my-plugin/src/index.ts
import type { Context } from '@deepseek-ai/cordis'
import { defineTool } from '@deepseek-ai/dsh-tools'

export const name = 'greet-tool'
// 需要 tools 服务：注册工具的前提
export const inject = ['tools']

export function apply(ctx: Context) {
  // 注册一个名为 greet 的工具
  ctx.tools.register(defineTool({
    // 工具名：模型会以这个名字发起调用
    name: 'greet',
    // 工具说明：告诉模型什么时候用
    description: 'Greet someone by name.',
    // 入参 schema：defineTool 会推导并校验 args
    parameters: {
      name: { type: 'string', required: true, description: 'The name to greet' },
    },
    // 输出定义
    output: {
      // 规范值类型：execute 的返回值
      schema: { type: 'string' },
      // render：把规范值转成面向模型的内容
      render: (_args, value) => [{ type: 'text', text: value }],
    },
    // 工具实现：真正执行逻辑
    async execute(args) {
      // 返回规范值，这里是一个字符串
      return `Hello, ${args.name}!`
    },
  }))
}
```

```shell
# 启动
pnpm dsh web --patch ./my-plugin/cordis.yml
```

在对话中让模型使用这个工具，轨迹中会看到对应 tool call。

工具的 name、description、parameters、output 会自动组装进模型提示词。

## 4.3 规范值 canonical value

规范值（canonical value）是 execute 返回、output.schema 声明的值。可以通过不同 render 变成不同格式。

## 4.4 用 Service 基类提供命名服务

前面用了 ctx.tools、ctx.llm、ctx.agents 这些内置服务。现在用 Service 基类自己提供一个命名服务，并让消费方获得完整的类型提示。

用 Service 基类派生一个子类，在构造函数里调用 super(ctx, '服务名') 注册命名服务。

```ts
// my-plugin/src/metrics-service.ts
import { Service, type Context } from '@deepseek-ai/cordis'

// 服务也允许依赖其它服务，用静态 inject 声明
export default class MetricsService extends Service {
  static inject = ['llm']  // 本服务需要 llm 服务先就绪

  constructor(ctx: Context) {
    // 第二个参数 'metrics' 就是服务名，挂载到 ctx.metrics
    super(ctx, 'metrics')
  }

  // 对外公开的服务方法
  record(event: string, value: number) {
    // 这里记录一条指标，例如工具调用次数
    // 真实实现会写入指标后端，这里省略
  }
}
```

## 4.5 消费与类型声明

加载上面这个插件后，消费方就能通过 ctx.metrics 访问它。

```ts
// my-plugin/src/use-metrics.ts
// 消费方声明依赖 metrics 服务
export const inject = ['metrics']

export function apply(ctx: Context) {
  // 调用服务方法：记录一次工具调用
  ctx.metrics.record('runoob_tool_call', 1)
}
```

使用 declare module 声明合并，让 ctx.metrics 拥有正确的类型。这样写代码时会有自动补全，编译期也能发现拼错服务名的错误。

```ts
// my-plugin/src/metrics-service.ts
import { Service, type Context } from '@deepseek-ai/cordis'

// 声明合并：告诉 TypeScript，Context 上有一个 metrics 字段
declare module '@deepseek-ai/cordis' {
  interface Context {
    metrics: MetricsService
  }
}

export default class MetricsService extends Service {
  constructor(ctx: Context) {
    super(ctx, 'metrics')
  }

  record(event: string, value: number) {
    /* 实现省略 */
  }
}
```

---

# 5 插件间协作

多个插件、多个 agent 之间需要通信与隔离，DSH 提供了事件机制、服务隔离与 scope 作用域三种协作手段。

## 5.1 事件机制

插件之间怎么松耦合通信？事件就是 Cordis 的通信核心机制。

### 5.1.1 五种分发模式

| 模式 | 分发方法 | 是否 await | 顺序 | 是否有返回值 | 典型场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `emit` 广播 | `ctx.emit` | 否 | 按注册顺序 | 否 | 通知类：所有监听者观察 |
| `bail` 短路 | `ctx.bail` | 否 | 按注册顺序 | 是 | 决策类：第一个有效返回值胜出 |
| `serial` 顺序 | `ctx.serial` | 是 | 按注册顺序 | 是 | 分阶段初始化：按序执行并等待 |
| `waterfall` 流水线 | `ctx.waterfall` | 否 | 按注册顺序 | 是 | 处理链：逐层包装下游返回值 |
| `parallel` 并行 | `ctx.parallel` | 是 | 全部并行 | 否 | 扇出：多个监听者并行处理 |

每个事件有且只有一种分发模式，且只能通过对应方法分发。

### 5.1.2 监听与触发

事件分监听与触发两端。

```ts
// emit：所有监听器同步执行，返回值会被忽略。
// 触发方：广播一条「就绪」消息
ctx.emit('my-plugin/ready', { id: 'worker-1' })
// 监听方：收到就绪消息，打印日志
ctx.on('my-plugin/ready', ({ id }) => {
  console.log(`${id} is ready`)
})

// bail：监听器按顺序运行，第一个不是 null、false 或 undefined 的返回值会成为最终结果。
// 分发方：做一次检查，取第一个「有意见」的结果
const result = ctx.bail('some-check', input)
// 监听方：命中拦截条件就返回 'blocked'，否则继续
ctx.on('some-check', (input) => {
  if (shouldBlock(input)) return 'blocked'
  // 返回 null / false / undefined 表示「我没意见」，让后面的监听器继续
})

// serial：监听器按注册顺序依次执行，并等待异步结果。第一个不是 null、false 或 undefined 的返回值会终止后续执行。
// 顺序执行一段分阶段初始化，等每一阶段完成
await ctx.serial('setup-phase', context)

// waterfall：每个监听器可以包装下游返回值，形成处理链。监听器接收 (...args, next)，调用 next() 会执行下游监听器，下游返回值通过 next() 返回给当前包装层。策略监听器在拥有决策权时，可以不调用 next() 直接返回，从而拦住整条链。仅做标注或观察的监听器则必须委托给下游。
// 分发方：初始值就是 input，传给第一个监听器
const output = await ctx.waterfall('my-plugin/transform', input, async () => input)
// 监听方：必须调用 next()（用于实现拦截或网关逻辑），拿到下游结果后做一次加工再返回
ctx.on('my-plugin/transform', async (_input, next) => {
  const downstream = await next()
  return downstream.trim()
})
```

### 5.1.3 事件类型安全

用 TypeScript 声明合并为事件提供类型安全。

```ts
// 文件路径：my-plugin/src/events.ts
import '@deepseek-ai/cordis'

// 声明合并：注册事件名与签名
declare module '@deepseek-ai/cordis' {
  interface Events {
    'my-plugin/ready': (payload: { id: string }) => void
    'my-plugin/check': (input: string) => boolean | undefined
    'my-plugin/transform': (input: string, next: () => Promise<string>) => Promise<string>
  }
}
```

## 5.2 服务隔离

cordis.yml 支持服务隔离：同一个服务可以有多个实例，不同插件组看到不同实例。

关键词是 isolate 配置，配合 group 插件把插件分成组。

```yml
# my-plugin/cordis.yml
# 定义两个插件组 group-a 与 group-b，各自隔离一份 shell 服务
- id: group-a
  name: '@deepseek-ai/cordis-plugin-group'
  group: true
  isolate:
    shell: true              # 让本组内的 shell 服务独立实例化
  config:
    - name: '@deepseek-ai/dsh-bash-local'
      config:
        timeoutMs: 5000      # group-a 的 Bash 超时 5 秒
    - name: './src/plugin-a.ts'

- id: group-b
  name: '@deepseek-ai/cordis-plugin-group'
  group: true
  isolate:
    shell: true
  config:
    - name: '@deepseek-ai/dsh-bash-local'
      config:
        timeoutMs: 60000     # group-b 的 Bash 超时 60 秒
    - name: './src/plugin-b.ts'
```

为什么要隔离？

- 不同任务对同一能力的需求可能完全不同。
- 比如快速交互的任务希望 Bash 快速超时，而长任务希望给足时间。
- 隔离让同一份服务按组配置、按组生效，而不是全局一刀切。

## 5.3 scope 作用域

scope 是按 agent（智能体）划分的注册单位。一项贡献（工具、提示词段、变量、限制、监听器）要么是全局的，要么归属于恰好一个 scope key。

| 概念 | 含义 | 说明 |
| :--- | :--- | :--- |
| `scope` | 按 agent 划分的注册单位 | 只有两层，采用扁平结构 |
| `scope key` | scope 的不透明标识 | 一个活跃的 agent 就是其自身 scope 的 key |
| `agent.ctx` | agent 的带作用域上下文 | 注册既有 scope 可见性，生命周期也绑定该 scope |
| `shadowing` | 最具体者胜出的名称解析 | 带作用域的工具 / 片段 / 变量仅在自身 scope 内替换全局同名项 |
| `restriction` | 为单个 scope 过滤全局工具集合 | `tools.restrict` 对单个 scope 生效，多个 restriction 取交集 |
| `lineage` | 以数据形式携带的父子关系事实 | 如 `parentSession`、`delegationDepth` 等，从不影响可见性 |

带作用域的注册不会向下继承给 subagent。子树行为通过 lineage 数据表达，而不是通过 scope 结构。

## 5.4 shadowing 与 restriction

shadowing 是按 agent 定制 persona 和定制工具变体的机制。一个带作用域的工具，仅在该 scope 内替换同名的全局工具；其它 agent 仍看到全局版本。

restriction 用 tools.restrict 为单个 scope 过滤全局工具集合。被过滤掉的全局工具既不进入提示词，也拒绝执行，与不存在的工具无法区分。

---

# 6 能力可替换机制

当一项能力足够通用、需要支持可替换的提供方时（例如 Bash 执行），harness 会把能力拆成三种角色。

| 角色 | 负责什么 | 以 Bash 为例 |
| :--- | :--- | :--- |
| Service Definition 接口 + 类型 | 定义 Cordis 服务，以及请求 `Request` 和结果 `Result` 的类型 | `dsh-shell`（注册为 `ctx.shell`） |
| Service Provider 实现 | 真正实现该能力，通常针对一种运行环境 | `dsh-bash-local`（本地执行） |
| Consumer 面向模型的工具 | 把能力公开为模型可调用的工具 | `dsh-tool-bash`（bash 工具） |

Provider 继承实现 Definition，Consumer 通过 inject: ['shell'] 依赖它。因此换 Provider 时，Definition 和 Consumer 都不用改。

优势：

- 同一个 Service Definition 可以有多个提供方，通过 cordis.yml 选择。

```yml
# cordis.yml
- name: '@deepseek-ai/dsh-bash-local'
# 想换提供方时，替换上面这一行即可。
```

- 可以独立演进。
- 依赖解耦。Provider 和 Consumer 依赖 Definition。Provider 和 Consumer 互不依赖。

例如 ctx.llm 的 Definition 是 llm 包，实现是 llm-deepseek 与 llm-pi-ai，直接消费方是 agent-loop 与 compaction-basic。

再例如 ctx.fs 的 Definition 是 fs 包，实现是 fs-local、fs-sandbox 与 fs-e2b，直接消费方是 tool-fs。

---

# 7 Bundle 与 Profile

之前我们用 `--patch` 加载本地插件，现在把它们打包成可安装的组合包。

安装机制建立在两个概念之上，二者都由一份 package.json 描述。它们在 dsh 键下携带的 manifest 种类不同，回答的问题也不同。

bundle 是附带一个配置层的 npm 包。它的 manifest 声明 `dsh.bundle`，回答的是"这个包贡献什么"：一个插入或覆盖插件行的 patch 文件。

profile 是位于 `$DSH_HOME/profiles/<name>` 下、描述一份可启动组合的目录。它的 manifest 声明 `dsh.profile`，回答的是"这套配置由哪些组合包按什么顺序组成"。

bundle 是你编写并分发的东西；profile 是用户用 `dsh --profile <name>` 启动的东西。

## 7.1 概念对比

| 概念 | manifest 键 | 回答的问题 | 谁编写 / 谁使用 |
| :--- | :--- | :--- | :--- |
| Plugin 插件 | — | "我能提供什么能力？" | 插件作者编写 |
| `bundle`（组合包） | `dsh.bundle` | 这个包贡献什么（一个 patch 文件） | 插件作者编写，随包分发 |
| `profile` | `dsh.profile` | 这套配置由哪些 bundle 按什么顺序组成 | 由 dsh plugin 自动创建维护，用户启动时选用 |

创建包目录：

```md
hello-plugin/
├── package.json       # 声明 dsh.bundle
├── cordis.patch.yml   # profile 列出该 bundle 时应用的配置层
└── index.js           # patch 行引用的插件模块
```

## 7.2 Bundle 的文件结构

一个可分发的 Bundle 至少包含：

```text
dsh-hello-plugin/
├── package.json          # 声明 dsh.bundle.patch
├── cordis.patch.yml      # 声明要插入哪些插件行
└── index.js              # 插件入口，导出 apply(ctx)
```

创建 hello-plugin/package.json 声明组合包：

```json
{
  "name": "dsh-hello-plugin", 
  // 包名，Node 模块解析靠它找到已安装的代码
  "version": "0.1.0",
  "type": "module",
  // "module" 表示使用 ESM 模块格式
  "main": "index.js",
  // 入口文件
  "files": ["index.js", "cordis.patch.yml"],
  // 发布时只包含的文件清单
  "dsh": { "bundle": { "patch": "./cordis.patch.yml" } }
  // 组合包 manifest：声明贡献的 patch 文件路径
}
```

创建 hello-plugin/index.js：

```js
export const name = 'hello-plugin'  // 插件名，用于日志与诊断

export function apply() {
  console.log('[hello-plugin] plugin loaded!')  // 加载时打印一行日志
}
```

创建 hello-plugin/cordis.patch.yml：

```yml
# 这个 patch 与一直用的 --patch overlay 一样，是 patch 条目的 YAML 数组
# 区别：插件行按包名而不是相对源码路径引用，Node 模块解析才能找到已安装的代码
- insert:
    - id: hello
      name: dsh-hello-plugin
```

这里的 name 通常对应插件模块所在的包名，DSH 会通过 Node 模块解析找到它。

`dsh.bundle.patch` 也可以是有序文件列表，按顺序叠加多个层：

```json
"dsh": { "bundle": { "patch": ["./base.patch.yml", "./web.patch.yml"] } }
```

版本兼容可用 `engines.dsh` 声明（如 `"engines": { "dsh": ">=0.2.0 <0.3.0" }`）；没有 `engines.dsh` 时回退检查 peer 依赖范围。

注意：没有 dsh.bundle 声明的包仍然可以安装，但只作为普通依赖。此时 dsh plugin 会打印警告，且不激活任何层。如果一个库供插件包 import、而不是供用户启用，就使用这种包格式。

## 7.3 Profile 的文件结构

Profile 是一个目录，位于 $DSH_HOME/profiles/<name>，通常长这样：

```text
$DSH_HOME/profiles/web/
├── package.json          # 声明 dsh.profile.bundles
├── cordis.patch.yml      # 用户自定义补丁层
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
└── node_modules/         # 安装的 Bundle 实际落在这里
```

package.json 里会看到：

```json
{
  "dsh": {
    "profile": {
      "bundles": [
        "@deepseek-ai/dsh-base",
        "@deepseek-ai/dsh-web-app"
      ]
    }
  }
}
```

profile 目录包含两个关键文件：

- package.json，包含 profile 的树外插件依赖（由 pnpm 管理），加上 dsh.profile manifest 及其有序的 bundles 列表。
- cordis.patch.yml，是用户自己的 patch 层，在每个组合包层之后应用。

profile manifest 从不需要手写。`dsh plugin` 负责创建和维护它：`dsh plugin --profile <name> add <bundle>` 会自动维护它。也支持从模板初始化：

```shell
dsh --profile <name> --from-default-profile <template>
```

## 7.4 安装与配置加载顺序

接下来把组合包安装进一个 profile。

加载顺序：

| 顺序 | 层 | 说明 |
| :--- | :--- | :--- |
| 1 | `profile` 的 `dsh.profile.bundles` 列表 | 各组合包 patch 按列表顺序加载：先是 `dsh-base`，再是每个已安装组合包按其加入顺序 |
| 2 | `profile` 自己的 `cordis.patch.yml` | 用户 profile 级的 patch 层 |
| 3 | home 级的 `$DSH_HOME/cordis.patch.yml` | 各 profile 共享的机器本地偏好 |
| 4 | 每个 `--patch <path>` overlay | 按 argv 顺序依次叠加 |

后面的层权限更高，可以按插件 id 整行替换前面的层，不是深度合并。

顺序即覆盖顺序：越在后面的层，权重越高。

安装进 profile：`dsh plugin --profile <name> <args...>`

```shell
dsh plugin --profile demo add ./hello-plugin
```

首次使用会初始化 profile。@deepseek-ai/dsh-base 会成为它的第一个组合包。

生成的 profile 的 package.json 大致如下：

```json
{
  "name": "dsh-profile-demo",
  // profile 的包名
  "private": true,
  // profile 只在本机使用，不发布
  "dependencies": {
    "dsh-hello-plugin": "link:/path/to/hello-plugin"
  },
  // 树外插件依赖，由 pnpm 链接到本地 checkout
  "dsh": {
    "profile": {
      "bundles": [
        "@deepseek-ai/dsh-base",
        "dsh-hello-plugin"
      ]
      // 有序组合包列表，加载顺序就是这里的数组顺序
    }
  }
}
```

运行 DSH 时，本质是启动 `web` Profile；它会先加载 `dsh-base` Bundle，再叠加 `dsh-web-app` Bundle，最后应用 Profile 层和用户层的 patch。

## 7.5 检查生效配置与移除

`--dump-config` 会把叠加后的生效配置打印出来，用于核对每一层来自哪个组合包。

```shell
dsh --profile demo --dump-config   # 会显示一个 "# == dsh-hello-plugin" 层
dsh --profile demo
```

移除插件：

```shell
dsh plugin --profile demo remove dsh-hello-plugin   # 同时移除依赖和对应的层
```

patch 不是深度合并，而是按 id 整行替换目标行的整个 config 值。

---

# 8 插件分发

## 8.1 三种途径概览

发布到注册表不是必须的，有三种途径：npm、tarball、Git。区别在于是否分发预构建产物。

| 方式 | 用户安装命令 | 安装到的是什么 | 是否需要构建授权 |
| :--- | :--- | :--- | :--- |
| npm 发布 | `dsh plugin add your-package` | 预构建的 `lib/` 代码 | 不需要 |
| tarball 交付 | `dsh plugin add ./hello-plugin-0.1.0.tgz` | `pnpm pack` 打出的包 | 不需要 |
| Git 安装 | `dsh plugin --profile demo add github:you/hello-plugin` | 源码（不是构建产物） | 需要（pnpm ≥ 10） |

## 8.2 npm 与 tarball

在 `pnpm publish` 时构建好 lib/，用户 `dsh plugin add your-package` 安装的就是预构建代码。

```shell
# 作者侧：先构建再发布
pnpm build
pnpm publish

# 用户侧：安装的是预构建代码，无需授权
dsh plugin add your-package
```

第二种，交付 tarball。用 `pnpm pack` 打包，用户执行 `dsh plugin add ./hello-plugin-0.1.0.tgz`。

```shell
# 作者侧：打出 tgz
pnpm pack

# 用户侧：直接安装 tarball 文件
dsh plugin add ./hello-plugin-0.1.0.tgz
```

## 8.3 Git 安装

Git 安装拉取的是源码，不是构建产物。因此 TypeScript 包到手时没有 lib/ 输出，加载会失败。

作者要提供一个 prepare 脚本。pnpm 在 git 安装后运行它，从源码构建出发布入口。

它必须自包含：不能假设仅开发环境才有的上下文，例如旁边有一份 monorepo checkout。

turtle-ui 是一个可用的例子：它的 prepare 运行一份专用的 tsdown 配置，直接转译 src/，不用项目引用，也不做类型检查。

```json
{
  "name": "dsh-hello-plugin",
  "scripts": {
    "prepare": "tsdown -c tsdown.publish.ts"
  }
}
```

上面的 prepare 脚本必须自包含：直接转译 src/，不依赖旁边的 monorepo checkout。

用户要为构建授权。

pnpm ≥ 10 在得到显式允许之前，拒绝运行 git 依赖的 prepare 脚本，所以第一次 add 会失败。dsh 会指出修法：把 pnpm 打印的确切包键复制进该 profile 的 `pnpm-workspace.yaml`。

```shell
dsh plugin --profile demo add github:you/hello-plugin
```

第一次 add 会因为 prepare 未授权而失败，pnpm 会打印确切的包键。

把它复制进 profile 的 pnpm-workspace.yaml，形如下面这样。

```yaml
# $DSH_HOME/profiles/demo/pnpm-workspace.yaml
# 把 pnpm 打印的确切包键复制进来，允许它运行 prepare
allowBuilds:
  dsh-hello-plugin: true
```

然后重新执行 add。

```shell
dsh plugin --profile demo add github:you/hello-plugin
```

请如实看待这项授权：它允许该包的代码在安装时于你的机器上执行，且不在 agent 运行的任何沙箱之内。只对源码可信的包授权，并锁定 commit（github:you/hello-plugin#<sha>），让后续推送无法悄悄改变实际运行的内容。

```shell
dsh plugin --profile demo add github:you/hello-plugin#a1b2c3d   # 锁定到具体 commit
```

---

# 9 概念快速对照

| 概念 | 它是什么 | 它回答的问题 |
|---|---|---|
| **Plugin 插件** | 一段导出 `apply(ctx)` 的 TypeScript 模块 | "我能提供什么能力？" |
| **Bundle 组合包** | 附带配置层的 npm 包，通过 `dsh.bundle` 声明 patch 文件 | "这个包要插入/覆盖哪些插件行？" |
| **Profile 配置档** | `$DSH_HOME/profiles/<name>` 下的目录，描述一套可启动组合 | "这套运行环境由哪些 Bundle 按什么顺序组成？" |

Bundle 是作者写的、用来分发的。它通常是一个 npm 包，package.json 里声明 dsh.bundle.patch，指向 cordis.patch.yml，告诉 DSH 这个包要挂载哪些插件。

Profile 是用户启动的、用来组合的。它的 package.json 里声明 dsh.profile.bundles，列出要按顺序加载的 Bundle，并保存用户自己的 cordis.patch.yml。

DSH 启动时会按层叠加生成一棵插件树，生效顺序按优先级从低到高大致是：

- Profile 中声明的 Bundle，按列表顺序叠加
- Profile 自己的 cordis.patch.yml
- $DSH_HOME/cordis.patch.yml
- 启动命令里的 --patch 覆盖层
- 后一层会按 id 整行替换前一层，不是深度合并。