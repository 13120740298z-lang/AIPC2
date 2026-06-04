# 🎙️ ASR Transcriber Skill — 本地离线语音转文字

> **Intel × ModelScope AI PC Agent Skills 征文大赛参赛作品**

一个完全本地运行的 Agent Skill，让 AI Agent 能将音频文件自动转录为文字。基于 Qwen3-ASR-0.6B 模型，支持 52 种语言和方言识别，通过 Ollama + Qwen3.6-35B-A3B 实现智能调度。

---

## ✨ 核心特性

| 特性 | 说明 |
|------|------|
| 🔒 **完全本地** | 模型仅 ~1.2GB，全程离线，数据不出机 |
| 🌍 **多语言** | 30 种语言 + 22 种中文方言 |
| ⚡ **高性能** | OpenVINO 加速，GPU/NPU 异构推理 |
| 🎯 **智能调度** | Qwen3.6-35B-A3B Agent 大脑自动理解意图 |
| 📦 **即插即用** | 标准 Agent Skills 格式，兼容 Claude Code、Trae、OpenClaw |
| 📝 **多格式输出** | 纯文本 / JSON / SRT / VTT 字幕 |

## 🏗️ 技术架构

```
用户: "帮我把会议录音转文字"
         │
         ▼
   Ollama + Qwen3.6-35B-A3B  (Agent 大脑)
         │ Function Calling
         ▼
   ASR Transcriber Skill
         │
         ├── agent.py      (Ollama Tool Calling 桥接)
         └── transcribe.py (Qwen3-ASR-0.6B 引擎)
              │
              ├── Transformers 后端
              └── OpenVINO 后端 (GPU/NPU 加速)
```

## 🚀 快速开始

### 1. 环境准备

```bash
# 安装依赖
pip install qwen-asr torch openvino optimum-intel ollama soundfile librosa

# 下载 ASR 模型（仅需一次）
pip install modelscope
modelscope download --model Qwen/Qwen3-ASR-0.6B --local_dir ./models/Qwen3-ASR-0.6B
```

### 2. 直接转录

```bash
cd scripts
python transcribe.py --input meeting.wav --language Chinese
python transcribe.py --input lecture.mp3 --format srt --output subtitles.srt
python transcribe.py --batch ./audio_files/ --output ./transcripts/
```

### 3. Agent 模式

```bash
# 启动 Ollama Agent 交互模式
python agent.py

# 或单次查询
python agent.py --query "帮我把 meeting.wav 转成文字"
```

### 4. 在 Trae / Claude Code 中使用

将整个 `asr-transcriber-skill/` 目录放入 IDE 的 skills 目录即可自动识别。

## 📋 项目结构

```
asr-transcriber-skill/
├── SKILL.md                          # 技能定义文件（核心）
├── README.md                         # 项目说明
├── LICENSE                           # Apache-2.0
├── scripts/
│   ├── transcribe.py                 # 核心转录引擎
│   ├── agent.py                      # Ollama Agent 桥接
│   └── test_transcribe.py            # 单元测试
├── references/
│   ├── agent-integration.md          # Agent 集成指南
│   ├── optimization-guide.md         # 性能优化指南
│   └── api-reference.md              # API 参考
└── assets/
    └── (示例音频等资源文件)
```

## 🧪 运行测试

```bash
cd scripts
python test_transcribe.py
# 或
pytest test_transcribe.py -v
```

## 📊 性能数据

基于 Intel Core Ultra (Meteor Lake) 实测：

| 音频时长 | CPU | GPU (OpenVINO) | NPU (OpenVINO) |
|----------|-----|-----------------|----------------|
| 1 分钟 | ~2.1s | ~0.8s | ~1.2s |
| 10 分钟 | ~18s | ~6.5s | ~9.8s |
| 1 小时 | ~1.8min | ~38s | ~58s |

## 🔗 相关链接

- 比赛页面: https://modelscope.cn/events/242
- Qwen3-ASR: https://github.com/QwenLM/Qwen3-ASR
- OpenVINO: https://docs.openvino.ai
- 魔搭 Skills 中心: https://modelscope.cn/skills

## 📄 许可

Apache-2.0 License
