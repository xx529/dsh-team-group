# AGENTS.md · DSH 群聊插件（@local/dsh-group-chat）

> 项目级 agent 指南。任何 agent 在本仓库动手前先读本文件；与 `docs/architecture/group-chat-architecture.md`（下称「架构」）冲突时，以架构 v1.7.6 为准，并同步修订本文件。

## 1. 项目一句话

DSH Web GUI 对话页的并列视图 **「群聊」** 插件：把 **Lead 主会话 + 全部 teammate 会话 + 全部 subagent 子会话** 聚合成一条群聊式时间线，支持 `@` 一个/多个成员的**多目标同发**（一条气泡 + 「已同时发送给 …」说明行），以及成员入群消息（M8）与任务卡消息（M9）。

- 包名：`@local/dsh-group-chat`，版本 `0.1.5`
- 视图：`conversation.view`，`id=group-chat`，`order=5`（紧邻「对话」）
- 上游文档：PRD `docs/specs/group-chat-prd.md` v0.8.1（F1–F35 / SC1–SC53）；架构 `docs/architecture/group-chat-architecture.md` v1.7.6；UX `docs/ux/group-chat-ux.md` v4.2；原型 `docs/ux/prototype.md`（Figma `team-group` P1–P13，v4.2 PNG 已重导）

## 2. 目录结构

```
dsh-team-group/
├── AGENTS.md                    # 本文件
├── .gitignore
├── plugins/dsh-group-chat/      # 插件本体（唯一可发布产物）
│   ├── package.json             # dsh.bundle.patch + dsh.client{platform,inject} + exports ./client
│   ├── cordis.patch.yml         # 插入一行 id=group-chat（Host 半空壳）
│   ├── icon.svg / README.md
│   ├── locale/{zh,en}.json      # i18n 源，键集必须完全一致（构建期校验）
│   ├── lib/client.js            # ★ 生成物（scripts/build.mjs 产出，禁止手改）
│   ├── lib/index.js             # Host 半空壳（v1 有意为空；无路由/无 Service）
│   ├── src/core/                # 纯数据内核：normalize/dedupe/timeline/protocol/fanout/mentions/filter/folding/paginate/roster/constants
│   ├── src/adapters/            # ChannelSource 实现：client-session-source / mock-source / replay-host
│   ├── src/send/                # 发送编排：targets/protocol 前缀/send-batch/delivery 四态/retry/rate-limit/mode/errors
│   ├── src/client/              # entry.js + parts/（00-boot … 90-view 按文件名序拼接；v0.8.1 含 markdown/表格/chips/成员条/轨迹侧栏组件）
│   ├── src/styles/group-chat.css# 只含布局/尺寸；颜色全部 var(--dsw-*)
│   ├── scripts/build.mjs        # 零依赖确定性拼接构建（含 build 指纹）
│   ├── scripts/verify.mjs       # 34 项打包/边界/一致性校验（CI 用）
│   └── test/{core,send,client,fixtures}/  # node --test
├── docs/
│   ├── research/                # 只读取证：api-feasibility / event-model / member-card-fields / task-card-fields / spikes-v1
│   ├── specs/                   # PRD（F1–F35 / SC1–SC53）
│   ├── ux/                      # UX 规格 + docs/ux/prototype/（P1–P13 的 2× PNG 视觉基线，01–14*.png）+ ref/
│   └── architecture/            # 架构设计 + 决策记录 + DOM 契约
├── tests/
│   ├── design/                  # test-plan.md / click-walk.md / prototype-review.md（验收设计）
│   ├── runs/                    # 每轮测试记录（*.md；perf-01.log 为性能证据，例外保留）
│   ├── interactions/            # 控件点击走查结果
│   └── artifacts/               # 截图等证据
└── .figma/                      # Figma 本地导出缓存，不入库
```

## 3. 常用命令

所有构建/测试命令在 `plugins/dsh-group-chat/` 下执行：

