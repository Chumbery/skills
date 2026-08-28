---
name: dsh-plugin-publishing
description: Develop a DeepSeek Harness (dsh) plugin and publish it to npm and the dshmarket community market. Use when writing a new plugin (bundle / client / skill / preset), packaging it, publishing to npm or GitHub, submitting it to the awesome-dsh-plugin curated list, or troubleshooting why a plugin does not show up in the dshmarket GUI. 开发、打包、发布 dsh 插件并上架 dshmarket。
---

# 开发并发布 dsh 插件到 dshmarket

## 一图流（三步）

1. **开发**：DSH 插件 = Cordis 插件（导出 `apply(ctx)` 的模块，通过 `ctx` 注册工具/服务/事件/UI）。分发单位是 **bundle 包**：`package.json` 声明 `dsh.bundle` + 随附 `cordis.patch.yml`。
2. **发布**：优先 **npm**（预构建产物）；或 **GitHub Release tarball**；或纯 **git 源码**（最不推荐：需 `prepare` 脚本 + 用户 `allowBuilds` 授权）。
3. **上架**：GitHub 仓库加 topic **`dsh-plugin`** → 到 [awesome-dsh-plugin/awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) 提 PR（`README.md` + `README.zh.md` 各加一行）→ CI 每日抓取生成 `plugins.json`，**通常一天内** dshmarket 自动收录。

**关键认知**：dshmarket 仓库只是市场应用本身，不是插件目录。市场列表来自精选列表 awesome-dsh-plugin，且**只允许安装该列表内的来源**（安全策略）。想让插件上架，去 awesome-dsh-plugin 提 PR，不要往 dsh-market 仓库提。

## 1. 开发一个 bundle 插件

```
my-plugin/
├── package.json       # 声明 dsh.bundle
├── cordis.patch.yml   # 插件行补丁层
└── index.js           # 插件入口
```

```jsonc
// package.json
{
  "name": "dsh-my-plugin",
  "version": "0.1.0",
  "type": "module",
  "main": "index.js",
  "files": ["index.js", "cordis.patch.yml"],
  "dsh": { "bundle": { "patch": "./cordis.patch.yml" } }
}
```

```yaml
# cordis.patch.yml —— 插件行按包名引用（非相对路径）
- insert:
    - id: hello
      name: dsh-my-plugin
```

```js
// index.js —— 最简插件
export const name = 'my-plugin'
export function apply(ctx) {
  // ctx.tools.register(...) 等；卸载时自动清理
}
```

- **配置**：导出 `Config` 类型 + 同名 Schemastery schema（`Schema.object(...)`，默认值写在 schema 里）；不要导出普通对象。
- **依赖服务**：`export const inject = ['tools']`（或类形式 `static inject`），框架保证依赖就绪后才 apply。
- **client 插件**（纯浏览器侧 UI/主题）：声明 `dsh.client` + `exports["./client"]`，构建为 lazy-CJS factory 的 `dsh.client` bundle；host 插件如有浏览器半侧，同样通过 `/client` 子路径导出。
- **skill/preset**：不以 bundle 分发，走 skill 目录或 agent preset（`agent.cordis.yml`）。

## 2. 本地开发与验证

```sh
# 方式 A：--patch 覆盖层快速调试
dsh web --patch ./my-plugin/cordis.yml

# 方式 B：打成 bundle 装进 profile（会追加进 dsh.profile.bundles）
dsh plugin --profile demo add ./my-plugin
dsh --profile demo --dump-config   # 先验证组合层，再启动
dsh plugin --profile demo remove dsh-my-plugin   # 卸载
```

**层顺序**（后应用的行按 id 整行覆盖，`config` 整值替换不做深合并）：profile bundles 按序 → profile 自身 `cordis.patch.yml` → `$DSH_HOME/cordis.patch.yml` → `--patch` overlays。

## 3. 发布

- **npm（推荐）**：构建出 `lib/` 后 `pnpm publish`。⚠️ `package.json` 的 `repository` 字段必须指向你的 GitHub 仓库——市场做**仓库验证**（防名字抢注），`npm` 字段只接受与仓库绑定的包。
- **GitHub Release tarball**：`pnpm pack` 产物挂到自己的 release（`https://github.com/你/仓库/releases/download/...tgz`，必须属于条目自己的仓库）。安装无需构建授权。
- **纯 git 源码**：`dsh plugin add github:you/plugin`。用户拿到的是源码，**没人跑你的 build**：作者必须提供自包含的 `prepare` 脚本；用户要按 pnpm 提示把 `allowBuilds: { <pkg>: true }` 写进 profile 的 `pnpm-workspace.yaml` 并重新 add。锁 commit（`#<sha>`）避免推送改变实际运行内容。

## 4. 上架 dshmarket

1. GitHub 仓库加 topic：**`dsh-plugin`**。
2. PR 到 [awesome-dsh-plugin/awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)：在 `README.md` 与 `README.zh.md` 对应分类下各加一行：
   ```markdown
   - [dsh-my-plugin](https://github.com/you/dsh-my-plugin) — 一句话描述
   ```
3. 等 CI（每日刷新）→ dshmarket 与 awesome-dsh-plugin.com 自动收录。市场卡片自动展示：star 数、npm 30 天下载量、分类、中英描述、一键安装（npm 包 > Release tarball > 源码下载）。

## 注意事项

- 收录 ≠ 背书：插件是第三方代码，用户只安装信任的来源。
- 纯 git 源码 + TypeScript：没有 `lib/` 输出时加载必失败；`prepare` 必须自包含（不能假设 monorepo checkout 等开发环境）。
- client-only 插件不进 bundle 层：dsh CLI 跳过它们，市场启动时 shim-mount，重启后生效；更新 client-only 插件刷新页面即生效，无需重启。
- 更新通道：发布新 npm 版本后，市场「更新」按钮逐插件检测 npm 版本 / 锁定 commit 对比。
- 本机现状：`C:\Users\Bowen\.dsh\profiles\web` 已装 dshmarket，发布后在 设置 → 插件市场 直接可见。

## 参考资源

- 官方文档镜像（本地）：`D:\codeBase\dsh-agent\dsh-kb\package\kb\site\`（`develop/basic/{index,config,publish,tool}.md`、`reference/cookbook/*`）
- 市场源码（本地）：`D:\codeBase\dsh-agent\dshmarket-pkg\package\src\`（`sources.ts` 安装目标解析、`verify.ts` 激活状态、`registry.ts` 目录加载）
- 在线：官方 deepseek-ai/deepseek-harness `docs/user/develop/`；镜像站 [Pasumao/dsh-plugin-dev-kb](https://github.com/Pasumao/dsh-plugin-dev-kb)（npm 包 `dsh-plugin-dev-kb`）
- 模板：[deepseek-harness/turtle-ui](https://github.com/deepseek-harness/turtle-ui)（官方示例，`prepare` 用独立 tsdown 转译 src）、[omdsh-dev/plugin-template](https://github.com/omdsh-dev/plugin-template)
- 健康检查：[omdsh-dev/dsh-plugin-check](https://github.com/omdsh-dev/dsh-plugin-check)（manifest 协议 / patch 格式 / 构建陷阱）
