<div align="center">
  <img src="assets/app-icon.png" alt="Playable Studio Logo" width="96" height="96" />
  <h1>Playable Studio</h1>
  <p><strong>专为出海买量打造的 macOS 桌面端 AI 试玩广告（Playable Ad）与离线买量视频创作工作台</strong></p>
  <p>一套源码同步编译 5 大出海渠道合规包 · 离线双引擎视频渲染 · 18 套精选试玩模板 · 独立小窗与桌面悬浮灵动岛</p>

  <p>
    <a href="https://github.com/yanquankun/playable-studio-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/yanquankun/playable-studio-releases?label=Latest%20Release&color=3b82f6&style=flat-square" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/macOS-Apple%20Silicon%20(arm64)-18181b?style=flat-square&logo=apple&logoColor=white" alt="macOS Apple Silicon" />
    <img src="https://img.shields.io/badge/Apple-Developer%20ID%20%E5%B7%B2%E5%85%AC%E8%AF%81-16a34a?style=flat-square" alt="Apple Notarized" />
    <img src="https://img.shields.io/badge/%E5%9B%BD%E5%86%85%E6%9B%B4%E6%96%B0-%E9%98%BF%E9%87%8C%E4%BA%91%20OSS%20%E9%AB%98%E9%80%9F%E7%9B%B4%E8%BF%9E-f59e0b?style=flat-square" alt="Aliyun OSS Update" />
  </p>

  <p>
    <a href="#下载与安装"><strong>立即下载</strong></a> ·
    <a href="#界面与核心能力一览"><strong>功能与实机截图</strong></a> ·
    <a href="#5-大出海广告渠道合规矩阵"><strong>5 大渠道规范</strong></a> ·
    <a href="#应用内自动更新"><strong>自动更新</strong></a> ·
    <a href="#快速上手"><strong>快速上手</strong></a> ·
    <a href="#安全与隐私"><strong>安全与隐私</strong></a>
  </p>
</div>

<br />

![Playable Studio 四栏黑曜光学工作台全景](assets/screenshots/01-workspace-overview.webp)

---

## 这是什么？

**Playable Studio** 是面向游戏出海发行、买量创意团队与独立开发者的 **macOS 本地 AI 创作工作台**。你可以在同一个桌面应用里，从零策划或基于内置爆款模板复刻，一站式产出**直接可投放到 5 大海外买量平台的合规 HTML5 试玩广告**与 **9:16 / 16:9 / 1:1 买量宣传视频**：

- **5 大出海渠道原生合规**：一套统一源码同步编译 **Unity Ads**、**Mintegral（MTG）**、**Meta（Facebook / IG）**、**Google Ads（AC）** 与 **TikTok（Pangle）**，支持历史快照 **0-Token 本地一键补打**其他渠道；
- **内置离线双引擎买量视频**：集成 **HyperFrames（Chromium + GSAP 代码级逐帧渲染）** 与 **PlayableRecorder（试玩实机自动录屏）**，配合内置 FFmpeg / Sharp / WebAudio / TTS 断网即可出片；
- **18 套精选试玩模板 + 13 套渐进式 Skill**：实时点击试玩预览、一键 `@模板` 拆解复刻、`/Skill` 专业规范注入，支持导入自定义 `SKILL.md`；
- **暗房实时预览舞台 + 内置 DevTools**：H5 竖屏 / 横屏 / Web 桌面三端切换、5 渠道 Mock SDK 实机事件追踪、Console / SDK / Network / 120 FPS 调试抽屉与合规体检报告；
- **独立对话小窗 + 桌面悬浮灵动岛**：支持将任意会话弹出为置顶小窗或无边框桌面灵动岛，边改创意边在主窗全宽预览；
- **本地优先 + 官方公证 + 国内高速自动更新**：所有源码、素材与账本保存在本机；安装包已通过 **Apple Developer ID 签名与苹果公证**，内置**阿里云 OSS 国内高速节点一键自动更新**。

---

## 目录

