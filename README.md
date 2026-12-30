# Kimi Code Plugins

一个专门收集 [Kimi Code](https://github.com/MoonshotAI/kimi-code) 插件的开源仓库。每个插件放在 `plugins/<插件 id>/` 下，可以独立安装、独立启用/禁用。

## 插件列表

| 插件 | 版本 | 说明 |
| --- | --- | --- |
| [Learning Output Style](plugins/learning-output-style/) | 1.0.0 | 交互式学习模式：在关键决策点让你自己写 5–10 行代码，并在写代码前后给出 `★ Insight` 教学说明 |

## 安装

### 直接安装某个插件

在 Kimi Code CLI 中运行 GitHub 子目录 URL：

```text
/plugins install https://github.com/nhyxb/kimi-code-plugins/tree/main/plugins/learning-output-style
```

安装完成后运行 `/reload` 或 `/new` 生效。也可以克隆本仓库后安装本地目录：

```text
/plugins install ./plugins/learning-output-style
```

### 通过自定义 marketplace 浏览

```text
/plugins marketplace https://raw.githubusercontent.com/nhyxb/kimi-code-plugins/main/marketplace.json
```

或在桌面端的插件页面添加自定义 marketplace 源。`marketplace.json` 里的条目都指向本仓库对应插件目录。

## 仓库结构

```text
.
├── marketplace.json            # 自定义 marketplace 目录
└── plugins/
    └── learning-output-style/
        ├── kimi.plugin.json    # 插件 manifest
        ├── LEARNING.md         # 插件内容
        ├── README.md           # 插件使用说明
        └── LICENSE             # 插件自身许可证与来源声明
```

新增插件时，在 `plugins/<插件 id>/` 下放置带 `kimi.plugin.json` 的完整插件目录，并在 `marketplace.json` 的 `plugins` 数组中追加一条指向该目录的 GitHub tree URL。

## 插件开发参考

- 插件文档：<https://moonshotai.github.io/kimi-code/zh/customization/plugins.html>
- 插件 manifest 支持 `skills`、`agents`、`commands`、`hooks`、`mcpServers`、`systemPrompt` / `systemPromptPath` 等能力。

## 许可证

本仓库以 [Apache License 2.0](LICENSE) 开源；各插件的许可证与来源见对应插件目录内的 `LICENSE` 和 `README.md`。
