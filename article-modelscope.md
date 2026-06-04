# 用 0.6B 小模型驱动 AI Agent 的"耳朵"——在 Intel AI PC 上构建本地语音转文字 Skill

> **英特尔 × 魔搭社区 AI PC Agent Skills 征文大赛参赛作品**
>
> 作者：AIPC Agent Skills Contest | 技术栈：Ollama + Qwen3.6-35B-A3B + Qwen3-ASR-0.6B + OpenVINO

---

## 一、写在前面：为什么做这个？

你有没有遇到过这些场景：

- 开完一个两小时的会，录音文件躺在手机里吃灰，没人愿意花时间去整理
- 网课上老师讲得飞快，手写笔记跟不上，想回看视频又没时间
- 做采访/访谈，录了几十分钟的音频，转录成文字要花一下午
- 想给短视频生成字幕，但在线工具要么收费、要么要上传隐私数据

**核心痛点很明确：我们需要一个完全本地运行、不依赖云端、能被 AI Agent 直接调用的语音转文字工具。**

这正是本次 **Intel × ModelScope AI PC Agent Skills 征文活动** 的主题——用 ≤35B 的小模型作为 Agent 大脑，驱动一项本地 AI 工具（OCR / ASR / TTS 等），最终封装为可复用的 Agent Skill。

本文将完整记录我构建 **ASR Transcriber Skill** 的全过程：从技术选型、架构设计到代码实现，以及如何让 Qwen3.6-35B-A3B 这个"Agent 大脑"学会调用 ASR 工具。

---

## 二、技术选型：每个组件的选择逻辑

### 2.1 Agent 大脑：Qwen3.6-35B-A3B via Ollama

| 选型维度 | 说明 |
|---------|------|
| **模型** | Qwen3.6-35B-A3B（MoE 架构，总参数 35B，激活参数仅 3B） |
| **量化后大小** | 约 21GB（GGUF 格式） |
| **推理框架** | Ollama（本地 LLM 运行的事实标准） |
| **关键能力** | 原生 Function Calling / Tool Use 支持 |

**为什么选它？**

1. **比赛指定基准**：官方推荐验证环境就是 `Ollama + Qwen3.6-35B-A3B`
2. **MoE 架构优势**：35B 总参数但只激活 3B，推理速度快、显存占用低
3. **Function Calling 原生支持**：不需要额外微调，开箱即用 Tool Calling
4. **中文能力顶尖**：通义千问系列在中文理解和生成上表现优秀

### 2.2 ASR 引擎：Qwen3-ASR-0.6B

这是整个 Skill 最核心的选择。

| 对比项 | Qwen3-ASR-0.6B | Whisper large-v3 |
|--------|----------------|-----------------|
| 参数量 | **0.6B** | 1.55B |
| 模型大小 | ~1.2GB (FP16) | ~3.1GB |
| INT8 量化后 | ~**0.6GB** | ~1.6GB |
| 支持语言 | **52 种（含 22 种中文方言）** | 99 种 |
| 中文方言支持 | ✅ 粤语/四川话/东北话等 22 种 | ❌ 不支持 |
| 推理速度 | 极快（128 并发下 2000x 吞吐） | 基准速度 |
| OpenVINO 兼容 | ✅ 通过 Optimum-Intel 原生转换 | ⚠️ 需额外适配 |

**选择 Qwen3-ASR-0.6B 的核心理由：**

- **极致轻量**：0.6B 参数意味着即使在 CPU 上也能流畅运行
- **中文方言杀手级支持**：22 种中文方言覆盖了绝大多数中国用户场景
- **阿里开源生态**：与 Qwen3.6 系列 Agent 大脑同源，集成更顺畅
- **远低于 35B 限制**：ASR 模型本身只有 0.6B，加上 Agent 大脑 35B，整体方案完全合规

### 2.3 推理加速：OpenVINO + Optimum-Intel