```bash
cd plugins/dsh-group-chat

node scripts/build.mjs           # 生成 lib/client.js（唯一入口：src/client/entry.js + parts + locale + css）
node scripts/build.mjs --check   # 校验 lib/client.js 与源文件逐字节一致（提交前必跑）
node scripts/verify.mjs          # 34 项打包/边界/契约校验；--json 可机读
npm test                         # 全部 336 条（core 192 / send 71 / client 73；显式 glob，勿用裸 node --test）
npm run test:core / test:send / test:client   # 分层跑
```

> `npm test` 的脚本已显式列出 glob；**不要**改成裸 `node --test`——Node 会把 `test/client/snapshot.mjs` 等 helper 当测试执行。当前基线：**336 pass / 0 fail**（core 192 / send 71 / client 73；验收用例 181 条，以实际输出为准）。
>
> **失败诊断默认隐藏**：发送失败 caption 默认只显示用户可读文案；诊断信息（`code`/`message`/`stage`/`build`）需 `?gc-debug=1` 或 `localStorage['group-chat:debug']='1'` 才显示；`data-send-debug` / `data-build` 属性**始终保留**（tester 可断言，不依赖开关）。

安装/升级/回滚（**由 Lead 用 danger-full-access 执行**；agent 不自行动手装）：

```bash
# 安装（本地已构建目录）
plugin_manager install_bundle target=/Users/lzx/Documents/GitHub/dsh-team-group/plugins/dsh-group-chat
# 回滚（移除插件；或临时禁用：plugin_manager set_plugin target=@local/dsh-group-chat enabled=false）
plugin_manager remove_bundle target=@local/dsh-group-chat
```

安装后验证：

1. 对话页 tab 行「对话」右侧出现「群聊」；
2. `cordis_inspect_query platform=client provider=Slots method=listSubTree {root:'conversation.view'}` 的 occupants 含 `group-chat`（需页面已鉴权）；
3. DevTools console 无 `__ModuleLoader__` / `data-plugin-css` 报错；
4. 切走再切回群聊，滚动位置保持。

> 加载新 bundle：**关闭并重开 DSH 窗口**。DSH 里 `Cmd+R` 是「重命名会话」，不是刷新页面；HMR 异常时以重开窗口为准。

## 4. 架构硬约束（摘自架构 v1.7.5，违反即返工）

