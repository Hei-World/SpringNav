# 会话交接上下文（SpringNav）

本文件用于把一个会话里积累的**项目状态、决策、踩坑与后续入口**完整交给下一个会话或维护者。面向用户的简短说明在 [README.md](README.md)；详细功能/架构/基线/迭代流程在 [AGENTS.md](AGENTS.md)。本文件只补「会话上下文」和「怎么接着干」。

> 本仓库是公开仓库（MIT），不要在仓库里写任何 token、密钥、私人邮箱或内部地址。GitHub 凭据只在会话中临时使用，用完清理。

## 1. 用户协作偏好（必须遵守）

- **简体中文回复**，结论明确、简洁；先说结论再给证据。
- **先分析复杂度 / 精度风险 / 性能与内存副作用，摆方案讨论，再动手实现**；不要上来就改代码。
- 性能、内存、资源占用是硬约束；「用户体验必须无感」。
- 每次功能改动都要：全量回归 → 基线复测 → 版本递增 → 提交推送 → 打 tag → CI 发布 → 文档同步。
- 用户会反复要求「仔细测试两遍」「给出最后结论」；回答时要量化指标，不要只说「没问题」。
- 对外部共享状态（公开仓库、Release、Issue/PR、仓库设置）的操作，先确认授权范围；已授权的按既定流程做完，不要中途反复请示。

## 2. 项目红线（不可违背）

- 不引入 JVM、Java 语言服务（JDT LS / Red Hat Java）、tree-sitter、WASM、外部源码下载。
- 不建完整 AST；索引只存边与紧凑元数据，不存源码/语法树。
- 查询路径不读磁盘、不重新解析文件；纯内存查表，微秒级。
- 准确率优先：歧义时返回空或候选列表，不猜测跳转。
- 多根工作区中每个项目严格隔离（Maven 多模块算同一项目）。
- 测试断言不能删；新场景必须补断言。
- 版本递增时同步 `package.json` 与 `package-lock.json`（顶层 + `packages[""]`）两处 `version`。

## 3. 当前仓库状态

| 项 | 当前值 |
| --- | --- |
| 版本 | `0.3.8`（最新 Release / tag） |
| 仓库 | `Hei-World/SpringNav`，public，MIT |
| 分支 | 仅 `master`；规则集 `protect-master` 禁止删除、禁止强推；管理员 bypass |
| 协作方式 | Pull requests **关闭**；Issues + Discussions 开启；安全漏洞私密报告 |
| CI | tag `v*` → test + 6 架构构建 + 全平台 VSIX + Release；`workflow_dispatch` 全流程不出 Release；普通 push 不触发 |
| 依赖自动化 | `dependabot.yml` 已删除；不再开依赖 PR；Dependabot 漏洞告警保留 |
| 文档 | README（用户向，约 173 行）/ AGENTS.md（详细上下文）/ 本文件（会话交接）/ CONTRIBUTING / CHANGELOG / SECURITY / THIRD_PARTY_NOTICES |
| 本地状态 | `master = origin/master`，工作区干净 |

## 4. 本会话完成的工作（按版本）

| 版本 | 内容 |
| --- | --- |
| 0.3.4 | A2 上下文类型解析、A3 多层继承、A6a 注解跳转；CI 全自动发 6 架构包 |
| 0.3.5 | 修复带空格/嵌套泛型返回类型的方法未入索引；中文多字节边界与 panic 防线 |
| 0.3.6 | 接口路径搜索：无方法路径（`@PostMapping` + 类路径）、相对路径、多 verb 分行、尾斜杠归一化 |
| 0.3.7 | 路径搜索精度：常量/表达式路径不再误落类路径；注解数组按 `{}` 整体切分 |
| 0.3.8 | 多根工作区按项目隔离：FQCN、类型解析、实现类、XML、`@Qualifier`、静态导入、缓存全部按 `project_root` 过滤 |

期间还完成：README 从 498 行精简到 173 行并迁移详细内容到 AGENTS.md；MIT 协议与第三方声明；Issue 模板、行为准则、安全策略、变更日志；GitHub 仓库设置（Topics / Discussions / 安全扫描 / Actions 权限 / 分支保护）；关闭全部 Dependabot PR 并删除其分支。

## 5. 关键技术决策与踩坑

### 5.1 跳转语义

- 只有「转到 Java 定义」(`down`) 与「转到 Java 引用」(`up`) 两个方向，是同一组 k1 边的双向视图。
- `Ctrl/Cmd+Click`、`F12` → 定义；`Shift+F12`、右键第一项 → 引用；右键第二项 → 定义。
- 历史上「向下/向上逐级链」的概念已废弃，文档里不要再出现。

### 5.2 稳定性

- 中文字符串掩码必须**字节等长**；`col()` 要做 char boundary floor，否则中文会 panic 并拖死扩展宿主。
- 所有 napi 入口用 `catch_unwind`；`preflightNative` 预加载；`lastPanic` 上报。
- 大文件 >1MB 跳过并计数。