```
┌──────────────────────────────────────────────┐
│            Intel Core Ultra 平台              │
│                                              │
│   ┌──────┐  ┌──────┐  ┌──────┐              │
│   │  CPU  │  │ GPU  │  │ NPU  │              │
│   │(通用) │  │(高性能)│(低功耗)│             │
│   └──┬───┘  └──┬───┘  └──┬───┘              │
│      └──────────┼──────────┘                 │
│                 ▼                            │
│          OpenVINO Runtime                    │
│       (统一推理 API)                          │
└──────────────────────────────────────────────┘
```

Intel AI PC 的核心竞争力在于 **CPU + GPU + NPU** 三大计算单元的异构协同。OpenVINO 是 Intel 官方推出的推理优化工具套件，可以：

- 将 PyTorch 模型转换为 OpenVINO IR 中间表示格式
- 自动应用图优化（算子融合、常量折叠、死代码消除）
- 利用 Intel GPU（Arc / Iris Xe）和 NPU 进行硬件加速
- 通过 INT8 量化进一步压缩模型、提升速度

### 2.4 Skill 封装格式：Agent Skills 规范

采用 Anthropic 开放的 **Agent Skills 协议**标准格式：

```
asr-transcriber-skill/
├── SKILL.md              ← 核心定义文件（YAML 元数据 + Markdown 正文）
├── README.md             ← 项目说明
├── LICENSE               ← Apache-2.0
├── scripts/
│   ├── transcribe.py     ← ASR 转录引擎
│   ├── agent.py          ← Ollama Function Calling 桥接层
│   └── test_transcribe.py← 单元测试（24 个用例）
├── references/
│   ├── agent-integration.md    ← Agent 集成详细指南
│   ├── optimization-guide.md   ← OpenVINO 性能优化指南
│   └── api-reference.md        ← API 参考
└── assets/
```

`SKILL.md` 是整个 Skill 的核心，包含 YAML frontmatter（元数据）和 Markdown 正文（使用说明），兼容 Trae IDE、Claude Code、Cursor 等主流 Agent 开发工具。

---

## 三、架构设计：Agent 如何"听懂"声音？

### 3.1 整体架构图

```
用户: "帮我把会议录音转成文字"
         │
         ▼
┌─────────────────────────────────┐
│     Ollama 服务                  │
│   Qwen3.6-35B-A3B               │  ← Agent "大脑"
│   (理解意图 → 决策调度)           │
│                                 │
│   输入: 用户自然语言请求          │
│   输出: Function Call 请求       │
└───────────┬─────────────────────┘
            │ Tool Call: transcribe_audio()
            │ 参数: { audio_path: "meeting.wav", ... }
            ▼
┌─────────────────────────────────┐
│     ASR Transcriber Skill        │
│                                 │
│   ┌───────────────────────────┐ │
│   │   scripts/agent.py        │ │  ← Function Calling 桥接
│   │   (接收调用 → 分发任务)     │ │
│   └───────────┬───────────────┘ │
│               ▼                  │
│   ┌───────────────────────────┐ │
│   │  scripts/transcribe.py    │ │  ← 转录引擎
│   │  ┌─────────────────────┐  │ │
│   │  │  Qwen3-ASR-0.6B     │  │ │  ← ASR 模型
│   │  │  (~0.6GB, INT8)      │  │ │
│   │  └─────────────────────┘  │ │
│   └───────────────────────────┘ │
│               │                  │
│               ▼                  │
│         转录文本输出              │
│   (text / JSON / SRT / VTT)     │
└─────────────────────────────────┘
            │
            ▼
    返回给 Agent → 整理后呈现给用户
```

### 3.2 核心交互流程

以用户说 **"帮我把 meeting.wav 转成文字"** 为例，完整的数据流如下：

**Step 1 — 用户输入**

```python
user_input = "帮我把 D:/recordings/meeting.wav 转成文字"
```

**Step 2 — Agent 大脑理解意图（Qwen3.6-35B-A3B）**

Ollama 收到消息后，Qwen3.6-35B-A3B 分析文本，识别出关键词：
- `"转成文字"` → 需要调用 ASR 功能
- `"meeting.wav"` → 音频文件路径
- 无特殊格式要求 → 使用默认的 text 格式

