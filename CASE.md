# web_connect1 · Case 1 · valid

| 项 | 值 |
|---|---|
| 预期 verifyResult | **valid** |
| WalletConnect projectId | （在 Vercel 环境变量 `VITE_PID_VALID` 配真实值） |
| Dashboard allowlist 应配 | 当前部署域名（Vercel 自动 HTTPS 域名，精确匹配） |

## Vercel 环境变量（仅这一个）

```
VITE_PID_VALID = <你的 valid 用例 projectId>
```

> 其余 VITE_PID_* 不要配（留空即可），本仓库只演示 valid。
