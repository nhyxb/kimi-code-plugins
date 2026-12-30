# Learning Output Style

交互式学习模式插件：模型不再一口气写完所有代码，而是在有真实取舍的决策点留出 5–10 行有意义的代码由你来写，并在写代码前后给出针对当前代码库的 `★ Insight` 教学说明。

移植自 Anthropic 官方 marketplace 插件 [`learning-output-style`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/learning-output-style)（Apache-2.0）。原插件通过 `SessionStart` hook 注入 `additionalContext`；这里改为 Kimi Code 插件原生的 `systemPromptPath` 注入，纯文本、跨平台、无需执行脚本，信任级别为 `sandbox`。

## 安装

在 Kimi Code CLI 中运行：

```text
/plugins install ./plugins/learning-output-style
```

也可以从 GitHub 子目录安装：

```text
/plugins install https://github.com/nhyxb/kimi-code-plugins/tree/main/plugins/learning-output-style
```

安装后运行 `/reload` 或 `/new` 生效。插件启用期间，每次构建提示词时都会把 [LEARNING.md](./LEARNING.md) 的指令以 `<system-reminder>` 下发给 main agent，作用范围是所有会话。

## 开关

```text
/plugins disable learning-output-style   # 关闭学习模式
/plugins enable learning-output-style    # 重新开启
/reload                                  # 让变更在下一轮前生效
```

也可以用 `/plugins info learning-output-style` 查看详情与 diagnostics。

## 文件

- `kimi.plugin.json` — 插件 manifest，声明 `systemPromptPath` 与展示信息
- `LEARNING.md` — 注入模型的学习模式指令
- `LICENSE` — Apache License 2.0（与原插件一致）