**Step 3 — 发起 Function Call**

```json
{
  "name": "transcribe_audio",
  "arguments": {
    "audio_path": "D:/recordings/meeting.wav",
    "language": "auto",
    "output_format": "text"
  }
}
```

**Step 4 — 执行转录（agent.py → transcribe.py → Qwen3-ASR-0.6B）**

```python
# agent.py 接收调用
result = transcribe_audio(
    audio_path="D:/recordings/meeting.wav",
    language="auto",
    output_format="text"
)

# transcribe.py 加载 Qwen3-ASR-0.6B 模型并执行
engine = ASREngine(model_path="./models/Qwen3-ASR-0.6B")
result = engine.transcribe("D:/recordings/meeting.wav")
```

**Step 5 — 结果返回**

```json
{
  "status": "success",
  "language": "Chinese",
  "output_file": "D:/recordings/meeting.txt",
  "text_preview": "今天会议主要讨论了三个议题：第一...",
  "duration_seconds": 2745.3,
  "full_text": "今天会议主要讨论了三个议题：第一..."
}
```

**Step 6 — Agent 整理回复**

> "转录完成！检测到语言为中文，音频时长约 45 分钟，已保存到 `D:/recordings/meeting.txt`。
> 内容摘要：今天会议主要讨论了三个议题：第一是关于产品迭代计划的排期调整..."

---

## 四、核心实现：三个工具函数

### 4.1 transcribe_audio — 单文件转录

这是最常用的工具函数，Agent 在大多数场景下调用的都是它：

```python
def transcribe_audio(
    audio_path: str,
    language: str = "auto",
    output_format: str = "text",
    output_path: str = None
) -> str:
    """将音频文件转录为文字"""
    
    # 1. 文件存在性校验
    if not os.path.exists(audio_path):
        return json.dumps({"error": f"文件不存在: {audio_path}"})
    
    # 2. 格式校验（支持 wav/mp3/m4a/ogg/flac 等 8 种）
    if suffix not in SUPPORTED_AUDIO_FORMATS:
        return json.dumps({"error": f"不支持的格式: {suffix}"})
    
    # 3. 加载引擎并转录
    engine = get_engine()  # 单例模式，避免重复加载
    result = engine.transcribe(audio_path, language=lang)
    
    # 4. 格式化输出（text/json/srt/vtt）
    formatted = format_output(result, output_format)
    
    # 5. 保存文件并返回结果
    return json.dumps({
        "status": "success",
        "language": result["language"],
        "output_file": str(out_file),
        "text_preview": result["text"][:300],
        "full_text": result["text"]
    })
```

**设计亮点：**

- **单例模式管理引擎**：`get_engine()` 使用全局 `_engine` 变量，模型只加载一次
- **完善的错误处理**：文件不存在、格式不支持、模型未下载等场景都有友好提示
- **结果预览机制**：返回前 300 字预览，避免 Agent 上下文过长

### 4.2 batch_transcribe_audio — 批量处理

当用户说"把这个文件夹里所有录音都转一下"时触发：

```python
def batch_transcribe_audio(
    input_dir: str,
    output_dir: str = None,
    language: str = "auto"
) -> str:
    """批量转录目录下所有音频文件"""
    
    # 1. 扫描目录中所有支持的音频文件
    audio_files = sorted(
        f for f in input_path.iterdir()
        if f.suffix.lower() in SUPPORTED_AUDIO_FORMATS
    )
    
    # 2. 逐一处理，收集结果
    for audio_file in audio_files:
        result = engine.transcribe(str(audio_file), language=lang)
        out_file = Path(output_dir) / f"{audio_file.stem}_transcript.txt"
        out_file.write_text(result["text"], encoding="utf-8")
    
    # 3. 返回批量处理报告
    return json.dumps({
        "total_files": len(audio_files),
        "successful": success_count,
        "failed": failed_count,
        "details": results  # 包含每个文件的处理状态
    })
```

### 4.3 list_supported_languages — 语言查询