1. **纯 Client 插件**：Host 半（`lib/index.js`）只为满足 bundle 入口约定而存在，v1 不注册路由、不读写会话日志、不新增 Service（v2 启用条件见架构 §3.3 / §4.7，当前不排期）。
2. **视图注册**：`conversation.view` 注册 `{id:'group-chat', order:5, label:localized thunk}`；不覆盖既有 view id（chat/trajectory/context/terminal-panel/fleet/capability）。
3. **数据通路**：客户端 `ctx.sessions.retain(sessionId,{source})` → `binding.eventSource`（`SessionEventWindow`）+ `projectionsBySession[lead].values.agentTeam`；跨会话合并排序键 `(time, sessionIdRank, seq)`；范围=Lead 全部后代，深度 ≤3、会话 ≤32（A10）。
4. **发送通路**：`sessions.binding(target).session.prompt([{type:'text',text}], mode, signal, requestId)`；默认 Lead，`@` 时 Lead + 被 @ 成员；**先 Lead 后成员串行**；`targets>1` 注入 canonical 前缀 `[群聊 · 同发] 收件人：@lead、@ux、@backend` + 固定说明行；四态 `sending/sent/partial/failed`，部分失败只重试失败目标。
5. **颜色**：只用 `--dsw-alias-*` / `--dsw-specific-*` 主题 token（`src/styles` 中允许的 `rgba(0,0,0,…)` 阴影回退除外）；禁止臆造品牌色、硬编码主题色。
6. **DOM 契约冻结**（架构 §6.5.2，不得改名）：`group-chat-feed`、`group-chat-time-divider`、`group-chat-bubble`、`group-chat-bubble-caption`、`group-chat-fold-toggle`、`group-chat-unread-pill[data-count]`、`group-chat-newmessages-hint[data-count]`、`group-chat-filter-banner[data-filter]`+`[data-action=clear-filter]`、`group-chat-readonly-banner`、`group-chat-reconnect-banner`、`group-chat-mention-popup[role=listbox]`+`[role=option][data-mention]`、`group-chat-composer`、`group-chat-send`、`group-chat-target-row[data-targets]`、`group-chat-error[data-retryable]`；消息行 `data-kind`/`data-message-id`/`data-status`；成员 `data-member-kind`/`data-parent`；入群 `data-card=member-join`+`data-creation-id`/`data-pair-order`；任务卡 `data-card=task`+`data-task-*`。**v0.8 新增**：`group-chat-target-chips`（输入框下方 chip 区）、`group-chat-member-strip` + `data-member-state=working|waiting`、`group-chat-trajectory-panel` + `data-turn-index`、`data-card-avatar`、Markdown 内容节点（strong/ul/code/pre/table）。**v0.8.1 新增**：`data-member-name`（完整名字）、`data-task-collapsed=true|false`；**`data-task-owner-avatar` 已删除**（负责人用字段行头像+名字）。**v0.1.1 新增**：`agent-trajectory-panel`（自研轮次轨迹容器；消息行头像/频道头成员头像可触发，**用户头像不可点**）。
7. **i18n**：文案全部走 `locale/{zh,en}.json`，键集必须完全一致；新增文案同时改 zh/en。
8. **构建约束**：`src/**/*.js`（`src/client/**` 除外）必须是 named export、相对 import 带 `.js`、无 `export default`/`export *`/动态 `import()`/Node API；`src/client/parts/*.part.js` 按文件名序拼接、共享作用域、不得重名。
9. **不改宿主**：不修改 DSH 安装包（asar）、不改 profile 配置；不写用户会话日志。
10. **v0.8 关键契约（F22–F30，违反即返工）**：
    - **Markdown（F22）**：只渲染安全子集（粗体/斜体/列表/行内代码/代码块+语言标签/链接），**禁止 HTML**（一律转义不执行）；解析失败降级纯文本；外链仅 http(s)/mailto。
    - **单一输入器（F24）**：群聊视图内隐藏宿主 composer、只留插件 composer；Enter 发送/Shift+Enter 换行；发送后清空且不得回填；切走恢复宿主 composer；隐藏方式异常时降级为两个输入框也不得发送两次。
    - **成员条（F26 + F33 + v1.7.3）**：每成员 24px 头像 + **完整名字** + 绿/灰状态点；**全部成员显示、禁止 `+N`**；**换行优先**（多行、头部自适应），超宽才横向滚动；**不得使用两端渐变/黑色遮罩**。
    - **inline @ chip（F25）**：仅键入 `@` 触发补全；弹层不透明；条目小字=角色描述（非状态）；chip 在输入框下方、彩色底+**白字（`--gc-on-brand:#fff`）**；提示文案只有「键入 @ 可同时发送给多人」。
    - **sent 用户气泡（v0.1.1）**：已发送的用户消息气泡**不再显示发送说明行/复制行**；多目标由正文前缀（F19）+ 输入框下方 target chips（F25）表达。
    - **轨迹侧栏（F26）**：点头像打开右侧抽屉（agent/状态/模型 + 轮次时间/最终输出摘要/工具数/状态），可 Esc/遮罩关闭，不阻塞消息流；**消息行头像与频道头成员头像均可点击打开自研 `agent-trajectory-panel`，用户头像不可点**。
    - **50 行折叠（F29）**：默认前 50 行，超过才折叠；系统/欢迎/同发说明永不折叠；行数按渲染后行数计。
    - **任务卡 v5（F23）**：与气泡明显区分（状态色竖条/任务图标/状态 pill/负责人头像+名字）；**无「复制任务 ID」**；操作者头像必须渲染（缺失首字母占位）。
    - **subagent-settled 过滤（F30/§7.2）**：父会话 `subagent-settled` 副本不得渲染为 agent/user 消息（按 id/文本去重）。
    - **scope=lead（F27）**：从任一 teammate/subagent session 打开群聊 = Lead 频道全量（沿 parentSession 回溯根）。
    - **防重复（F30）**：一次发送只 1 条用户气泡（local echo 与权威 `user/message` 按 clientBatchId/requestId 去重）；重试/连点不新增。
