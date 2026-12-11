---
name: windows-clash-proxy-troubleshooting
description: Use when Windows 上更换 Clash、Mihomo 或 V2Ray 后 Git、Codex、PowerShell 连接失败，某个域名经代理异常缓慢，或出现 connection refused、Schannel、规则未生效、配置热加载失败等代理相关症状。
---

# Windows Clash 代理排障

## 核心原则

先区分“应用配置、监听端口/协议、内核路由、客户端 TLS、热加载”五层，只修改最先失败且能由证据确认的一层。端口号、配置路径和管道名都必须现场发现，不能沿用历史值。

## 工作流

1. 固定一个失败客户端和目标 URL，记录原始报错与时间；先做只读检查。输出 `.env`、订阅或日志时隐藏密码、Token、订阅密钥和内网信息。
2. 查清实际生效来源：
   - Git 用 `git config --show-origin --get-regexp '^(http|https)\..*proxy$'`；
   - 检查当前/用户/系统环境变量及 PowerShell profile；
   - 检查 Codex `.env` 是否含旧端口；
   - 从当前 Clash/Mihomo 实例确认 HTTP、SOCKS 或 mixed 监听，不能假定是 `7890` 或 `7897`。
3. 分层验证：端口用 `TcpClient` 或等价连接探测；显式代理请求用于判断内核是否可达；Clash Connections/日志用于确认规则、策略组和出口。
4. 只改责任层：Git 失败只改实际覆盖它的配置；新进程环境失配只改对应 `.env`/profile；单域名绕路只加最窄的内核规则。保留原文件编码、换行和无关配置，并先准备可恢复副本。
5. 对“不修改注册表”的域名分流，使用订阅自定义配置中的 `prepend` 规则，例如：

   ```yaml
   prepend:
     - DOMAIN,www.bing.com,DIRECT
     - DOMAIN,cn.bing.com,DIRECT
   ```

   根据实时连接补充必要的精确域名。不要使用 `system_proxy_bypass`：Clash Verge 会把它同步到 Windows `ProxyOverride`。
6. 修改 Clash 配置后先用当前 `verge-mihomo.exe -t -d <base> -f <config>` 校验，再发现实时 `\\.\pipe\verge-mihomo-production-*` 管道并热加载；不要复用旧管道名。终止旧连接后再判断新规则。
7. 用真实受影响客户端验收：Git 用 `git ls-remote ... HEAD`，Codex/PowerShell 用新进程，域名分流同时核对新连接的命中规则和重复请求耗时。若要求不改注册表，前后只读比较 `ProxyEnable`、`ProxyServer`、`AutoConfigURL`、`ProxyOverride`。

## 判定速查

| 现象 | 关键证据 | 处理边界 |
|---|---|---|
| 端口/协议失配 | 目标端口未监听，或 HTTP/SOCKS 类型不符 | 只修实际引用旧值的客户端 |
| 路由错误 | 请求到达内核但命中错误规则/出口 | 加最窄的 `prepend` 规则 |
| TLS 客户端差异 | 同一代理下一个客户端成功、另一个失败 | 查客户端 TLS/证书链，不关闭校验 |
| 热加载失败 | 磁盘配置已变，运行配置/规则仍旧 | 先查语法、当前配置和实时管道 |

## 重要例外

`curl.exe` 的 Schannel `SEC_E_NO_CREDENTIALS` 不能单独证明代理失效。若端口可达，必须继续用受影响客户端的真实操作验证；Git 场景以 `git ls-remote` 为准。

## 停止条件

原客户端访问恢复、内核命中预期路由、对照客户端未受影响后立即停止。一次最小修改没有产生预期证据，或需要改注册表、根证书、企业策略、整份订阅时，回滚并报告阻塞，不扩大修改。

## 常见错误

- 只测端口就宣布恢复；端口开放不代表路由和客户端成功。
- 同时统一 Git、`.env`、profile 和系统代理；这会丢失根因。
- 直接编辑订阅正文；刷新后会被覆盖。
- 使用 `prepend-rules` 代替本机 Clash Verge 自定义配置实际要求的 `prepend`。
- 为绕过 TLS 错误关闭证书校验，或在日志/命令行泄露凭据。
