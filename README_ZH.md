# Instagram 收藏下载

简体中文 | [English](README.md)

将 Instagram 收藏转化为下载任务流——[Vault Flow](https://github.com/TanMusong/vault-flow) 的 Instagram 数据源 Provider。

## 这是什么

按配置的间隔拉取 Instagram 收藏（Saved）列表，把每条帖子的图片/视频描述为下载请求交给 Vault Flow 核心程序下载归档，下载成功的条目自动取消收藏。文件名以 shortcode 生成。

核心程序负责传输、并发、重试、下载记录与预览；本包只负责采集与描述。

## 安装

- **Web UI（推荐）**：Vault Flow「数据源」页面找到「Instagram 收藏下载」，点击安装/更新。
- **手动**：从 [Releases](https://github.com/TanMusong/vault-flow-provider-instagram-saved/releases) 下载 `provider.zip`，在数据源页面导入。

## 登录与配置

| 配置项 | 说明 |
|--------|------|
| Cookie | 粘贴 instagram.com 网页版 Cookie |
| 任务名称 | 用于下载目录的 `{task}` 变量 |
| 下载路径模板 | 相对下载目录的存放路径，变量：`{type}/{task}/{author}/{author_id}` |
| 代理 | 可选；支持 SOCKS5 / HTTP |

登录状态保存在任务的浏览器上下文（`BrowserContext`）中，不写入配置。登录失效时任务会标记为「登录失效」并暂停调度，重新登录后恢复。

## 开发

```bash
npm ci
npm run build
```

实现 `@vault-flow/provider-api` 的 `VaultProvider` 接口；API 参考见
[vault-flow-provider-api](https://github.com/TanMusong/vault-flow-provider-api)。

## 许可证

MIT