11. **v0.8.1 关键契约（F31–F35，违反即返工）**：
    - **空输出抑制（F31）**：agent 末段无有效文本且无卡片/附件时**不渲染空气泡**；纯工具轮次静默（状态由成员点/轨迹侧栏承担）；工具摘要行按用户裁决**不渲染**。
    - **Markdown 表格（F32）**：GFM 表格（表头/对齐/单元格）安全渲染（禁 HTML），样式含边框/斑马纹/padding；**200×20 上限**（超限截断并提示，不卡死）；非法表格语法降级纯文本；超宽横向滚动。
    - **成员条全名（F33）**：头像 + 完整名字 + 状态点；换行优先、无 mask、禁 `+N`；1280 下名字不得被两端裁切。
    - **任务卡默认折叠（F34）**：默认仅 目标/任务 ID/状态/负责人/依赖/完成时间；详情（描述/硬性要求/验收标准）默认隐藏、可展开；**展开状态按消息记忆**（会话内）；无字段不伪造（不 render「未提供」空行）。
    - **任务卡人物一致（F35）**：外层只有一个 actor 头像+名字（`data-sender`）；**任务卡外层头像统一 32px**（与消息头一致）；卡内不重复 actor 头像；「负责人」为字段行（头像+名字，可与 actor 不同）；`data-task-owner-avatar` 已删除。
    - **chip 白字（v0.8.2 视觉修复）**：inline @ chip 与 target chip 文字统一白色 `--gc-on-brand:#fff`（business-primary/tertiary 底上保证可读），不得回退深色/低对比文字。
12. **v1.7.4 关键契约（DSH 0.2.2-rc.1 适配，违反即返工）**：
    - **end-seed 语义二分**：只有 fork 种子标记 `session/end-seed`（`data.inherited === true`）可作为继承 cutoff；普通 `session/end-seed`（`data: {}`，同一会话 resume/续写边界）**不得**当 cutoff。`normalize.js`（collectSession）与 `turns.js`（aggregateTurns）两处必须一致，否则冷启动/重开会话历史整段消失。
    - **窗口延迟自愈**：`ClientSessionSource.subscribe()` 注册监听后必须主动补一次 append 通知（`_schedule('append')`），覆盖 0.2.2「activate 后完整窗口以第二个 replace 帧晚到、可能早于 UI 订阅」的时序；UI 依赖该通知按当前窗口 `sync()`。
    - **勿依赖 accept-gated echo**：0.2.2 的 `pendingSubmissions` 只含 Host 已接受的 echo、`beginSubmission` 新增 `onAccept`；发送仍走本地 echo + `clientBatchId`/`requestId` 去重，不得改用 `pendingSubmissions` 作为发送状态来源。
    - 证据：`docs/research/dsh-0.2.2-compat.md`、`tests/runs/2026-11-08-dsh-022-compat.md`、`test/core/end-seed.test.js`、`test/core/client-session-source.test.js`。

