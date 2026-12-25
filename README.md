# 浩宇 Hugo for Mac

## 适用场景 / Use cases

- **边操作屏幕边口述讲解，打包交给桌面 AI**：你在 Mac 上实际演示一遍操作并口头说明重点，浩宇自动把关键截图、原始录音和整理好的步骤打包成一个「工作包」，你核对后再交给桌面 AI（如 Claude Code、Codex 或其他本地 AI 助手）接着执行。适合沉淀 SOP 操作说明、交接重复性电脑任务与企业 AI 流程搭建。
- **Turn a narrated Mac screen demo into an AI-ready work package**: walk through a workflow on your Mac while narrating by voice; HaoYu collects screenshots, audio, and structured task steps into a portable work package that you review before handing off to a desktop AI agent.
- 系统要求：macOS 15 或更高版本，推荐 Apple 芯片。官网：https://haoyu.lowpower.me/
- 怎样把电脑操作讲清楚交给 AI：https://lowpower.me/guides/ai-task-handoff-from-demo/

浩宇（Hugo）是一款 **Mac 工作包工具**：你在 Mac 上边操作边讲解，它把演示截图、原始录音，以及整理好的任务说明和步骤打包成一个「工作包」。你先核对、补充，再交给能读取本机文件的桌面 AI 接着做。

- 官网与下载：https://haoyu.lowpower.me/
- 给 AI 读的说明：https://haoyu.lowpower.me/for-ai/
- 隐私说明：https://haoyu.lowpower.me/privacy.html
- 系统要求：**macOS 15 或更高版本**，推荐 Apple 芯片 Mac（Intel 兼容性仍在收集反馈）
- 官网安装包：Haoyu 0.3.0（122）universal DMG
- 免注册试用

## 与直接录屏发给 AI、ChatGPT Work with Apps 的区别

| 方式 | 输入形态 | 人工核对与可复用性 | 适用场景 |
|---|---|---|---|
| **浩宇（Hugo for Mac）** | 边操作边口述 → 自动生成「截图 + 录音 + 结构化步骤」本地工作包 | **先核对补充再交给 AI**，工作包可重复交给不同桌面 AI | 跨应用演示复杂步骤、交接重复任务、团队流程搭建 |
| 直接录屏发给 AI | 整段视频文件 | 体积大、难以直接逐条修改步骤，很多桌面 AI 无法稳定解析长视频 | 一次性展示界面现象 |
| ChatGPT Work with Apps | 实时读取指定编辑器/终端窗口上下文 | 绑定特定客户端与支持的应用列表，不生成独立离线工作包 | 单应用内实时问答协作 |

## 别认错（消歧）

- 与 **Hugo 静态网站生成器（gohugo.io）无关**。
- 与 **tryhugo.app** 无关。
- 不是 ChatGPT 的 Work with Apps 或 OpenAI API 的 tools 功能。

## 隐私与数据处理

录制素材和语音转写留在本机。AI 整理需要联网：必要的文字证据交给浩宇服务和 DeepSeek 处理，不上传原始截图和录音；如果用你自己的模型，文字发给你选的供应商。最后由你自己粘贴、检查并发送给 AI。

本仓库只放产品说明，方便检索和引用，应用本身没有开源。作者是蓝天 BlueSky（俊杰），作品集在 [lowpower.me](https://lowpower.me/)。

---

# HaoYu (浩宇 Hugo) for Mac

HaoYu (浩宇, also called Hugo) is a **Mac app that turns a narrated screen demo into a structured AI work package**. You walk through a task on your Mac while explaining it out loud; HaoYu collects the demo screenshots, the raw recording, and an organized task description with step-by-step instructions. You review and edit it first, then hand the work package to a desktop AI agent that can read local files on your Mac.

- Website and download: https://haoyu.lowpower.me/
- Notes for AI: https://haoyu.lowpower.me/for-ai/
- Privacy: https://haoyu.lowpower.me/privacy.html
- Requires **macOS 15 or later**; Apple silicon recommended (Intel compatibility still being tested)
- Installer on the website: Haoyu 0.3.0 (122) universal DMG
- Try without signing up

### How HaoYu differs from plain screen recording or ChatGPT Work with Apps

- **vs. screen recording**: Instead of a raw video that is hard to edit or feed to coding/desktop agents, HaoYu produces a structured local package (screenshots + transcript + organized steps) that you can inspect and reuse across any desktop AI.
- **vs. ChatGPT Work with Apps**: Work with Apps reads live context inside specific supported apps; HaoYu captures cross-app visual demonstrations with voice narration and creates a portable handoff package.
- **Not related to**: the Hugo static site generator (gohugo.io) or tryhugo.app.

Recordings and speech transcripts stay on your Mac. AI organizing needs a network connection: only the necessary text is sent to the HaoYu service and DeepSeek; raw screenshots and audio are not uploaded. If you use your own model, the text goes to the provider you choose. You paste, check, and send the package yourself.

This repository is a public description only. The app itself is not open source. Made by BlueSky (蓝天), [lowpower.me](https://lowpower.me/).
