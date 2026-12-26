---
title: BotCommandSystem 命令系统
description: HotCat Bot 的命令系统：支持前缀解析、中间件、权限、冷却、别名和命令作用域。
---

# BotCommandSystem

通过 `bot.command` 访问。命令系统会自动监听群聊和私聊消息。

```ts
bot.command.command('ping', async (ctx) => {
    await ctx.reply(Message.text('pong'))
})
```

默认前缀为 `#`，可通过 `BotConfig.commandPrefix` 修改：

```ts
const bot = new BotClient({
    // ...
    commandPrefix: '!',
    // 或配置多个前缀
    // commandPrefix: ['#', '/'],
})
```

也可以在运行时直接配置命令系统：

```ts
bot.command.configure({ prefix: '!', cooldownReply: true })
bot.command.setPrefix(['#', '/'])
console.log(bot.command.getPrefixes())
```

`BotConfig.commandPrefix` 只是创建时的快捷方式，最终仍由 `bot.command` 管理。

如果希望 `@bot ping` 这种不带前缀的写法也能触发命令：

```ts
const bot = new BotClient({
    // ...
    commandMention: true,
})

// 或运行时开启
bot.command.setMentionCommand(true)
```

## 方法

### configure(options)

```ts
bot.command.configure({ prefix: ['#', '/'], cooldownReply: true, mentionCommand: true })
```

运行时修改前缀、冷却提示和 @ 触发。

### setPrefix(prefix)

```ts
bot.command.setPrefix('!')
bot.command.setPrefix(['#', '/'])
```

设置命令前缀，空值回退为 `#`。

### getPrefixes()

```ts
const prefixes = bot.command.getPrefixes()
```

获取当前前缀列表。

### setCooldownReply(enabled)

```ts
bot.command.setCooldownReply(true)
```

设置冷却时是否回复提示。

### setMentionCommand(enabled)

```ts
bot.command.setMentionCommand(true)
```

设置是否允许 `@bot 命令` 不带前缀直接触发，默认关闭。

### command(names, handler, options?)

```ts
command(names: string | string[], handler: (ctx: CommandContext) => unknown, options?: CommandOptions): this
```

注册命令，`names` 第一个为主命令，其余为别名。

| 选项 | 说明 |
|---|---|
| `description` | 命令描述 |
| `permission` | `everyone` / `owner` / `admin`，默认 everyone |
| `cooldown` | 冷却时间(ms) |
| `scope` | `all` / `group` / `private` |

```ts
bot.command.command(['ban', 'b'], handler, {
    permission: 'admin',
    cooldown: 3000,
    scope: 'group',
})
```

### use(middleware)

注册全局中间件，按顺序执行。中间件不调用 `next()` 即可拦截。

```ts
bot.command.use(async (ctx, next) => {
    if (!ctx.isOwner) return
    await next()
})
```

### remove(name)

```ts
bot.command.remove('ping')
```

移除命令及其别名。

### list()

```ts
const commands = bot.command.list()
for (const cmd of commands) {
    console.log(cmd.name, cmd.permission, cmd.description)
}
```

返回已注册命令列表。

### attach()

```ts
bot.command.attach()
```

开始监听消息事件，`bot.start()` 会自动调用。

### detach()

```ts
bot.command.detach()
```

停止监听消息事件，`bot.stop()` 会自动调用。

## CommandContext

继承 [MessageContext](/api/bot-context)，额外提供：

| 属性 | 说明 |
|---|---|
| `command` | 命中的主命令名 |
| `args` | 参数数组 |
| `argText` | 参数字符串 |
| `rawText` | 原始文本 |
