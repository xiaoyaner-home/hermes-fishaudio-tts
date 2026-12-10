<div align="center">

<img src="docs/images/banner-b.zh-CN.jpg" alt="餐馆后厨里，机器人厨师把点单塞进鱼形收音机，暖色声波流出：插上就能开口，厨房一根线不改" width="100%">

# 🐟 Hermes Fish Audio TTS

**让 Hermes 用 Fish Audio 开口说话：用你自己克隆的声音，或任意公开音色。装个插件就行，Hermes 核心一行不改。**

[English](README.md) · 简体中文

[![check](https://github.com/xiaoyaner-home/hermes-fishaudio-tts/actions/workflows/check.yml/badge.svg)](https://github.com/xiaoyaner-home/hermes-fishaudio-tts/actions/workflows/check.yml) [![Hermes plugin](https://img.shields.io/badge/Hermes-TTS%20plugin-5b3cc4)](https://github.com/NousResearch/hermes-agent) [![Version](https://img.shields.io/badge/version-0.2.1-blue)](CHANGELOG.md) [![Python](https://img.shields.io/badge/python-3.10%2B-3776ab)](pyproject.toml) [![Runtime deps](https://img.shields.io/badge/runtime%20deps-none-brightgreen)](pyproject.toml) [![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg)](LICENSE)

</div>

## ✨ 亮点

- 🔌 **走官方接口，不打补丁**：通过 Hermes 公开的 `register_tts_provider()` 注册成语音后端（TTS provider，即“把文字变成语音的那一环”）。不 monkey patch（运行时偷换函数），不改 Hermes 任何文件，Hermes 升级也不打架。
- 🎙️ **自己的声音，或任何声音**：`reference_id` 填你在 Fish Audio 上克隆的音色，或公开音色库里任意一个模型。
- 🌊 **为流式准备好了**：除了正常合成到文件，还提供 `stream()`，Fish Audio 边返回、插件边往外吐音频字节。
- 💬 **能发语音条**：声明了“语音兼容”，在支持语音消息的平台上，Hermes 可以直接把回复发成语音条。
- 🪶 **零运行时依赖**：只用 Python 标准库，装在 Hermes 旁边不用再装别的包。
- 🛡️ **凭据安全**：工具调用里带的多余参数改不了鉴权头、接口地址和模型；报错文本先脱敏再交给 Hermes。

## 🎧 先听一下

下面两段都是这个插件生成的，文本是随手写的演示句：

| 音频 | 音色 | 文本 |
|---|---|---|
| [▶ sample-zh.mp3](https://github.com/xiaoyaner-home/hermes-fishaudio-tts/raw/main/docs/audio/sample-zh.mp3)（12 秒） | Fish Audio 默认音色（没填 `reference_id`） | *“你好，这是一段由 Hermes 的 Fish Audio 插件生成的示例语音…”* |
| [▶ sample-en.mp3](https://github.com/xiaoyaner-home/hermes-fishaudio-tts/raw/main/docs/audio/sample-en.mp3)（10 秒） | “Sarah”，Fish Audio 官方发布在公开音色库里的英文女声 | *“Hi! I'm a sample voice from the Fish Audio public library…”* |

两段都用 `s2.1-pro-free` 模型，MP3 128 kbps，没做任何后期。

## 🚀 三步上手

**1. 安装并启用插件**

```bash
hermes plugins install xiaoyaner-home/hermes-fishaudio-tts
hermes plugins enable fishaudio-tts
```

**2. 填 API Key**：写进当前 Hermes profile 的 `.env`（在 [fish.audio/app/api-keys](https://fish.audio/app/api-keys) 创建）：

```env
FISH_AUDIO_API_KEY=your_key_here
```

**3. 选用这个语音后端**：在 `hermes tools` 里选 Fish Audio，或者直接写 `config.yaml`：

```yaml
tts:
  provider: fishaudio
  fishaudio:
    model: s2.1-pro-free
    reference_id: your_fish_voice_id   # 可选；不填就用默认音色
```

重启 Hermes gateway（或开一个新的 CLI 会话），然后直接说：

```text
把这句话读出来：早上好，今天的日程是这样的。
```

Hermes 照常调用自带的 `text_to_speech` 工具，插件负责生成音频文件，Hermes 再照常发出去。

> [!TIP]
> **想用克隆的声音**：在 [fish.audio](https://fish.audio/) 上克隆或挑一个音色，从音色页面网址里复制它的模型 ID，填进 `tts.fishaudio.reference_id`。克隆这一步在 Fish Audio 上完成，插件只负责把 ID 带过去。

## ⚙️ 配置

行为设置都写在 `config.yaml` 的 `tts.fishaudio` 下；只有 API Key 放 `.env`。没有默认值的项，你不填就不发，由 Fish Audio 用它自己的默认值。

| 配置项 | 默认值 | 作用 |
|---|---|---|
| `model` | `s2.1-pro-free` | Fish Audio 模型：`s2.1-pro-free`、`s2.1-pro`、`s2-pro`（别名 `model_id`） |
| `reference_id` | — | 用哪个音色：克隆音色或公开音色的 ID（别名 `voice`、`voice_id`） |
| `temperature` | `0.7` | 采样温度，越高越有变化 |
| `top_p` | `0.7` | 核采样 |
| `sample_rate` | `44100` | 输出采样率（Hz） |
| `mp3_bitrate` | `128` | MP3 码率（kbps） |
| `opus_bitrate` | — | Opus 码率 |
| `speed` | — | 语速倍率（作为 `prosody.speed` 发送） |
| `volume` | — | 音量调整（作为 `prosody.volume` 发送） |
| `normalize_loudness` | — | 响度归一化（作为 `prosody.normalize_loudness` 发送） |
| `normalize` | — | Fish Audio 的文本规范化 |
| `chunk_length` | — | Fish Audio 的文本分段长度 |
| `latency` | — | Fish Audio 的延迟模式 |
| `language` | — | 语言提示 |
| `timeout` | `120` | HTTP 超时秒数（别名 `timeout_seconds`） |
| `api_base` | `https://api.fish.audio` | 兼容 Fish 的接口地址（别名 `base_url`、`endpoint`） |
| `chunk_size` | `8192` | `stream()` 每块吐出的字节数 |

| 环境变量 | 必填 | 说明 |
|---|---|---|
| `FISH_AUDIO_API_KEY` | 是 | 也认 `FISH_API_KEY` 作为兜底 |

> [!NOTE]
> **输出格式由 Hermes 决定，插件里没有这个开关。** Hermes 要的文件扩展名（或 `tts.output_format`，默认 `mp3`）决定输出 `mp3`、`wav`、`pcm` 还是 `opus`，`ogg` 会按 `opus` 处理。在 `tts.fishaudio` 下写 `format` 不起作用。

## 🔒 安全与数据流

```mermaid
flowchart LR
  A[Hermes text_to_speech] -->|文本 + 设置| P[fishaudio-tts 插件]
  P -->|HTTPS POST /v1/tts，带 Bearer Key| F[(Fish Audio API)]
  F -->|音频字节| P
  P -->|写文件| O[Hermes 指定的路径]
```

- **会发出去的**：要朗读的文本、音色 ID 和上表里的设置，带着你的 API Key 经 HTTPS 发到 `api.fish.audio`（或你配的 `api_base`）。仅此而已，没有任何遥测。
- **留在本地的**：Hermes 要的那个音频文件，写在 Hermes 指定的路径。插件自己不留缓存、日志或副本。
- **防护**：工具调用里带的多余参数改不了 `api_key`、`authorization`、`headers`、`api_base`/`base_url`/`endpoint` 和 `model`。接口报错只截取前 500 个字符，其中的 API Key 和你配置的音色 ID 会被替换成 `[redacted]`。
- 别把 `FISH_AUDIO_API_KEY` 或私人声音样本提交进仓库。发现安全问题请私下报告，见 [SECURITY.md](SECURITY.md)。

## ❓ 常见问题

<details>
<summary><b>能实时流式播放到 Discord 语音频道吗？</b></summary>

暂时不能。插件实现了 `TTSProvider.stream()`，音频到一块吐一块；但 Hermes 标准的 `text_to_speech` 流程还是先写完整个文件再发送。真正的边收边播需要 Hermes 核心里有一个通用的流式消费方，这个插件刻意不去改 gateway 来假装支持。
</details>

<details>
<summary><b>脚本里跑 <code>hermes plugins install … --enable</code>，插件还是没启用？</b></summary>

在非交互的终端里，Hermes 会装好插件但跳过启用这一步。装完再跑一次 `hermes plugins enable fishaudio-tts`，然后重启 gateway。
</details>

<details>
<summary><b>已经写了 <code>tts.provider: fishaudio</code>，Hermes 还是用别的声音？</b></summary>

查三件事：`hermes plugins list` 里 `fishaudio-tts` 是不是 enabled；`FISH_AUDIO_API_KEY` 是不是写在**当前 profile** 的 `.env` 里（没有 Key 时插件会报告自己不可用）；改完配置后有没有重启 gateway 或开新会话。
</details>

<details>
<summary><b>支持哪些 Hermes 版本？</b></summary>

有原生 TTS 插件接口的 Hermes 都行，也就是 v0.19 及以后。CI 跑的是 Hermes v0.20；2026 年 11 月在 Hermes v0.23 上又复核过安装、启用、`hermes plugins validate` 和测试套件。详见下面的兼容表。
</details>

<details>
<summary><b><code>hermes plugins validate</code> 为什么有一条警告？</b></summary>

插件通过 `tools.tts_tool._load_tts_config` 读取你的 `tts:` 配置，这个函数目前还不是公开的插件接口。下表里的版本都能正常用；如果以后哪个 Hermes 版本把它挪走了，插件会退回默认值，不会崩。
</details>

<details>
<summary><b>和别的 Hermes Fish Audio 插件有什么区别？</b></summary>

[poogas/hermes-fish-tts-plugin](https://github.com/poogas/hermes-fish-tts-plugin) 是更早的一个接入方案，靠运行时替换 Hermes 函数实现。本项目是独立实现，只用官方的原生 TTS 插件接口。
</details>

## 🧩 兼容性

| 插件版本 | Hermes 版本 | 安装方式 | 状态 |
|---|---|---|---|
| `0.2.1` | v0.20.0（`v2026.8.3`），兼容 v0.19.x；已在 v0.23 复核 | `hermes plugins install`、拷贝目录，或 pip 入口点 `hermes_agent.plugins` | ✅ 支持：注册、调度、语音兼容标记和真实 MP3 合成都验证过 |
| `0.2.0` | v0.19.1（`v2026.7.30`） | 同上 | 维护基线 |
| `0.1.x` | v0.18 | 拷贝目录 | 旧版，建议升级 |

## 🛠️ 开发

```bash
git clone https://github.com/NousResearch/hermes-agent.git
git clone https://github.com/xiaoyaner-home/hermes-fishaudio-tts.git
cd hermes-fishaudio-tts
python -m pip install pytest pyyaml
PYTHONPATH=../hermes-agent python -m pytest
```

公开 CI 在 Python 3.10 和 3.12 上、对着固定版本的 Hermes 跑测试，不带任何凭据。真实接口冒烟测试要 Key、会产生计费请求，所以由维护者在每次发版前、在一次性的 `HERMES_HOME` 里跑，不碰正在用的 `tts.provider`。

```text
├── __init__.py              # register(ctx) → ctx.register_tts_provider(...)
├── provider.py              # FishAudioTTSProvider
├── hermes_fishaudio_tts/    # pip 入口点包
├── plugin.yaml              # Hermes 插件清单
├── examples/config.yaml
├── docs/                    # 横幅图和试听音频
└── tests/
```

## 📄 许可证

MIT © 2026 Xiaoyaner。Fish Audio 是其所有者的商标；本项目是独立的社区插件。
