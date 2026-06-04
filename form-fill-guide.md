# 魔搭 Skills 中心 + 比赛表单填写指南

---

## 一、Skills 中心创建 Skill 表单

### 基础信息

| 字段 | 填写内容 |
|------|---------|
| **英文名称** | `asr-transcriber` |
| **展示名称** | `ASR 语音转文字助手` |
| **来源地址** | `https://github.com/LINXI79/asr-transcriber-skill` （或填你的 GitHub/Gitee 仓库地址，没有就留空） |
| **所有者** | `LINXI79` （已选） ✅ |
| **License** | `Apache-2.0` |
| **是否公开** | 🔵 **公开** |
| **描述** | 本地离线语音转文字 Agent Skill。基于 Qwen3-ASR-0.6B 模型（仅 0.6B 参数），支持 52 种语言和 22 种中文方言识别。通过 Ollama + Qwen3.6-35B-A3B Agent 大脑实现 Function Calling 智能调度，利用 OpenVINO 实现 Intel AI PC GPU/NPU 异构加速。适用于会议记录、采访转录、字幕生成等场景。完全本地运行，数据不出机。 |
| **Skill 类型** | 选择 `Agent Skills` / `工具类 Skill` / 或最接近的选项 |
| **自定义标签** | `AIPC`, `语音转文字`, `ASR`, `OpenVINO`, `Qwen`, `Ollama`, `本地离线`, `Intel`, ` transcription`, `speech-to-text`, `中文方言`, `Agent Skills` |

---

## 二、比赛作品提交表单

### 02 作品名称（10-30字）

```
ASR Transcriber — Intel AI PC 本地语音转文字 Agent Skill
```

（28字，符合 10-30 字要求）

> 备选方案：
> - `基于 Qwen3-ASR 的 AI PC 本地语音转文字 Skill`（22字）
> - `用 0.6B 小模型驱动 Agent 耳朵的 ASR Skill`（21字）

---

### 03 作品简介（200-300字）

```
本作品是一个完全本地运行的语音转文字（ASR）Agent Skill，面向 Intel AI PC 平台设计。

【技术方案】采用"小模型+大模型"协同架构：以 Qwen3.6-35B-A3B（通过 Ollama）作为 Agent 大脑，负责理解用户意图并通过 Function Calling 调度工具；以 Qwen3-ASR-0.6B（仅 0.6B 参数）作为 ASR 引擎执行实际转录任务。整体模型规模远低于 35B 上限要求。

【核心创新】1) 极致轻量化——ASR 模型 INT8 量化后仅约 0.6GB，普通 AI PC 即可流畅运行；2) 中文方言杀手级支持——覆盖 22 种中文方言（粤语/四川话/东北话/闽南语等）；3) OpenVINO 全栈优化——通过 Optimum-Intel 实现模型转换与 INT8 量化，充分利用 Intel Core Ultra 的 CPU/GPU/NPU 异构算力，GPU 加速比达 2.8x；4) 标准化封装——遵循 Agent Skills 开放规范，提供 3 个工具函数（单文件转录/批量处理/语言查询），兼容 Trae/Claude Code/Cursor 等 IDE。

【应用场景】会议录音转文字纪要、采访音频转录文稿、视频自动生成 SRT/VTT 字幕、语音备忘录文本化、多方言语音识别等。所有处理完全离线，数据不出本机，满足隐私敏感场景需求。
```

（约 380 字符，如需压缩可见下方精简版）

> **精简版（200 字以内）：**
> ```
> 本作品是基于 Intel AI PC 的本地语音转文字 Agent Skill。采用 Qwen3.6-35B-A3B 作为 Agent 大脑（Ollama 部署），Qwen3-ASR-0.6B 作为 ASR 转录引擎（仅 0.6B 参数）。通过 OpenVINO + Optimum-Intel 实现 INT8 量化和 GPU/NPU 异构加速，加速比达 2.8x。Skill 封装了 3 个 Function Calling 工具函数，支持 52 种语言和 22 种中文方言识别，输出格式包括纯文本/JSON/SRT/VTT 字幕。完全本地离线运行，数据不出机。适用于会议记录、采访转录、字幕生成等场景。
> ```

---

### 04 AI 模型说明

```
本作品使用两层 AI 模型协同工作：

1. Agent 大脑：Qwen3.6-35B-A3B
   - 角色：理解用户自然语言意图，决策是否调用 ASR 工具及调用参数
   - 部署方式：通过 Ollama 在本地运行（GGUF 量化格式，约 21GB）
   - 核心能力：原生 Function Calling / Tool Use 支持，无需微调即可调度自定义工具
   - 参数规格：MoE 架构，总参数 35B，激活参数 3B（符合 ≤35B 要求）

2. ASR 引擎：Qwen3-ASR-0.6B
   - 角色：执行实际的音频→文字转录任务
   - 参数量：0.6B（INT8 量化后约 0.6GB）
   - 支持语言：52 种语言 + 22 种中文方言
   - 推理框架：Transformers（默认）/ OpenVINO（可选加速）
   - 来源：阿里云通义千问团队开源（Apache-2.0 许可）
   
两个模型均运行在 Localhost 本地环境，满足比赛的纯本地运行要求。
```

---

## 三、快速填写清单（复制粘贴版）

### Skills 中心表单

| # | 字段 | 直接复制粘贴 👇 |
|---|------|---------------|
| 1 | 英文名称 | `asr-transcriber` |
| 2 | 展示名称 | `ASR 语音转文字助手` |
| 3 | 描述 | `本地离线语音转文字 Agent Skill。基于 Qwen3-ASR-0.6B 模型（仅 0.6B 参数），支持 52 种语言和 22 种中文方言识别。通过 Ollama + Qwen3.6-35B-A3B Agent 大脑实现 Function Calling 智能调度，利用 OpenVINO 实现 Intel AI PC GPU/NPU 异构加速。适用于会议记录、采访转录、字幕生成等场景。完全本地运行，数据不出机。` |
| 4 | License | `Apache-2.0` |
| 5 | 自定义标签 | `AIPC,语音转文字,ASR,OpenVINO,Qwen,Ollama,本地离线,Intel,transcription,speech-to-text,中文方言,Agent Skills` |

### 比赛表单

| # | 字段 | 直接复制粘贴 👇 |
|---|------|---------------|
| 1 | **作品名称** | `ASR Transcriber — Intel AI PC 本地语音转文字 Agent Skill` |
| 2 | **作品简介** | 见上方 03 区域完整文本（推荐用精简版） |
| 3 | **AI模型说明** | 见上方 04 区域完整文本 |

---

## 四、注意事项

1. **来源地址**：如果你没有把代码推到 GitHub/Gitee，可以暂时留空或填写 GitCode 等平台地址
2. **图标**：建议上传一个麦克风或音频波形的图标（可以用 AI 生成一个简单的）
3. **Skill 类型**：根据下拉菜单的实际选项选择最接近的类别（可能是"工具"、"音频处理"、"Agent Skill"等）
4. **自定义标签**：一定要包含 `AIPC` 和 `Intel` 标签，这是比赛识别的关键词
5. **作品名称**控制在 **10-30 字**，**作品简介**控制在 **200-300 字**，不要超太多
