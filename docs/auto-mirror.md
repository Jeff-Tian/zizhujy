# 自动镜像改造计划：镜像端待办

> 这份文档只描述**镜像仓库 `zizhujy.js.org` 这边**需要做的改动，
> 配套源仓库 `zizhujy` 的 `docs/auto-mirror.md` 一并阅读。
> 完整背景、触发时机、GitHub App 设计：见源仓库那份文档。

## 当前状态

| 项 | 当前 | 改造后 |
|---|---|---|
| 触发方式 | 每周日 03:17 UTC cron | fly.io 部署后 `repository_dispatch` |
| `schedule` 块 | 存在 | **删除** |
| `repository_dispatch` | 不存在 | 新增 `types: [fly-deploy-complete]` |
| `workflow_dispatch` | 存在 | 保留（手动重镜像） |
| `concurrency: group: pages` | 存在 | 保留（避免并发部署互踩） |
| wget + deploy Pages 主体 | 存在 | **不动** |

## 改动清单

### 1. 改 `.github/workflows/mirror.yml`

```diff
 on:
-  schedule:
-    # Weekly: every Sunday at 03:17 UTC (avoids the :00 thundering herd)
-    - cron: '17 3 * * 0'
+  repository_dispatch:
+    types: [fly-deploy-complete]
   workflow_dispatch: # Manual trigger for ad-hoc re-mirrors
```

其余（permissions、concurrency、所有 step、wget 参数）**一字不动**。

### 2. 改 `README.md`

把 "mirrored weekly" 改为：

> The actual site is mirrored on every fly.io deployment via a `repository_dispatch` event of type `fly-deploy-complete`. Trigger it manually from the Actions tab when you need an out-of-band refresh.

## 关键文件

| 文件 | 操作 |
|---|---|
| `/Users/cnjeftia/repos/zizhujy.js.org/.github/workflows/mirror.yml` | 改 trigger：删 cron、加 `repository_dispatch.types` |
| `/Users/cnjeftia/repos/zizhujy.js.org/README.md` | 改一句描述 |
| `/Users/cnjeftia/repos/zizhujy.js.org/.github/workflows/mirror.yml` 其余 step | **不动** |
| `/Users/cnjeftia/repos/zizhujy.js.org/CNAME`（`public/CNAME` 步骤） | **不动** |

## 前置条件

镜像仓库这边的改动**可以独立完成**——不依赖源仓库的应用代码改造，但必须在源仓库的 `Fly CD` workflow 成功通过 `repository_dispatch` API 触达镜像仓库之后，镜像仓库的 workflow 才会真正跑起来。所以建议按以下顺序：

1. **先在镜像仓库**做这份改动（trigger + README）。
2. **再在源仓库**做应用代码改动 + fly.io secrets。
3. **最后做联调**：手动跑一次 `Fly CD`，观察镜像仓库 Actions 出现新 run。

反过来也行（先源后镜像），但中间那段"应用已发 dispatch，但镜像端还没注册 event_type"的时间窗口里 dispatch 会被静默丢弃。所以推荐先镜像后源。

## 验证步骤

实施完成后：

1. **YAML 校验**：
   ```bash
   cd /Users/cnjeftia/repos/zizhujy.js.org
   # 用 gh / yamllint 校验 .github/workflows/mirror.yml
   npx --yes yaml .github/workflows/mirror.yml > /dev/null && echo OK
   ```
2. **触发类型可见**：在镜像仓库的 `.github/workflows/mirror.yml` 文件改完后，PR 合并后 GitHub 会自动识别 `fly-deploy-complete` event_type。
3. **手动触发仍可用**：
   ```bash
   gh workflow run mirror.yml -R Jeff-Tian/zizhujy.js.org
   ```
4. **联调（需源仓库已改造）**：触发源仓库 `Fly CD` workflow，等 fly.io 应用启动 1–2 分钟，去镜像仓库 Actions 看 `Mirror zizhujy.fly.dev → GitHub Pages` 是不是跑了一次。

## 已知权衡

- **依赖源仓库**：没有触发事件时，镜像不会自动跑。这是预期行为。
- **应急入口**：保留 `workflow_dispatch`，遇到 webhook 丢了或紧急重镜像时手动跑。
- **没有兜底 cron**：按用户决策"彻底去掉"。如果飞 IO 全部挂掉或 webhook 链路断掉，要等人工发现再手动触发。