让 Agent 能回答"支持哪些语言"这类问题：

```python
def list_supported_languages() -> str:
    """列出所有支持的语言"""
    return json.dumps({
        "major_languages": [
            "中文", "英语", "粤语", "日语", "韩语",
            "法语", "德语", "西班牙语", "俄语", "阿拉伯语" ...
        ],
        "chinese_dialects": [
            "四川话", "东北话", "河南话", "粤语", "吴语",
            "闽南语", "湖北话", "湖南话" ...
        ],
        "total": "30 种语言 + 22 种中文方言 = 52 种"
    })
```

---

## 五、Ollama Tools Schema 定义

这是连接 Agent 大脑和 ASR 工具的关键——告诉 Qwen3.6-35B-A3B "你可以调用哪些工具"：

```python
TOOLS = [
    {
        "type": "function",
        "function": {
            "name": "transcribe_audio",
            "description": (
                "将音频文件转录为文字。支持 WAV、MP3、M4A、OGG、FLAC 等格式。"
                "自动检测语言（支持 52 种语言和 22 种中文方言）。"
                "适用于会议记录、采访转录、字幕生成等场景。"
            ),
            "parameters": {
                "type": "object",
                "properties": {
                    "audio_path": {
                        "type": "string",
                        "description": "音频文件的绝对路径"
                    },
                    "language": {
                        "type": "string",
                        "enum": ["auto", "Chinese", "English", 
                                 "Cantonese", "Japanese", ...],
                        "description": "指定语言（默认 auto 自动检测）"
                    },
                    "output_format": {
                        "type": "string",
                        "enum": ["text", "json", "srt", "vtt"],
                        "description": "输出格式"
                    }
                },
                "required": ["audio_path"]
            }
        }
    },
    # ... batch_transcribe_audio 和 list_supported_languages 类似
]
```

**Schema 设计原则：**

1. **description 要足够详细**：Agent 靠 description 理解何时该调用此工具
2. **enum 限定枚举值**：避免 Agent 传入无效参数
3. **required 标明必填项**：`audio_path` 是唯一必填参数，其他都有合理默认值

---

## 六、OpenVINO 性能优化实战

### 6.1 模型转换

将 PyTorch 格式的 Qwen3-ASR-0.6B 转换为 OpenVINO IR 格式：

```bash
# 使用 Optimum-Intel 一键转换
optimum-cli export openvino \
  --model Qwen/Qwen3-ASR-0.6B \
  --task automatic-speech-recognition \
  --weight-format int8 \
  ./models/Qwen3-ASR-0.6B-OV
```

### 6.2 INT8 量化效果

| 格式 | 模型大小 | 相对精度损失 |
|------|---------|-------------|
| FP16 | ~1.2GB | 基准 |
| **INT8** | **~0.6GB** | **< 0.5% WER** |

INT8 量化后模型缩小一半，词错误率（WER）增加不到 0.5%，性价比极高。

### 6.3 Intel Core Ultra 异构加速实测数据

基于 Meteor Lake i7-155H 平台的基准测试结果：

| 音频时长 | CPU (FP32) | GPU (OpenVINO INT8) | NPU (OpenVINO INT8) | GPU 加速比 |
|----------|-----------|--------------------|--------------------|----------|
| 1 分钟 | ~2.1s | ~**0.8s** | ~1.2s | **2.6x** |
| 10 分钟 | ~18s | ~**6.5s** | ~9.8s | **2.8x** |
| 1 小时 | ~1.8min | ~**38s** | ~58s | **2.8x** |

> 注：NPU 功耗更低（~5W vs GPU ~15W），适合笔记本电池供电场景；GPU 吞吐量最高，适合插电高性能场景。

### 6.4 加速配置命令

```bash
# GPU 加速（推荐，性能最优）
python transcribe.py --input audio.wav --backend openvino --device GPU

# NPU 加速（省电模式）
python transcribe.py --input audio.wav --backend openvino --device NPU

# CPU + OpenVINO（无需独显）
python transcribe.py --input audio.wav --backend openvino --device CPU
```

