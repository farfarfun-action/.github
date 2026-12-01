<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="https://farfarfun.com/brand/png/lockup-on-dark/action-256.png">
    <img src="https://farfarfun.com/brand/png/lockup/action-256.png"
         height="80" alt="farfarfun-action">
  </picture>
</p>

## ⚙️ farfarfun-action

[farfarfun](https://github.com/farfarfun) 的 **GitHub Actions 与开发者工具链**子组织，沉淀跨组织复用的 CI/CD Action 与打包工具，避免各仓库重复维护脚本。

---

## 📦 仓库总览

| 仓库 | 类型 | 说明 |
|------|------|------|
| [mirror-repo](https://github.com/farfarfun-action/mirror-repo) | GitHub Action | 在 GitHub、Gitee、GitLab 与 GitCode 之间并行镜像仓库，支持增量跳过与状态文件持久化 |
| [sync-forks](https://github.com/farfarfun-action/sync-forks) | GitHub Action | 调用 `merge-upstream` API 将组织内匹配规则的 fork 仓库批量同步至上游最新状态 |
| [utools-devtools](https://github.com/farfarfun-action/utools-devtools) | CLI & Action | 独立的 uTools `.upxs` 开发工具：打包、解包、检查与校验，支持 Linux / Windows / macOS |
| [.github](https://github.com/farfarfun-action/.github) | 组织配置 | 本组织主页（`profile/README.md`）与公共配置 |

---

## 🚀 使用示例

### 在 Workflow 中引用 Action

```yaml
# 批量同步组织内名称含 `--` 的 fork 仓库
- uses: farfarfun-action/sync-forks@v1
  with:
    github-token: ${{ secrets.ACTION_GITHUB_TOKEN }}

# 将 GitHub 组织仓库镜像同步至 Gitee
- uses: farfarfun-action/mirror-repo@v1
  with:
    src: github/farfarfun
    dst: gitee/farfarfun
    src_token: ${{ secrets.ACTION_GITHUB_TOKEN }}
    dst_key: ${{ secrets.GITEE_RSA_PRIVATE_KEY }}
    dst_token: ${{ secrets.GITEE_TOKEN }}
```

### uTools 打包工具链

`utools-devtools` 同时提供 CLI 与可复用 GitHub Action，供 [`farfarfun-utools`](https://github.com/farfarfun-utools) 下各插件仓库统一打包与校验 `.upxs` 制品，具体用法见 [utools-devtools README](https://github.com/farfarfun-action/utools-devtools)。

---

## 🗂️ 其他 farfarfun 组织

farfarfun 的新项目默认在主组织孵化，当某一方向的仓库数量与功能完整度达到一定规模后，即毕业并独立为子组织；规划阶段已确定为独立产品线或基础设施的，则直接建立子组织。

| 组织 | 产物 |
|------|------|
| <img src="https://farfarfun.com/brand/png/icon/farfarfun-64.png" alt="" width="24"> [farfarfun](https://github.com/farfarfun) | 主组织：通用 Python / Rust 工具链、`packages` 统一包源与新项目孵化 |
| <img src="https://farfarfun.com/brand/png/icon/drive-64.png" alt="" width="24"> [farfarfun-drive](https://github.com/farfarfun-drive) | 网盘与云存储：`fundrive` 统一接口框架、5 个独立网盘驱动与蓝奏云客户端 |
| <img src="https://farfarfun.com/brand/png/icon/funread-64.png" alt="" width="24"> [farfarfun-read](https://github.com/farfarfun-read) | 阅读与书源：FunRead（趣读）Android 原生阅读器、自托管全栈阅读服务与书源快照 |
| <img src="https://farfarfun.com/brand/png/icon/utools-64.png" alt="" width="24"> [farfarfun-utools](https://github.com/farfarfun-utools) | uTools 插件与启动器：15 款本地优先插件、Orbit 桌面启动器与 FunMobile 伴侣应用 |
| <img src="https://farfarfun.com/brand/png/icon/skill-64.png" alt="" width="24"> [farfarfun-skill](https://github.com/farfarfun-skill) | 自研 AI Agent Skill 源头：项目治理、服务工程与多语言开发规范 |
| <img src="https://farfarfun.com/brand/png/icon/skills-64.png" alt="" width="24"> [farfarfun-skills](https://github.com/farfarfun-skills) | Skill 聚合镜像：社区热门 Skill 与自研 Skill，每小时同步上游并镜像至 Gitee |
| <img src="https://farfarfun.com/brand/png/icon/game-64.png" alt="" width="24"> [farfarfun-game](https://github.com/farfarfun-game) | 游戏产品线：FunGame 多端客户端封装壳（iOS / Android / macOS / Linux） |

## 📞 联系

- 🌐 **官网**：[farfarfun.com](https://farfarfun.com)
- 📧 **Email**：farfarfun@qq.com
- 🐙 **GitHub**：[@farfarfun](https://github.com/farfarfun)