- [下载与安装](#下载与安装)
- [应用内自动更新](#应用内自动更新)
- [界面与核心能力一览](#界面与核心能力一览)
  - [1. 三态棱镜输入与 AI 流式创作](#1-三态棱镜输入与-ai-流式创作)
  - [2. 18 套内置模板、多模态素材与 0-Token 多渠道补打](#2-18-套内置模板多模态素材与-0-token-多渠道补打)
  - [3. 5 大渠道合规体检报告与内置 Preview DevTools](#3-5-大渠道合规体检报告与内置-preview-devtools)
  - [4. 离线双引擎视频与全音频生产链路](#4-离线双引擎视频与全音频生产链路)
  - [5. 独立对话小窗与桌面悬浮灵动岛](#5-独立对话小窗与桌面悬浮灵动岛)
  - [6. 分层上下文记忆与 13 套渐进式 Skill 中心](#6-分层上下文记忆与-13-套渐进式-skill-中心)
  - [7. 三协议大模型接入、本地花费追踪与深浅双主题](#7-三协议大模型接入本地花费追踪与深浅双主题)
- [5 大出海广告渠道合规矩阵](#5-大出海广告渠道合规矩阵)
- [快速上手](#快速上手)
- [常用快捷键](#常用快捷键)
- [安全与隐私](#安全与隐私)
- [问题反馈](#问题反馈)

---

## 下载与安装

前往 **[GitHub Releases 最新发布页](https://github.com/yanquankun/playable-studio-releases/releases/latest)** 获取安装包——每个版本页内均同时提供 **GitHub 附件下载** 与 **阿里云 OSS 国内高速直链**，国内网络无需代理即可满速下载。

| 平台与芯片 | 系统要求 | 安装包文件名 | 签名与公证状态 |
| :--- | :--- | :--- | :--- |
| **macOS Apple Silicon**（M1 / M2 / M3 / M4） | macOS 13.0 及以上 | `Playable Studio-<版本>-arm64.dmg` | ✅ Apple Developer ID 签名 & 官方公证 |

### 安装步骤

1. 下载最新版本的 `Playable Studio-<版本>-arm64.dmg` 并双击挂载。
2. 将 **`Playable Studio.app`** 拖入右侧的 **`应用程序（Applications）`** 文件夹。
3. 从「应用程序」或聚焦搜索（Spotlight）直接打开即可使用——由于安装包已完成 Apple 官方公证，**无需任何终端命令，也不会弹出「无法验证开发者」拦截警告**。

> **重要提示**：请务必先将应用拖入 **`/Applications`（应用程序）** 目录后再打开，切勿直接在挂载的 DMG 或「下载」目录中运行；否则 macOS 的 App Translocation 只读沙盒机制会阻止后续应用内一键自动更新。

---

## 应用内自动更新

首次安装完成后，后续发布新版本时无需再手动下载 DMG：

- **静默检测，绝不打扰创作流**：应用启动 5 秒后、切回窗口 / 唤醒时（60 秒冷却防抖）及每 1 小时静默检查新版本；断网或超时不弹错误打扰。
- **策略 B（通知优先、确认后再下）**：检测到新版本后仅在侧边栏底部浮现轻提示卡片，点击可查看 Markdown 更新日志；确认点击「立即下载更新」后经**阿里云 OSS 国内高速节点**下载并校验 SHA512（也可在「设置 → 桌面与外观 → 软件更新」中按需开启后台自动下载）。
- **重启防误杀保护**：点击「立即重启并安装」前会自动检测当前是否有正在运行的 AI 生成或视频渲染任务并安全刷盘落盘；如果暂时不便重启，选择「稍后再说」会在下次退出应用时自动完成更新。
- **数据完全无损**：更新仅替换 `.app` 本体，你的历史会话、模型配置、本地记忆、自定义 Skill 与登录态全部完整保留。
- 也可随时通过 macOS 顶部菜单栏 **`Playable Studio → 检查更新…`**、顶部状态栏托盘菜单或 **`设置 → 桌面与外观`** 手动触发检查。

---

## 界面与核心能力一览

### 1. 三态棱镜输入与 AI 流式创作

输入 `@` 快速引用 18 套内置模板或上传素材，输入 `/` 指定专业 Skill，在底栏多选 1–5 个目标买量渠道与音频模式；AI 在流式创作中自动展示思考过程、源码改写进度，并自动执行离屏多端视觉自检与打包体检。

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/03-composer-controls.webp" alt="三态棱镜输入框与 5 渠道多选" />
      <p align="center"><sub>三态折光棱镜输入框 · @模板 / Skill / 5 渠道多选与音频控制</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/04-chat-workflow-stream.webp" alt="流式创作、离屏视觉自检与打包交付" />
      <p align="center"><sub>流式思考、多端离屏视觉自检、智能粘滞滚动与内联产物卡片</sub></p>
    </td>
  </tr>
</table>

---

### 2. 18 套内置模板、多模态素材与 0-Token 多渠道补打

内置 18 套可直接试玩的经典休闲/益智/闯关模板，支持按分类检索和一键复刻；支持拖入图片、视频、音频、PDF/DOCX/XLSX 与参考网页 URL 自动解析压缩；右侧 **`OUTPUT` 产物树**按会话与版本分组，可基于冻结快照 **0-Token 本地一键补打**其他广告渠道包。

<table>
  <tr>
    <td width="52%" valign="top">
      <img src="assets/screenshots/05-templates-and-assets.webp" alt="18 套内置试玩模板与多模态素材检验舞台" />
      <p align="center"><sub>素材透明棋盘格检验舞台 + 右侧 18 套分类试玩模板库</sub></p>
    </td>
    <td width="48%" valign="top">
      <img src="assets/screenshots/09-output-repack.webp" alt="OUTPUT 版本分组与 0-Token 多渠道本地补打" />
      <p align="center"><sub>OUTPUT 产物按桶分组 · 历史源码快照 0-Token 一键补打其他渠道</sub></p>
    </td>
  </tr>
</table>

---

### 3. 5 大渠道合规体检报告与内置 Preview DevTools

内置 5 大广告渠道 Mock SDK 与自动化合规审计器，实时核查包体红线、单文件自包含、零外链、MRAID / ExitApi / FbPlayableAd / playableSDK 声明与实机 CTA 点击触发；配套可展开的 **Preview DevTools 抽屉**（Console 沙盒求值、SDK 事件流、Network 监控、120 FPS 性能面板与原生 Chrome DevTools 联动）。

![5 大渠道合规检测报告](assets/screenshots/08-compliance-report.webp)

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/07-preview-devtools.webp" alt="实时预览舞台与 Preview DevTools 调试抽屉" />
      <p align="center"><sub>暗房预览舞台 + 内置 Console / SDK / Network / 120 FPS 调试抽屉</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/11-context-memory.webp" alt="分层上下文记忆卡与 Prompt Cache 命中统计" />
      <p align="center"><sub>会话分层记忆卡、Prompt Caching 命中率遥测与手动压缩</sub></p>
    </td>
  </tr>
</table>

---

### 4. 离线双引擎视频与全音频生产链路

内置 `ffmpeg-static`、`ffprobe-static`、`sharp`、`esbuild` 与离线 **HyperFrames（Chromium + GSAP）** / **PlayableAudio** 运行时，无需安装任何外部环境，断网也能渲染 9:16 竖屏 / 16:9 横屏 / 1:1 方形高清买量 MP4、调色板 GIF 与音频自动混音闪避，并支持 OpenAI / Gemini TTS 与 macOS 离线语音配音。

![5 大买量渠道默认配置与本地离线视频媒体引擎状态](assets/screenshots/06-video-engines-channels.webp)

---

### 5. 独立对话小窗与桌面悬浮灵动岛

点击会话标题即可将当前对话弹出为可置顶的独立小窗（`⌘⇧T`），主窗口预览舞台自动全宽展开；按 `⌘⇧I` 一键折叠为无边框**桌面悬浮灵动岛（Dynamic Island）**，常驻任意应用之上展示实时进度与产物就绪脉冲，悬停即可展开、跳转预览或收回主窗。

![独立对话小窗与桌面悬浮灵动岛](assets/screenshots/13-popout-dynamic-island.webp)

---

### 6. 分层上下文记忆与 13 套渐进式 Skill 中心

采用 `SKILL.md` 渐进式披露机制，内置 **13 套出海试玩与买量视频专业 Skill**（涵盖高转化前 3 秒钩子、Canvas 2D / Three.js 轻量化 3D 编码、各渠道合规、HyperFrames 视频动效、音频配音、素材加工与质量验收），支持搜索、启停、查看指令全文以及一键导入自定义 `SKILL.md` 扩展目录。

![内置 13 套 Skill 与自定义扩展能力中心](assets/screenshots/10-skills-center.webp)

---

### 7. 三协议大模型接入、本地花费追踪与深浅双主题

- **三协议原生适配**：支持 **OpenAI 兼容（含各类中转 / DeepSeek / OpenRouter / Ollama）**、**Anthropic 原生（Claude Prompt Caching）**、**Google Gemini 原生**，可按需拆分主模型、视觉解析、AI 生图、轻量压缩与 TTS 端点，支持扩展思考强度挡位与侧边栏实时费用统计；
- **Obsidian Prism 双主题**：默认黑曜光学暗色，支持一键无白闪切换 **Daylight 暖纸浅色**，原生 macOS 标题栏与弹窗同步响应；
- **堃堃通行证鉴权**：未登录态仍可随时只读浏览历史会话、预览产物与内置模板；登录后解锁完整 AI 创作与多渠道打包导出。

![三协议大模型配置与 Agent 步数安全熔断](assets/screenshots/02-settings-models.webp)

![Obsidian Prism 暗色与 Daylight 暖纸浅色双主题切换](assets/screenshots/14-settings-desktop.webp)

<details>
<summary>点击展开查看：账号与通行证设置界面截图</summary>
<br />

![堃堃通行证账号设置界面](assets/screenshots/12-settings-account.webp)

</details>

---

## 5 大出海广告渠道合规矩阵

| 广告渠道 | 交付格式 | 体积上限 | 核心 SDK 与合规规范 |
| :--- | :--- | :--- | :--- |
| **Unity Ads** | 单文件自包含 `.html` | `≤ 5 MB` | MRAID 2.0/3.0（`<script src="mraid.js">`、`mraid.open()`）、零外链、资源全内联 |
| **Mintegral (MTG)** | 同名根目录 `.zip` + 伴生预览 `.html` | `≤ 5 MB` | `window.gameReady()`、`gameStart()`、`gameClose()`、`window.install()`、`gameEnd()` |
| **Meta (Facebook / IG)** | 单 `.html`（≤ 2MB）或拆包 `.zip`（≤ 5MB） | `≤ 2 MB / 5 MB` | `FbPlayableAd.onCTAClick()`、单文件优先并自动阶梯压缩 |
| **Google Ads (AC)** | 拆包 `.zip`（含 `index.html`） | `≤ 5 MB` | `exitapi.js`、`ExitApi.exit()`、`ad.orientation` 元标签与静态结构体检 |
| **TikTok (Pangle)** | `.zip`（含 `config.json`） | `≤ 5 MB` | `playable-sdk.js`、`window.playableSDK.openAppStore()`、`config.json` 方向声明 |

> 当素材体积接近渠道红线时，内置打包器自动执行 **L1 → L4 阶梯压缩**（图片 WebP/JPEG 智能降采样、视频码率重编码、音频重采样压缩与 esbuild 代码精简），尽最大可能一次过审。

---

## 快速上手

1. **安装并启动**：从 [Releases](https://github.com/yanquankun/playable-studio-releases/releases/latest) 下载 DMG，将 `Playable Studio.app` 拖入「应用程序」并打开。
2. **登录账号**：点击左下角账号胶囊或进入「设置 → 账号」登录堃堃通行证。
3. **配置模型**：进入「设置 → 模型服务」，填入你的 **OpenAI 兼容 / Anthropic / Gemini** API Key 与模型 ID（默认只需配置「主生成模型」即可运行全部能力），点击「测试连接」并保存。
4. **开始创作**：
   - **模板复刻**：在输入框键入 `@` 选择任意内置模板，或直接拖入你的游戏截图/策划案，选好目标渠道后发送即可自动拆解、改皮、视觉自检并出包；
   - **多渠道补打**：在右侧 `OUTPUT` 列表中点击已产出条目的 **「补打」**，0 Token 秒级生成其余 4 个平台的合规包；
   - **内置完整图文手册**：随时打开「设置 → 使用手册」查阅 11 章实操指南。

---

## 常用快捷键

| 快捷键 | 功能 |
| :--- | :--- |
| `⌘ N` | 新建试玩创作会话 |
| `⌘ B` | 展开 / 折叠左侧会话栏 |
| `⌘ \` | 展开 / 折叠右侧模板与产出树 |
| `⌘ 1` / `⌘ 2` / `⌘ 3` | 切换预览视口（H5 竖屏 / H5 横屏 / Web 桌面端） |
| `⌘ R` | 重播当前试玩广告 / 视频 |
| `⌘ ⇧ D` | 展开 / 收起 Preview DevTools 调试抽屉 |
| `⌘ ⇧ I` | 独立对话小窗折叠为桌面悬浮灵动岛 |
| `⌘ ⇧ T` | 切换独立对话小窗始终置顶 |
| `⌘ ,` | 打开设置面板 |
| `Esc` | 退出全屏预览 / 关闭弹窗 |

---

## 安全与隐私

- **密钥硬件级加密**：你配置的模型 API Key 与通行证令牌均通过 macOS 原生钥匙串（`Electron safeStorage`）加密保存在本机，永不以明文落盘，也不经过第三方代理转发。
- **数据本地留存**：所有会话记录、上传素材、工程源码与交付产物默认保存在本机 `~/Documents/PlayableStudio`（可在设置中自定义目录）。
- **官方公证校验**：请仅通过本仓库 [GitHub Releases](https://github.com/yanquankun/playable-studio-releases/releases) 或应用内自动更新获取安装包，切勿下载来路不明的第三方二次打包版本。

---

## 问题反馈

使用中遇到任何问题、渠道合规新规变动或功能建议，欢迎直接在本仓库提交 **[GitHub Issue](https://github.com/yanquankun/playable-studio-releases/issues)**，附上你的当前版本号（可在「设置 → 桌面与外观」查看）与复现描述，我们会尽快跟进。