### 5.3 CI / 发布

- linux musl 不支持 `cdylib`，不能打 musl 版；`macos-13` 已退役，x64 macOS 用 arm64 runner 交叉编译。
- Release job 需要 job 级 `permissions: contents: write`（默认只读 token 会 403）。
- `package-lock.json` 必须入库：`npm ci` 依赖它。
- `vscode:prepublish` 只做 `compile`，native 由显式步骤构建，避免 CI 在没有 Rust 工具链时重编译。
- 打 tag 后 CI 自动发 Release；不要手工改 tag 或覆盖已发布 Release。

### 5.4 路径搜索

- 类级 `@RequestMapping` + 方法无路径 → 类路径本身，按每个 HTTP verb 一行。
- 相对路径 `@GetMapping("getInfo")` 要拼到类路径；尾斜杠归一化。
- `produces` / `consumes` / `params` / `name` 不是路径，只取 `value` / `path` / 位置参数。
- 常量路径（`@GetMapping(ApiPaths.USER)`）不猜测，不生成条目。
- 注解参数切分要把 `{}` 计入嵌套深度。

### 5.5 多项目隔离（0.3.8 重点）

- `by_fqcn` 为一对多；`resolve_type_files_ctx`、`find_impls`、XML、`@Qualifier`、静态导入都按引用文件 `project_root` 过滤。
- `impls_cache` / `xml_cache` 的 key 含项目，避免缓存串项目。
- X-00～X-07 断言覆盖双项目同名 FQCN / 接口 / 实现 / 调用 / XML / bean / 类型名。
- 修复前的症状：p1 的调用跳到 p2 实现、类型名跳 p2、Mapper XML 同时列两个项目。

### 5.6 GitHub 开源设置

- 仓库已 public，但刻意关闭 PR；外部贡献只走 Issue / Discussions。
- 配置仓库设置需要 Administration 权限；本会话通过 GitHub 设备码流程让用户授权后用 API 完成。
- 凭据只在会话中临时使用，**不要写进仓库或日志**；操作完清理临时 token 文件。

## 6. 验证基线与常用命令

```bash
cargo clippy --manifest-path rust/Cargo.toml --all-targets -- -D warnings
cargo test --manifest-path rust/Cargo.toml                                  # 20/20
node scripts/smoke.js                                                       # 94/94
node test/harness.js /tmp/RuoYi-Vue                                         # 32/32
npm run compile
npm run build:native
npm run package
```

RuoYi 基线：210 文件 / 190 Java / 166 XML 语句 / 1885 方法 / 4448 调用点 / 132 路径 / 147 条目 / 6451 边 / 7131 span。全量索引约 81–84 ms，查询约 1.2 µs，增量约 4.2 ms。30 次重建 RSS 约 149 MB、heap 3.4 MB；压力后 RSS 稳定在 +14.5 MB，计数器零增长。

## 7. 文档结构

- `README.md`：项目说明、架构与核心原则、三项功能使用说明（表格）、使用说明、构建打包、协议。
- `AGENTS.md`：完整功能清单 F/J/P/A/S/M/C、解析规则、配置、测试体系、基线、已知局限、目录、迭代流程、进度。
- `CONTEXT.md`（本文件）：会话交接、协作偏好、决策踩坑、后续入口。
- `CONTRIBUTING.md`：反馈渠道、开发约定、分支与发布（面向维护者）。
- `CHANGELOG.md`：版本记录；`SECURITY.md`：漏洞报告；`THIRD_PARTY_NOTICES.md`：许可证与商标。

## 8. 待办 / 可选项（用户未要求时不要主动开工）

- 实机确认 v0.3.8 在 macOS / Windows 下多工作区跳转正常。
- 上架 VS Code Marketplace / Open VSX（需 publisher 与 PAT）。
- CodeQL 默认扫描（公开仓库可免费启用）。
- 若未来恢复 PR：重新打开 `pull_request` 触发并为 master 规则加回必需检查 `test (ubuntu-latest)`。
- 若发布新版本，VSIX 内的 README 才会更新为当前文档。

## 9. 后续会话如何接手

1. 先读本文件 → [AGENTS.md](AGENTS.md) → [README.md](README.md)，确认当前版本与硬约束。
2. 用户报告新 bug：要求提供版本、平台、那行代码和错误条目；先复现（优先合成夹具，真实场景补 harness）。
3. 分析复杂度与副作用 → 与用户确认口径 → 实现 → 全量回归 + 基线复测。
4. 版本递增（含 lock 两处）→ 提交推送 → 打 tag → 等 CI → 核对 Release 含 6 个 `.node`。
5. 文档同步：README 保持简短，详细内容进 AGENTS.md，版本进 CHANGELOG，会话级上下文进本文件。

## 10. 注意事项

- 不要在本文件里写 token、密钥、私人联系方式或内部机器路径。
- 不要删除或削弱已有断言；新增场景只增不减。
- 公开仓库里任何可见操作（Release、Issue、仓库设置）都要在授权范围内进行。