13. **v1.7.5 关键契约（DSH 0.2.2-rc.2 适配，违反即返工）**：
    - **成员目录来源**：rc2 起 `values.agentTeam` 只剩 `{enabled,tasks,failure}`（**无 members**）；成员权威目录 = `values.agentTeam.members`（rc1 兼容）∪ **`values.subagentCatalog`**（rc2）。catalog 独有条目 `kind='subagent'`、`parentSessionId=lead`，状态由 `sessions.list.byId[*].running` 补，保留「· {父名} 的子体」后缀。
    - **短名契约**：`subagent/catalog` v3 的 `name` 是父会话内唯一短名（成员条 / `@` / 发送目标）；`label` 仅作 `description`（角色小字）；历史无 `name` 退回 label，**禁止把 id 当名字**。
    - **兼容项不变**：`conversation.view`、`ISessions/binding/retain/SessionReference.ready`、`SessionEventWindow`、`prompt()`、`session/end-seed` 语义、locale `register`、`window.__ModuleLoader__` 协议、主题 token；`loadOlder` 新增可选 `{deferConsumption}` + `consumeOlder()`，插件无参调用兼容。
    - 证据：`docs/research/dsh-0.2.2-rc2-compat.md`、`tests/runs/2026-11-13-dsh-022rc2-compat.md`、`test/core/rc2-subagent-catalog.test.js`、`test/client/locale.test.mjs`。

14. **v1.7.6 关键契约（DSH 0.3.0-rc3 适配，违反即返工）**：
    - **版本门禁**：`engines.dsh` 必须覆盖 0.3 线且保留 0.2 下界，当前为 `>=0.2.0-rc.2 <0.4.0`（rc3 的 `evaluatePluginCompatibility` 使用 `semver.satisfies(..., {includePrerelease:true})`，且声明了 `engines.dsh` 时忽略 DSH peer 范围）。
    - **兼容声明**：`dsh.compatibility.dshReleases` 保留历史版本并包含 `0.3.0-rc.3: compatible`；`peerDependencies.react` 为 `^18.3.1 || ^19.3.1`（0.2.x 宿主 React 18.3 / 0.3.0-rc3 宿主 React 19.3，插件只用两版通用 hooks，无 ReactDOM/移除 API）。
    - **布局兜底**：DSH 0.3.0-rc3 的 list slot 新增 `[data-slot-item]` 行根；`gcFitHostLayout()` 的祖先链补齐兜底必须保留（实机已确认其覆盖 `[data-slot-item]`，根容器满高、composer 在视口内）。
    - **不改代码**：本轮仅元数据与版本号适配，未改 `src/**` 行为；`lib/client.js` 仅重建版本指纹（`0.1.4+c59927edca90`）。
    - 证据：`docs/research/dsh-0.3.0-rc3-compat.md`、`tests/runs/2026-12-19-dsh-030rc3-compat.md`、统一隔离验证报告（2026-12-19，task_mxugp2okc95c96，8/8 PASS）。

15. **DSH 0.3.0-rc.5 兼容声明（2026-12-26，v0.1.5，违反即返工）**：
    - **版本门禁**：`engines.dsh` 为 `>=0.2.0-rc.2 <0.4.0 || >=0.3.0-rc.5 <0.4.0`（保留 0.2 下界与 `<0.4.0` 上界；原范围在 `includePrerelease: true` 下已覆盖 rc.5，显式补段让默认 semver 也认可 rc.5）。
    - **兼容声明**：`dsh.compatibility.dshReleases` 增 `0.3.0-rc.5: compatible`；`peerDependencies.react` 保持 `^18.3.1 || ^19.3.1`。
    - **不改代码**：仅元数据与版本号适配，未改 `src/**` 行为；`lib/client.js` 仅重建版本指纹（`0.1.5+c59927edca90`）。
    - 证据：`docs/research/dsh-0.3.0-rc5-compat.md`、`tests/runs/2026-12-26-dsh-030rc5-compat.md`。

## 5. 开发/变更流程

1. **先文档后代码**：需求 → `docs/specs/group-chat-prd.md`（F/SC 编号只增不改）；架构/UX 变更 → `docs/architecture`、`docs/ux`；调研结论进 `docs/research`。
2. **契约先行**：改数据/发送/UI 契约时，先更新架构决策记录与 DOM 契约表；测试计划（`tests/design`）同步。
3. **实现**：改 `src/**`，**不要手改 `lib/client.js`**（生成物）；改完必须：
   ```bash
   node scripts/build.mjs && node scripts/verify.mjs && npm test
   ```
