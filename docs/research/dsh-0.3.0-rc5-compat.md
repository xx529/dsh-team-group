# DSH 0.3.0-rc.5 兼容声明取证记录

- 日期：2026-12-26
- 插件：`@local/dsh-group-chat`（`dsh-team-group` 仓库 `plugins/dsh-group-chat`）
- 运行宿主：DSH `0.3.0-rc.5`（desktop profile，实读 `Runtime.getVersion`）
- 结论：仅元数据适配；不改 `src/**` 行为。`engines.dsh` 显式补 `>=0.3.0-rc.5 <0.4.0` 段，
  `dsh.compatibility.dshReleases` 增 `0.3.0-rc.5: compatible`，版本 `0.1.4 → 0.1.5`。

## 1. 版本门禁（Fact）

- DSH 0.3.0-rc.5 的 `@deepseek-ai/dsh-app-boot/src/plugin-compatibility.ts`：
  `evaluatePluginCompatibility` 优先读 `engines.dsh`，用
  `semver.satisfies(runtime, range, { includePrerelease: true })` 匹配；有 `engines.dsh` 时忽略
  `peerDependencies` 中的 DSH 范围。
- 改前 `engines.dsh = ">=0.2.0-rc.2 <0.4.0"` 对 `0.3.0-rc.5` 复算：`issue = null`（已通过）。
- 改后 `engines.dsh = ">=0.2.0-rc.2 <0.4.0 || >=0.3.0-rc.5 <0.4.0"`：`includePrerelease` 与默认
  semver 均接受 `0.3.0-rc.5`；`<0.4.0` 上界与 0.2.x 下界保持。
- `dsh.compatibility.dshReleases` 为历史兼容矩阵（DSH 不再读取，仅市场/工具链可能用）；
  增 `0.3.0-rc.5: compatible`。

## 2. rc.5 实机核对（Fact）

| 检查 | 结果 |
| --- | --- |
| Host 行 | `plugin_manager list_plugins`：`include:group-chat` enabled=true，fiberPhase=active |
| Client slot | `cordis_inspect` client `Slots.listSubTree(root=conversation.view)`：occupant `group-chat`（order 5）active=true |
| 历史验证 | 0.1.4 在 DSH 0.3.0-rc.3 隔离 profile 实机 PASS（群聊页签、React 19、`[data-slot-item]` 满高、composer 在视口内） |
| 自动化 | build fresh（29 modules / 12 parts）、verify 34/34、336/336 tests |

## 3. 本轮改动

- `plugins/dsh-group-chat/package.json`：`version 0.1.4 → 0.1.5`；`engines.dsh` 补
  `|| >=0.3.0-rc.5 <0.4.0`；`dsh.compatibility.dshReleases` 增 `0.3.0-rc.5`。
- `plugins/dsh-group-chat/lib/client.js`：`node scripts/build.mjs` 重建，仅版本指纹
  `0.1.5+c59927edca90`（sha256 `243174ae…`，612,017 B）。
- 无 `src/**` 行为改动。

## 4. 未覆盖

- 本轮未单独在 rc.5 实机上点开群聊视图做交互走查（仅 live slot active + rc.3 历史实机记录）。
- 未做真机端到端发送（无模型 API Key；发送由单测覆盖）。