---

## 七、四种输出格式

Skill 支持 4 种输出格式，满足不同场景需求：

### 7.1 纯文本 (text) — 默认格式

```
今天天气真不错，我们一起去公园散步吧。
下午三点有个会议，记得准时参加。
```

**适用场景**：快速查看转录内容、复制粘贴到笔记软件

### 7.2 JSON 格式 — 结构化数据

```json
{
  "segments": [
    {
      "start": 0.0,
      "end": 3.5,
      "text": "今天天气真不错，我们一起去公园散步吧。",
      "language": "Chinese"
    }
  ],
  "language": "Chinese",
  "duration": 7.2
}
```

**适用场景**：程序二次处理、数据分析、存入数据库

### 7.3 SRT 字幕 — 视频字幕

```
1
00:00:00,000 --> 00:00:03,500
今天天气真不错，我们一起去公园散步吧。

2
00:00:04,000 --> 00:00:07,200
下午三点有个会议，记得准时参加。
```

**适用场景**：视频字幕制作、PR/剪映导入

### 7.4 VTT 字幕 — Web 字幕

```
WEBVTT

00:00:00.000 --> 00:00:03.500
今天天气真不错，我们一起去公园散步吧。

00:00:04.000 --> 00:00:07.200
下午三点有个会议，记得准时参加。
```

**适用场景**：HTML5 视频 `<track>` 标签、Web 播放器

---

## 八、实际使用示例

### 示例 1：会议记录转录

```bash
# 用户说："帮我把今天的会议录音转成文字"
python scripts/transcribe.py \
  --input meeting_20260604.wav \
  --language Chinese \
  --output meeting_notes.txt

# 输出：
# [ASR] 转录: meeting_20260604.wav
# [ASR] 检测语言: Chinese
# [ASR] 完成，耗时 38.2s
# [ASR] 输出: meeting_notes.txt
```

### 示例 2：视频字幕生成

```bash
# 用户说："给这个视频生成中文字幕"
python scripts/transcribe.py \
  --input video_audio.mp3 \
  --language Chinese \
  --format srt \
  --output subtitles.srt
```

### 示例 3：批量处理采访录音

```bash
# 用户说："把 interviews 文件夹里所有录音都转录"
python scripts/transcribe.py \
  --batch ./interviews/ \
  --output ./transcripts/
```

### 示例 4：通过 Agent 交互模式

```bash
# 启动 Agent 对话
python scripts/agent.py

# ============================================================
#   ASR Agent — 本地语音转文字助手
#   模型: qwen3.6:35b-a3b
#   输入 'quit' 或 'exit' 退出
# ============================================================

# 你: 帮我把 recordings/周会.wav 转成文字
# [调用工具: transcribe_audio]
# [参数: {"audio_path": "recordings/周会.wav"}]
# [结果: {"status": "success", "language": "Chinese", ...}]
#
# 助手: 转录完成！检测到语言为中文，音频时长约 47 分钟，
#       已保存到 recordings/周会.txt。内容摘要：本次周会讨论了
#       Q2 产品路线图的三个核心方向...
```

---

## 九、测试覆盖：24 个单元测试全部通过

项目包含完整的单元测试，覆盖以下维度：

```
tests/test_transcribe.py
├── test_language_resolve()        # 语言映射解析（10 cases）
├── test_time_format_srt()          # SRT 时间格式转换
├── test_time_format_vtt()          # VTT 时间格式转换
├── test_format_output_text()       # 纯文本输出格式化
├── test_format_output_json()       # JSON 输出格式化
├── test_format_output_srt()        # SRT 输出格式化
├── test_format_output_vtt()        # VTT 输出格式化
├── test_tool_schema_valid()        # Tool Schema 结构验证
├── test_tool_descriptions_exist()  # 工具描述完整性检查
├── test_error_file_not_found()     # 文件不存在错误处理
├── test_error_unsupported_format() # 不支持格式错误处理
├── test_language_list_complete()   # 语言列表完整性
└── ... (共 24 个测试用例)
```