4. **locale**：zh/en 同步改，构建会校验键集一致性。
5. **提交前**：`node scripts/build.mjs --check` 必须 fresh；verify 34/34；npm test（336）全绿；有视觉变更时按 §6 更新证据。
6. **原型门禁**：用户确认 Figma 原型（P1–P13）后才进入实现；原型未确认不得改 UI 源码。

## 6. 质量门与证据

| 门 | 要求 | 证据位置 |
| --- | --- | --- |
| 构建 | `build --check` fresh；`lib/client.js` 由源码确定性生成 | 命令输出 |
| 打包校验 | `node scripts/verify.mjs` **34/34 PASS**（含 locale 键集一致、边界、无 Host 业务、无绝对路径、无 Node 内建） | 命令输出 |
| 单测 | `npm test` **336 pass / 0 fail**（core 192 / send 71 / client 73） | 命令输出 |
| 验收用例 | `tests/design/test-plan.md` **181 条**；v0.8.1 真机验收：表格/成员条 1280/任务卡人物/展开态 **PASS（视觉）**，**仍缺 2 项交互截图**（任务卡「收起」、SC47 最终版回归——窗口 split/坐标漂移未取，由组件测试覆盖） | `tests/runs/2026-10-29-task-101.md`、`tests/artifacts/v42-*` |
| 性能 | 1000 事件归一化 ≤50ms（本机 M1 中位数 ~1.5ms）；首屏 200 条 ≤250ms | `tests/runs/perf-01.log` |
| DSH 适配 | DSH 版本升级后：两版内置包 asar 契约对比 + 隔离 profile 真机复验（tab/成员条/历史/任务卡/轨迹）；空 feed 或契约变化必须留证据 | `docs/research/dsh-0.2.2-compat.md`、`tests/runs/2026-11-08-dsh-022-compat.md`、`tests/artifacts/dsh022-*`；**rc2**：`docs/research/dsh-0.2.2-rc2-compat.md`、`tests/runs/2026-11-13-dsh-022rc2-compat.md`、`tests/artifacts/dsh022rc2-*`；**0.3.0-rc3**：`docs/research/dsh-0.3.0-rc3-compat.md`、`tests/runs/2026-12-19-dsh-030rc3-compat.md`（隔离 profile 实机 PASS，2026-12-19） |
| 真机走查 | tester 按 `tests/design/click-walk.md` 在 DSH Desktop 真实点击；不得以静态代码阅读代替 | `tests/runs/*.md`、`tests/interactions/click-walk-results.md` |
| 视觉/原型 | 对比 `docs/ux/prototype/*.png`（2× 基线，1440×900）；结构/尺寸/令牌核对 | `tests/artifacts/`、`tests/runs/*.md` |
| 裁定 | tester 给二值 PASS/FAIL，不接受「有条件通过」；HIGH/CRITICAL 即 FAIL | `tests/runs/` 最新记录 |

**冷启动（v0.8.3 修复）**：进入群聊必须先 `await retain.ready` 再判定；加载期间显示骨架，**10s 宽限后才允许判空态**（避免冷会话/慢磁盘误判「无团队」）。

已知覆盖缺口（task-101 记录，勿当作已覆盖）：**M2** 折叠高度为近似值（50 行与视口高度/代码块换行口径未逐像素核对）；**M5** 轨迹侧栏无分页、无 focus trap（键盘焦点未限制在抽屉内）；**多目标同发未真机直发**（单测覆盖）；**视觉像素 diff NA**（1280×720/窗口状态 vs 1440×900@2× 基线，仅结构/视觉截图对照）。另：**2 项交互截图因窗口 split 状态未取**（任务卡「收起」、SC47 最终版回归），由组件测试覆盖；纯键盘全流程未执行、虚拟化未启用（首屏 200 + 内存 2000 + 120ms 批量）。

## 7. 交付状态与版本（以 verify 输出为准）

