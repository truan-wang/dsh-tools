# dsh-tools

把[工具集](https://tools.k6-12.com) MCP 服务接入 DeepSeek Harness（DSH）。

这是一个配置型 DSH bundle，不包含 tools 后端代码；安装后通过 `mcp-remote`
连接远程 Streamable HTTP MCP 服务，并在首次使用时完成 OAuth 授权。

## 安装

推荐通过 DSH 插件索引安装。把下面的索引地址添加为索引源：

```text
https://truan-wang.github.io/dsh-tools/index.json
```

也可以直接从 Git 安装（建议锁定 commit）：

```bash
dsh plugin --profile web add github:truan-wang/dsh-tools
```

重启 DSH。首次连接会打开浏览器完成工具集的 OAuth 授权；授权完成后，
模型可以通过 `mcp__tools__load_tools` 按需加载工具，工具名形如
`mcp__tools__<tool>`。

## 要求

- DSH `>=0.2.2-rc.5 <0.3.0`
- 本机可执行 `npx`（Node.js 18+）
- 能访问 `https://tools.k6-12.com/mcp`

## 卸载

```bash
dsh plugin --profile web remove @truan-wang/dsh-tools
```

## 说明

- 远程地址固定为 `https://tools.k6-12.com/mcp`。
- OAuth 令牌由 `mcp-remote` 保存在本机，不写入本仓库或 DSH 配置。
- 本包只负责连接与工具发现；工具集本身的计费、权限与数据仍由
  `tools.k6-12.com` 管理。
