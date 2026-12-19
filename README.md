# Windows 上的 Codex 与 Skydive 排查提示词

直接复制下面的片尾提示词，发给 ChatGPT 或 Codex，**无需安装额外工具**。如果有英文报错，保留原文，只截出报错区域，遮住姓名、账号、密钥、订阅地址和私人路径。没有截图也能开始。

```text
请排查 Windows 上的 Codex 和 Skydive。
先看报错，核实实际连接。
若系统代理和 TUN 无效，给我按程序分流和还原方案。
改前问我，分别复测语音、文字和国内网页。
```

[完整排查提示词](排查提示词.txt) · [片尾短提示词](片尾短提示词.txt) · [保存片尾提示词卡](片尾提示词卡.png) · [可选的 Codex Skill](skills/windows-codex-skydive/SKILL.md)

补一句你看到的现象会更有用。例如，“我能打字，但语音一直转圈。还有任务在跑，请先只读检查。” 普通聊天能指导你手动查，有本机权限的助手才能直接查看。**改动前先看影响和恢复方法，再决定是否同意。** 不要公开贴完整日志、配置或未打码的截图。

## 对照你的现象

| 现象 | 先查什么 |
| --- | --- |
| 看不到 Skydive 入口 | 当前账号、工作区、应用版本和功能开放范围 |
| `Unexpected Skydive process.` | 应用登记位置、实际运行位置和启动入口能否对上 |
| `Skydive closed its settings connection.` | 原窗口和任务是否仍在，退出后是否有旧会话残留 |
| 一直转圈 | 文字和语音分开试。只有语音失败先查麦克风，两者都失败再查额度、服务状态和实际连接 |
| 再次双击多了窗口 | 原对话能否继续，两个窗口是否来自不同主实例或启动入口 |
| ChatGPT 能用，国内网页异常 | 浏览器的代理设置、目标站点实际匹配的规则及例外 |

有任务在运行或工作没保存时，先不要退出应用、结束进程或切换网络。不要照搬别人的盘符、端口和代理规则。

## 视频里的个案和验证进度

据创作者记录，移回 C 盘后，`Unexpected Skydive process.` 消失了。清理已闲置的残留进程后，`Skydive closed its settings connection.` 消失了。两次观察都不能单独证明原因。遇到相同报错，先看上表。

能打开却一直转圈是另一个问题。那台电脑试过 Clash Verge 系统代理和 TUN，仍有异常。按创作者的记录，给 ChatGPT、Codex 和 Skydive 单独配置代理后恢复使用。仅凭这次体验，还不能断定流量只走了按程序分流。

**以下三项尚未验证**

- 关闭系统代理和 TUN、保留必要的本机代理服务和应用规则后，完整复测 Skydive 语音与文字。
- 改动前后，在同一浏览器对同一个国内网页执行相同操作并比较结果。
- 完全退出全部相关实例后，从原入口冷启动并完成一次任务。

## 在你的电脑上复测

只选与你有关的项目。先记录改动前的状态，每次只改一项。每项记下谁操作、哪些开关开启、看到什么结果。没测的项目保留“待测”。

| 项目 | 怎样复测 | 你的结果 |
| --- | --- | --- |
| 打开应用 | 从原入口打开，观察同一报错是否重现 | 待测 |
| 代理覆盖 | 分别触发 Codex 和 Skydive 请求，用进程和请求时间对照本机代理记录 | 待测 |
| 功能 | 让 Codex 做一个简单任务。给 Skydive 打字“请只回复蓝色”，再亲口说“请只回复绿色”，分开记结果 | 待测 |
| 同时访问 | 保持开关不变，核对 ChatGPT 回复和同一个国内网页的常用操作 | 待测 |
| 重复打开 | 原窗口保留时再双击，记录是否复用、能否继续原对话 | 待测 |
| 冷启动 | 确认相关任务结束、工作已保存，正常退出全部相关实例后重新打开并完成一次任务 | 待测 |

仅凭网页能打开，无法判断指定应用是否走了代理。要单测按程序分流，先确认不会失联、知道如何恢复设置，再逐项排除其他路径。无法确认请求归属时，记录为“尚未验证”。

## 可选用法 · 在 Codex 中复用 Skill

偶尔排查一次，复制[完整提示词](排查提示词.txt)即可。想在同一个项目反复使用，可先查看 [SKILL.md](skills/windows-codex-skydive/SKILL.md)。它只含文字指引，没有脚本，也不会授予助手本机权限。**尚未在真实故障环境中验证。**

1. 在仓库首页选择 **Code → Download ZIP**，解压后把 `skills/windows-codex-skydive` 整个文件夹复制到你选定项目的 `.agents/skills/` 下。如已有同名文件夹，先核对内容，避免覆盖。
2. 在该项目中打开 Codex CLI 或 IDE 扩展，用 `$` 选择技能。可输入下面的示例。若未识别，直接用上面的提示词即可。

```text
$windows-codex-skydive 只有语音一直转圈，打字正常。请先只读检查。
```

## 参考资料

- [OpenAI · Skydive 桌面端指南](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows) · [Codex Skill 格式与本地目录](https://learn.chatgpt.com/docs/build-skills)
- [微软 · Windows 代理设置](https://support.microsoft.com/en-gb/windows/experience/connectivity-networking/use-a-proxy-server-in-windows) · [Clash Verge Rev · 系统代理与 TUN](https://www.clashverge.dev/guide/term.html)
- [ProxiFyre · 按程序转发的项目说明](https://github.com/wiresock/proxifyre)（供了解原理，使用提示词无需安装）

这是视频配套的非官方自查资料。功能是否开放以你当前的账号、工作区和官方说明为准。
