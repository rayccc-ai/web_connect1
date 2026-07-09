# web_connect1 · WalletConnect Verify 测试桩 (Case 1 · valid)

这是 **valid** 用例的部署站点，用于复现 WalletConnect Verify 的 `verifyResult = "valid"`。

> 部署后 origin：`https://rayccc-ai.github.io/web_connect1`

## 这个站点对应哪个 tag

| 项 | 值 |
|---|---|
| 预期 verifyResult | **valid** |
| 占位 projectId（需替换） | `PUT_VALID_PROJECT_ID` |
| Dashboard allowlist 应配 | `https://rayccc-ai.github.io/web_connect1`（精确匹配） |
| 触发条件 | 请求真实 origin 命中该 projectId 的 allowlist，且未被情报源标记 |

## 开启 GitHub Pages（让站点上线）

1. 打开 https://github.com/rayccc-ai/web_connect1/settings/pages
2. **Source** 选 `Deploy from a branch`
3. **Branch** 选 `main` / `(root)` / `Save`
4. 等约 1 分钟，访问 https://rayccc-ai.github.io/web_connect1

## 替换为真实 projectId

当前站点用的是占位符 `PUT_VALID_PROJECT_ID`，连不上钱包。拿到真实 projectId 后，在源仓库重新构建并推送：

```bash
cd <源项目 wallet-connect>
VITE_PID_VALID=<你的真实projectId> VITE_GH_USER=rayccc-ai npm run build
cp -R dist/. <本仓库路径>/
git add -A && git commit -m "inject real projectId for valid case" && git push
```

## 四种 tag 的完整说明

见源仓库 README，或 Confluence《WalletConnect Verify 结果接入》(pageId=585704309)。
映射：`isScam==true → scam`，否则 `validation → valid/invalid/unknown`。