| 项 | 当前值 |
| --- | --- |
| 插件版本 | `0.1.5` |
| 最近验证 bundle | `sha256=243174aefe8b29f0fb66b6a83d8a69ffa84bd8afaa42bb54342f686f1599c4fd`（612,017 B，DSH 0.3.0-rc.5 兼容声明包；改动源码后会变，以 `node scripts/verify.mjs` 输出为准） |
| build 指纹 | `0.1.5+c59927edca90`（失败 caption 与 `data-build` 会显示实际加载版本；重跑构建后以 `lib/client.js` 内 `data-build` 为准） |
| PRD | **v0.8.1**（F1–F35 / SC1–SC53；18 条反馈 + 5 条线上问题映射见 §1.6） |
| 架构 | **v1.7.6**（含 DOM 契约、决策记录 v1.1–v1.7.6、成员条换行优先/全显修订、DSH 0.2.2 end-seed/窗口延迟适配、DSH 0.2.2-rc.2 成员目录 subagentCatalog 适配、DSH 0.3.0-rc3 元数据适配与隔离验证） |
| UX | **v4.2**；原型 Figma `team-group` **P1–P13**（v4.2 PNG 已重导；含 13-task-cards / 14-agent-trajectory） |
| 已安装验证 | desktop profile 已装 `0.1.5`（sha256 `243174ae…`）；DSH 0.3.0-rc.5 实读 `include:group-chat` active、client `conversation.view` 的 `group-chat` occupant active；**0.1.4 曾在 DSH 0.3.0-rc3 隔离 profile 实机验证 PASS（2026-12-19：群聊页签、React 19 + `[data-slot-item]` 包裹层满高、composer 在视口内、无错误）**；此前桌面验证：verify 34/34、**336 tests**、181 验收用例，视觉修复 + 冷启动修复 PASS，**DSH 0.2.2-rc.2 适配 PASS（真机隔离 profile，历史/成员条/任务卡/输入器）**；rc1 的 end-seed/窗口延迟修复继续有效；**v0.1.1：sent 气泡说明/复制行移除、头像可点开自研轨迹** |

## 8. 安全与边界

- **不入库**：`.figma/`（本地导出缓存）、`node_modules/`、`.DS_Store`、日志（`tests/runs/*.log` 作为测试证据例外保留，见 `.gitignore`）。
- **不写密钥**：不把 token、API key、cookie、profile 凭据写入仓库或文档；截图与日志提交前脱敏。
- **不碰用户会话**：不修改用户其它会话数据；真机测试只用 `e2e-*` 专用会话或只读查看；不得代用户发消息到其真实会话。
- **安装权限**：`plugin_manager install_bundle/remove_bundle` 需 danger-full-access，由 Lead 执行；agent 不自行安装/卸载/改 profile 配置。
- **不改宿主**：不修改 `/Applications/DeepSeek Harness.app`（asar）与 DSH 内置包。
- **写作用域**：涉及文档/代码/测试的 agent 只写各自任务 writeScopes；跨域改动先找 Lead 协调。

## 9. 文档地图（改前先查）

| 需求 | 文档 |
| --- | --- |
| 产品需求与验收（F/SC） | `docs/specs/group-chat-prd.md` |
| 技术架构、数据/发送/UI 契约、DOM 契约 | `docs/architecture/group-chat-architecture.md` |
| 视觉/交互/文案/令牌 | `docs/ux/group-chat-ux.md` + `docs/ux/prototype.md` + `docs/ux/prototype/*.png` |
| 事件/接口/字段取证 | `docs/research/*.md`（api-feasibility、event-model、member-card-fields、task-card-fields、spikes-v1、**dsh-0.2.2-compat**、**dsh-0.2.2-rc2-compat**、**dsh-0.3.0-rc3-compat**） |
| 测试设计与走查 | `tests/design/test-plan.md`、`click-walk.md`、`prototype-review.md` |
| 测试记录 | `tests/runs/*.md`（v0.8.1 验收 `2026-10-29-task-101.md`；v0.8 基线 `2026-10-29-task-89.md`）、`tests/interactions/*.md`、`tests/artifacts/` |
