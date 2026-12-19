# DSH 0.3.0-rc.3 适配取证与验证记录

- 任务：将 `@local/dsh-group-chat` 适配到 DSH 升级目标 **0.3.0-rc.3**，只改必要的版本/兼容元数据。
- 日期：2026-12-19
- 环境：DSH `0.3.0-rc.3`（临时 Node `v24.22.3`；隔离 `DSH_HOME` + 临时 profile）；未触碰当前 desktop profile、现有 DSH 安装或 `~/.dsh`。
- 结论：本插件是纯 Client 插件，静态核对未发现除 `engines`/兼容声明外必须改代码的兼容问题；元数据适配后**已在 DSH 0.3.0-rc3 隔离 profile 实机验证通过（2026-12-19）**。

## 1. 兼容性门禁（Fact）

- 依据 DSH 0.3.0-rc.3 `@deepseek-ai/dsh-app-boot` 的 `plugin-compatibility.ts`：`evaluatePluginCompatibility` 优先读 `engines.dsh`，匹配用 `semver.satisfies(runtime, range, { includePrerelease: true })`；声明了 `engines.dsh` 时忽略 `peerDependencies` 中的 DSH 范围。
- 用 rc3 实际函数源码对改后的 `plugins/dsh-group-chat/package.json`、`runtimeVersion = 0.3.0-rc.3` 复算：`issue = null`、`compatible = true`。
- 范围匹配复算（`includePrerelease: true`）：
  - 通过：`0.2.0-rc.2`、`0.2.1-rc.2`、`0.2.2-rc.1`、`0.2.2-rc.2`、`0.3.0-rc.1`、`0.3.0-rc.3`、`0.3.0`、`0.3.1`
  - 拒绝：`0.4.0` 正式版（注：`<0.4.0` 在该匹配语义下仍接受 `0.4.0-rc.x` 预发布，属已知边界）
- 统一隔离验证第 2 轮（task_mxugp2okc95c96）复核：`@local/dsh-group-chat 0.1.4` 的 `installed-hash-check` 为 `same: true`，安装无版本豁免（profile 无 `compatibility.json`）。

## 2. 接口静态核对（Fact / Inference）

| 契约面 | 结论 | 证据 |
| --- | --- | --- |
| `conversation.view` slot | 兼容 | rc3 `dsh-client-ui-conversation` 仍声明为 list slot（`apply.ts`、`contract/slots.ts`），插件注册 `{name,id:'group-chat',order:5,label}` 可用 |
| `sessions.retain` / `SessionEventWindow` / `prompt()` | 兼容 | 插件不依赖官方 Conversation 组装；报告与评估均未发现已移除 API 被无保护调用 |
| `subagentCatalog` / `subagent/catalog` v3 | 兼容 | rc3 仍存在 `subagentCatalog` 投影；0.2.2-rc.2 的成员目录适配继续有效 |
| `window.__ModuleLoader__.load` | 兼容 | rc3 `dsh-client-modules` 仍消费该协议；`lib/client.js` 无需改格式 |
| locale `register` / 主题 token | 兼容 | 与 0.2.2 适配结论一致，rc3 未移除插件使用的契约 |
| React 19 客户端运行时 | 兼容（实机复核） | 客户端改为 React 19.3；插件只用 `createElement`/`Fragment`/`useRef`/`useSyncExternalStore`/`useEffect`/`useMemo`，无 `ReactDOM.render`/`findDOMNode`/字符串 ref 等移除 API；`peerDependencies.react` 放宽为 `^18.3.1 || ^19.3.1` |
| `[data-slot-item]` 列表行根包裹层 | 兼容（实机复核） | rc3 为 list slot 增加行根；CSS 直接子选择器可能失配，但既有 `gcFitHostLayout()` JS 兜底沿祖先链补齐，实机已生效 |

## 3. 适配改动

- `plugins/dsh-group-chat/package.json`
  - `version`: `0.1.0` → `0.1.4`
  - `engines.dsh`: `>=0.2.0-rc.2 || >=0.2.1-rc.2` → `>=0.2.0-rc.2 <0.4.0`（保留原有效下界；原第二段为第一段真子集）
  - `dsh.compatibility.dshReleases` 增 `0.3.0-rc.3: compatible`
  - `peerDependencies.react`: `^18.3.1` → `^18.3.1 || ^19.3.1`
- `plugins/dsh-group-chat/lib/client.js`：由 `node scripts/build.mjs` 重建，仅内嵌构建版本从 `0.1.0+c59927edca90` 变为 `0.1.4+c59927edca90`；sha256 `f12e23b06d5d73151641279c183c5996fe5ea7f0277e7926734b295e01f3b66c`（612,017 B）。
- 无源码/行为改动。

## 4. 隔离 profile 实机验证（2026-12-19，Fact）

来源：`/Users/lzx/Documents/research/2026-12-19-DSH-0.3.0-rc3-8插件隔离验证/report.md` 第 2.8 / 7.1 / 7.4 节（统一隔离验证第 2 轮）。

- 隔离环境：临时 Node `v24.22.3` + 临时 DSH `0.3.0-rc.3` + 临时 `DSH_HOME`/`HOME` + 无头 Chromium 1440×900；未使用或修改现有 desktop profile/`~/.dsh`。
- 结果：**通过**
  - 会话视图页签出现「群聊」，点击后渲染 `.gc-root`/`.gc-shell`/`.gc-scroll`/`.gc-composer`，显示 Lead 与消息流；无控制台错误。
  - `[data-slot-item]` 包裹层下 `.gc-root` 实测 `x=280,y=120,w=1153,h=780`（满高），`.gc-shell` 同尺寸；`.gc-scroll` `h=590`；`.gc-composer` `y=774,h=110`，底边 884 < 视口 900，未被顶出可视区。
  - `.gc-root` 父链第一层为 `<div data-slot-item="">`；`gcFitHostLayout` 已为包裹层写入 inline flex/min-height/overflow 样式（JS 兜底生效）。
  - body 含 `gc-view-group-chat`，宿主 `[data-composer-seat]` computed `display:none`；切回对话后 body class 清空、宿主 composer 恢复。
- 证据：外部报告 `assets/round2/ui-regression.json`、`assets/round2/screenshots/round2-groupchat.png`。

## 5. 本地自动化

- `node scripts/build.mjs --check`：fresh（29 modules / 12 parts）
- `node scripts/verify.mjs`：34/34 PASS（sha256 `f12e23b0…`）
- `npm test`：336 pass / 0 fail

## 6. 未覆盖 / 残留风险

1. 未安装到当前 desktop profile（按用户计划保持现有 profile 不变）；新包需后续升级 desktop profile 时再安装。
2. 未对大量消息/成员的长列表滚动、暗色主题、多窗口/分屏做压力测试。
3. 真机端到端发送未在 rc3 隔离环境验证（无模型 API Key）；`prompt()` 签名不变，发送逻辑由 `test/send/*` 覆盖。
4. `engines.dsh = ">=0.2.0-rc.2 <0.4.0"` 在 `includePrerelease: true` 下仍接受 `0.4.0-rc.x`，若未来要硬拒绝 0.4 预发布需改用 `<0.4.0-0` 或按新版本重验。