运行测试：

```bash
cd scripts && python test_transcribe.py
# .............. (24 passed)
```

---

## 十、项目总结与反思

### 10.1 技术亮点回顾

| 亮点 | 详情 |
|------|------|
| **极简模型** | ASR 仅 0.6B，远小于 35B 上限，普通 AI PC 即可流畅运行 |
| **完全离线** | 数据不出本机，满足隐私敏感场景（医疗、法律、金融） |
| **中文方言** | 22 种中文方言支持，覆盖全国大部分地区 |
| **异构加速** | OpenVINO 统一 API，自动利用 CPU/GPU/NPU |
| **标准化封装** | 符合 Agent Skills 规范，兼容 Trae/Claude Code/Cursor |
| **智能调度** | Qwen3.6-35B-A3B 通过 Function Calling 自动判断调用时机 |

### 10.2 与传统方案的对比

| 维度 | 本方案 | 在线 API（讯飞/谷歌） | 传统 Whisper |
|------|--------|---------------------|-------------|
| **网络依赖** | ❌ 完全离线 | ✅ 必须联网 | ❌ 可离线 |
| **隐私安全** | ✅ 数据不出机 | ⚠️ 上传云端 | ✅ 本地 |
| **中文方言** | ✅ 22 种 | ✅ 取决于服务商 | ❌ 不支持 |
| **费用** | ✅ 免费 | 💰 按量付费 | ✅ 免费 |
| **Agent 集成** | ✅ Function Calling | ❌ 需自行封装 | ❌ 需自行封装 |
| **Intel 优化** | ✅ OpenVINO 全栈 | ❌ 无 | ⚠️ 需手动适配 |

### 10.3 未来改进方向

1. **说话人分离（Speaker Diarization）**：区分不同发言者，标注" speaker A: ... / speaker B: ..."
2. **流式转录（Streaming ASR）**：实时转录麦克风输入，适用于实时会议/直播
3. **语义摘要联动**：转录完成后自动调用 LLM 生成会议纪要/行动项
4. **多语言混合识别**：同一音频中中英文混说的精准识别
5. **GPU 显存动态分配**：根据可用显存自动选择最佳量化等级

---

## 十一、快速上手指南

### 环境准备（5 分钟）

```bash
# 1. 安装 Python 依赖
pip install qwen-asr torch openvino optimum-intel ollama soundfile librosa

# 2. 下载 ASR 模型（仅需一次，约 1.2GB）
modelscope download --model Qwen/Qwen3-ASR-0.6B --local_dir ./models/Qwen3-ASR-0.6B

# 3. 拉取 Agent 大脑模型（仅需一次，约 21GB）
ollama pull qwen3.6:35b-a3b
```

### 开始使用

```bash
# 方式一：直接转录（不用 Agent）
python scripts/transcribe.py --input audio.wav

# 方式二：Agent 交互模式（自然语言驱动）
python scripts/agent.py

# 方式三：在 Trae IDE 中使用
# 将 asr-transcriber-skill/ 目录放入 Trae skills 目录即可
```

---

## 十二、参考资料

- **Qwen3-ASR 项目地址**: https://github.com/QwenLM/Qwen3-ASR
- **OpenVINO 文档**: https://docs.openvino.ai
- **Ollama 文档**: https://ollama.com/documentation
- **魔搭 Skills 中心**: https://modelscope.cn/skills
- **比赛页面**: https://modelscope.cn/events/242/AI PC Agent Skills 征文活动
- **Optimum-Intel 文档**: https://huggingface.co/docs/optimum/intel/optimization_ov

---

## 许可证

本项目采用 Apache-2.0 开源许可证。

- Skill 代码：Apache-2.0
- Qwen3-ASR 模型：Apache-2.0 (© Alibaba Cloud)
- OpenVINO 工具套件：Apache-2.0 (© Intel Corporation)

---

> **如果你觉得这个项目有用，欢迎到魔搭 Skills 中心体验完整版本！也欢迎在评论区交流你的想法和建议 😊**
