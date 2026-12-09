---
date: 2026-07-24
categories:
    - AI
tags:
    - AI
    - Orca
    - Agent
    - AI IDE
---

# Claude Code + Codex + OpenCode 一起上，这个IDE把多AI协作玩明白了！

> **公众号原文**：[Claude Code + Codex + OpenCode 一起上，这个IDE把多AI协作玩明白了！](https://mp.weixin.qq.com/s/yZTSOsd8fcNeFG8WLYno8g)
>
> 作者：小知 · 公众号：AI开源无界 · 2026-07-24

我现在干活的日常是这样的：Claude Code 开一个窗口，Codex 开一个窗口，哪个卡住了就切过去接着催。窗口开到四五个之后，事情就乱了。哪个 agent 改的是哪个分支，谁跑完了谁还在转圈，全靠脑子记。

GitHub 上有个项目就是治这个的，叫 Orca。今年 3 月才开源，到现在四个多月，Star 已经冲到 2.6 万，这个涨速在今年的开源项目里排得上号。我翻了两天它的文档和代码，这篇把它讲清楚。

<!-- more -->

## 1. Orca 是什么

Orca 不是模型，也不卖模型。它是一个桌面 IDE，官方自己造了个词叫 ADE，Agent Development Environment。它干的事就一件：**把我们已经在用的 Claude Code、Codex、OpenCode、Cursor CLI 这些 agent 装进一个窗口管起来，让它们并排干活。**

几个硬信息摆在这：

- 背后是 stablyai，YC 投过的团队
- 代码基本是 TypeScript，桌面端用的 Electron，macOS、Windows、Linux 都有安装包
- MIT 协议，随便用
- 更新快得离谱，我写文章这会儿版本号刷到 v1.4.152，一天能出一两个版本

![Orca 工作台：多个 Agent 并排推进任务](images/orca-ide-01.jpg){ loading=lazy }
/// caption
Orca 工作台：Claude Code 与 OpenCode 在独立 worktree 中并排运行，手机端同步显示 agent 数、运行时长与 PR 数
///

## 2. 拆开看，它到底能干嘛

### 2.1 一个 prompt，五个 agent 一起跑

这是 Orca 的核心玩法。同一个任务，我们可以一键分发给好几个 agent，每个 agent 待在自己独立的 git worktree 里，互不干扰。跑完对比结果，谁改得好就合谁。

有个细节我很喜欢：这些 worktree 是真 git worktree，不是什么私有格式。我们随时 cd 进去用原生 git 命令，Orca 不拦着。

![Design Mode 示例：在内置 Chromium 中打开页面](images/orca-ide-02.jpg){ loading=lazy }
/// caption
Design Mode 示例：Orca 内置 Chromium 中打开的网页，可点选元素让 agent 定位修改
///

### 2.2 Design Mode，指着网页元素让 AI 改

Orca 内置了一个真的 Chromium 窗口。打开页面，直接点某个按钮、某块区域，Orca 会把那个元素的 HTML、CSS 加上一张局部截图，一起塞进 agent 的提示词里。

改前端的时候不用再费劲描述"左上角第二个按钮"，点给它看就行。

![Orca 官网首页与内置文件树](images/orca-ide-03.jpg){ loading=lazy }
/// caption
Orca 官网首页：主打「多 Agent 并排、独立 worktree」，右侧为应用内文件树
///

### 2.3 在 diff 上写批注，让 agent 返工

agent 改完代码，我们在 diff 视图的任意一行写评论，写完直接回传给 agent，让它按批注改。review、修改、提交，全程不出这一个窗口。

![diff 视图中逐行写批注](images/orca-ide-04.jpg){ loading=lazy }
/// caption
diff 视图：在改动行上写评论，批注可直接回传给 agent 返工
///

### 2.4 GitHub 和 Linear 原生集成

PR、issue、项目看板都能在里面直接看。看到一条 issue 不顺眼，点一下就从这条任务开出新 worktree，让 agent 去修。不用在浏览器和编辑器之间来回切了。

### 2.5 SSH worktree，把重活扔到远程机器

本地机器带不动那么多 agent，就连一台远程服务器，让 agent 在那边跑。文件编辑、git、终端都是通的，断线自动重连，端口转发也带了。

![SSH 设置：添加远程目标](images/orca-ide-05.jpg){ loading=lazy }
/// caption
SSH 设置页：添加远程 SSH 目标后，可让 agent 在远程机器上运行 worktree
///

### 2.6 手机上盯着 agent 干活

iOS 有 App Store 版，Android 有直接下载的 APK。agent 跑完了手机弹通知，人不在电脑前也能发追问，让它接着干。

官方 README 截图里有组挺猛的数据，是作者自己的账号：跑了 5065 个 agent，agent 时间累计 26 天 10 小时，建了 359 个 PR，这是真拿自己的产品往死里用。

![手机端进度面板](images/orca-ide-06.jpg){ loading=lazy }
/// caption
手机端：任务完成后推送通知，并可直接追问；底部显示账号累计数据
///

### 2.7 Orca CLI，让 agent 反过来指挥 Orca

还有一条命令行，能把整个工作流写成脚本：

```bash
orca worktree create
orca snapshot
orca click
orca fill
```

意思是 agent 不光在 Orca 里面干活，还能反过来操作 Orca 自己。

另外终端也没糊弄，WebGL 渲染，无限分屏，重启之后 scrollback 还在，官方原话是 Ghostty-class。文件编辑是 VS Code 那套内核，拖文件、拖图片进提示词都支持。这些算基础功，不多展开。

## 3. 装起来跑一圈

先把前提说死：Orca 不送模型。它能调起 Claude Code、Codex，是因为我们本机已经装好、登录了这些 agent，走的是我们自己的订阅。本机没有的话，Orca 装好了也没东西可管。

步骤不复杂：

- 去官网 `onorca.dev/download` 或者 `GitHub Releases`，下对应系统的安装包
- 装完打开，添加一个本地仓库
- 新建 worktree，选基础分支，选要用的 agent，开跑
- 想在手机上盯进度，装好手机端，跟桌面端配对

## 4. 什么场面用得上

- 同一个 bug，让 Claude Code 和 Codex 各修一版，最后对比 diff 挑胜者，模型互相卷，我们当裁判
- 前端调样式，Design Mode 点元素给 agent 看，省掉一大段文字描述
- 人出门在外，agent 跑完手机收通知，顺手发下一条指令
- 本地 MacBook 冒烟了，把 agent 扔到公司那台远程服务器上跑

## 5. 我的看法

先说最欣赏的一点：Orca 定位很明确，它不卖 key，不蹭模型 API 的差价，工具本身开源免费。它以后靠什么挣钱我不知道，至少现在不强制捆绑。

再说定位，今年多 agent 管理的工具冒出来一堆，我之前也写过几个。Orca 比它们做得重：终端、编辑器、浏览器、手机端全自己造了一遍。重有重的好处，体验是整的，一套东西不用拼。

代价也明显，Electron 再叠五六个 agent，内存占用不会小。还有个数可以留意，2.6 万 Star 旁边挂着 2000 多个 open issue，迭代快是真快，用的人多是真多，坑肯定也不少。

## 6. 开源地址

> https://github.com/stablyai/orca
