# dsh-team-group

DSH（DeepSeek Harness）的 Agent Team 群聊视图插件。插件本体在 [`plugins/dsh-group-chat`](plugins/dsh-group-chat/README.md)。

它给 DSH Web GUI 的对话页加一个并列的「群聊」标签，把 lead 主会话、全部 teammate 会话和全部 subagent 子会话聚合为一条消息时间线：支持 @ 多成员同发、成员名册与工作状态、成员入群卡、任务卡和按成员的轨迹侧栏，并带未读提示、Markdown 安全子集渲染、响应式布局与中文 / 英文界面。

## 安装

当前版本 0.1.5。DSH Web / Desktop profile：

```sh
dsh plugin --profile web add github:xx529/dsh-team-group#path:/plugins/dsh-group-chat
```

也可以固定到 v0.1.5：

```sh
dsh plugin --profile web add "github:xx529/dsh-team-group#v0.1.5&path:plugins/dsh-group-chat"
```

兼容：`engines.dsh` 为 `>=0.2.0-rc.2 <0.4.0 || >=0.3.0-rc.5 <0.4.0`；Node `^22.19.0 || >=24.0.0`。v0.1.5 目前只有 tag、没有 GitHub Release 资产，所以从仓库子目录安装。详见 [插件 README](plugins/dsh-group-chat/README.md)。

## 截图

以下实机截图来自子包的安装验证记录，并由 [`plugins/dsh-group-chat/screenshots.json`](plugins/dsh-group-chat/screenshots.json) 声明：

![Agent Team 群聊消息流](plugins/dsh-group-chat/docs/install/evidence/09b-group-chat-feed-after-fix.webp)

![对话页的群聊标签](plugins/dsh-group-chat/docs/install/evidence/04-enter-team.webp)
