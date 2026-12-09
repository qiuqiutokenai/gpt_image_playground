# 上游 v0.9.11 合并记录

记录日期：2026-12-09（UTC）。

## 合并范围

- 当前分支：`main`，合并前工作区干净。
- 合并前提交：`2e7585a`。
- 上游仓库：`https://github.com/CookSleep/gpt_image_playground`。
- 合并来源：上游 `main` 最新提交 `0403d6f`，版本为 `0.9.11`。
- 合入上游 78 个提交，使用普通合并保留双方历史。

## 主要内容

- 新增基于 S3 与 WebDAV 的多设备增量云同步。
- 适配 Nano Banana 3、Google 流式预览、混合 Agent 文本模型，并收紧模型支持。
- 接入 New API 多模型路由，统一服务商配置导入与迁移。
- 支持模型组合参数规则、CLI 条件查询、Agent 会话分支，以及按真实像素展示比例和分辨率。
- 重构服务商适配器、图像参数内核、状态层与设置页，并拆分客户端 Rust 模块。
- 升级依赖以修复已知安全问题，并补充漏洞报告说明。
- 同步上游版本信息、发布说明和 Service Worker 缓存版本。

## 定制与冲突处理

- 保留球球Token 标题、图标、顶部链接、默认 API（`https://api.qiuqiutoken.net/v1`）与独立的 OpenAI 官方配置。
- 保留当前仓库的部署配置与说明，以及已移除 README 赞助推广段落、操作指南按钮和关于入口的状态。
- 保留公告与赞助弹窗不挂载的状态。
- 默认配置与导入合并逻辑已迁到 `src/providers/profileConfig.ts`、`src/store/settingsSchema.ts` 和 `src/providers/presetMerge.ts`，未改动的双配置仍视为初始状态；导入与现有配置完全相同的内容时，保留 OpenAI 官方入口。
- 上游已删除的 `src/store.ts`、`src/store.test.ts` 和 `src/lib/apiProfiles.ts` 按新模块结构移除，不再保留旧文件。

## 验证

- `npm run build`：TypeScript 编译与 Vite 生产构建通过。
- `npm test`：121 个测试文件、2511 项测试全部通过。
- `git diff --check`：通过。
- 构建保留已有的 `color-mode.js` 非 module 及部分产物超过 500 kB 提示。
- 未执行客户端打包安装或浏览器交互实测。
