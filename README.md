# 深渊工具 · 用户反馈（Abyss-Feedback）

深渊工具 App 内「**设置 → 反馈**」的落点：登录 GitHub 的用户提交反馈时，App 自动在本仓开 Issue，
正文带固定标记 `<!-- abyss-feedback:v1 -->`、环境信息，以及**自动整理并脱敏**的最近诊断日志与最近一次崩溃。

## 防刷 / 防恶意

| 层 | 机制 |
| --- | --- |
| App 本地 | 需 GitHub 登录；60s 冷却；24h 同文哈希去重；标题 ≤ 80 / 描述 ≤ 3000 字 |
| App 服务端侧 | 提交前统计同一作者 24h 内 Issue 数，≥ 10 直接拒绝 |
| 本仓 Actions | `triage.yml`：缺标记 / 缺环境 → 自动关闭；同一作者同标题已有开放 Issue → 自动关闭为重复 |

## Issue 结构

```
<!-- abyss-feedback:v1 -->
## 问题反馈 / 功能建议
<用户描述>
## 环境
- 应用版本：x.y.z
- 设备：…（Android … / API …）
- 类型：bug | enhancement
## 诊断日志（自动整理 · 最近 N 条）
## 最近一次崩溃（自动附带）   ← 仅在存在时
```

标签：`user-feedback`、`bug` / `enhancement`、`app:<版本>`。
