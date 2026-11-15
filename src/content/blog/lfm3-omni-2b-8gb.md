---
title: '8GB 显卡就能跑！LFM3-Omni 2B 本地部署教程｜2.2B 一个模型吃下文本/图片/视频/音频，还能直接开口说话'
pubDate: 2026-11-15
tags: ['本地部署', '多模态', 'LFM3-Omni', 'llamacpp', 'TTS', 'ASR']
cover:
  lines: ['LFM3-Omni', '2B · 全模态']
  image: 'https://raw.githubusercontent.com/huihanglai/pic/pic/8GB显卡本地部署多模态AI.webp'
  cls: c3
  sub: '8GB 显存 · 本地运行'
---

大家好，这里是赛博实验室。今天分享 Liquid AI 的端侧全模态模型 **LFM3-Omni-2B** 的 Windows 本地部署教程。

它把平时要拼四条链子的活塞进了**一个 2.17B 的模型**里：输入可以是文本、图片、视频（连画面带声音一起看一起听）、16 kHz 音频，输出是文本和 **24 kHz 语音**。也就是说，ASR、视觉语言模型、LLM、TTS，本来四个模型轮流加载，现在只加载一个 1.02GB 的 Q4_K_M。

## 模型简介

- **来源**：Liquid AI 开源，LFM3 家族里第一个全模态模型
- **参数量**：2.17B（LFM3 主干 + LFM3 视觉编码器 + LFM3 因果音频编码器 + LiquidCodec 音频分词器）
- **输入**：文本、图片、带/不带音轨的视频、16 kHz 音频；图片和视频走原生分辨率，每 2×2 个 patch 压成一个语言 token
- **输出**：文本、24 kHz 语音，或者文本和语音交替
- **上下文**：32K token（输入 + 输出合计）
- **视频**：固定按 2 fps 抽帧，每段 4～384 帧，每两帧带时间戳
- **语音**：20 种语言/口音（含中文、英式/美式英语），音色 `female` / `male`
- **文本语言**：16 种，含中文、英文、日文、韩文、越南语、泰语等
- **采样**：文本用贪婪解码（temperature 0）；语音用 `audio_temperature=0.4`、`audio_repetition_penalty=1.2`，这两个值已经写进 GGUF
- **特点**：非推理模型，每个回答开头都是一个空的 `<think></think>`，不用开思考模式
- **协议**：LFM Open License v1.0，商用前先读一遍条款

## 测试环境

| 项目 | 配置 |
| --- | --- |
| 操作系统 | Windows 11 64-bit 家庭版 |
| 显卡 | NVIDIA RTX 2000 Ada Laptop GPU（8GB） |
| 处理器 | 13th Gen Intel Core i7-13700H |
| 内存 | 32GB DDR5 5600MHz |
| 存储 | NVMe SSD，预留 5GB 以上 

## 一、准备运行环境

**一键运行安装包**： https://pan.quark.cn/s/fef07a557785

下载压缩包，解压压缩包，得到以下目录结构：

```text
lfm3 Omni/
├── 启动.bat                 # 双击这个
├── config.json              # 后端/上下文/语音/视频参数
├── app/web/                 # 内置前端（纯静态，无依赖）
│   ├── index.html
│   ├── app.js
│   └── vendor/              # marked + DOMPurify，本地化的
├── bin/llama/               # llama.cpp，三套后端
│   ├── cuda/                # NVIDIA（驱动 ≥580 才走这条）
│   ├── vulkan/              # AMD / Intel / 其他
│   └── cpu/                 # 没独显时兜底
├── bin/ffmpeg/              # 视频抽帧、抽音轨用
├── models/                  # 两个 GGUF 放这里
├── tools/                   # run / stop / download-models / package
└── logs/                    # 引擎日志
```

目录里最好**不要有中文路径**

## 二、启动

双击 **`启动.bat`**，后面全自动：

1. 检查两个 GGUF 是否存在、大小对不对，缺了就调 `download-models.ps1` 补；
2. 挑后端：有 `nvidia-smi` 且驱动主版本 ≥580 就先试 **CUDA**，失败或没有就退 **Vulkan**，再不行退 **CPU**；
3. 用 `llama-server --list-devices` 选显存最大的那块卡（Vulkan 下会优先独显，避免被核显的“共享显存”骗到）；
4. 从 9931 往后找空端口（9931～9960）；
5. 后台等 `/health` 通过，约 2 秒后**自动打开浏览器**。

窗口里会打印这三行，看到 `[3/3] 后端: cuda 设备: CUDA0` 就说明吃上显卡了：

```text
[1/3] 模型已就绪
[2/3] 启动引擎，首次加载约 10-40 秒；就绪后自动打开浏览器
[3/3] 后端: cuda   设备: CUDA0
```

> 关掉这个窗口就是停止服务；不想关窗口也可以运行 `.\tools\stop.ps1`，它只杀本目录启动的 `llama-server.exe`，不会影响你别的 llama.cpp 实例。

引擎日志在 `logs\engine-cuda.log`，出问题先看这里。

## 三、界面上怎么用

打开就是本地聊天界面，四个模式对应模型的四种输入：

| 模式 | 输入 |
| --- | --- |
| 对话 | 纯文本 |
| 看图 | 图片 + 文字/语音 |
| 看视频 | 视频（画面 + 音轨） |
| 听写 | 音频 |

几个细节：

- **附件限制**：图片 ≤20MB（最长边缩到 2048），音频 ≤50MB / 10 分钟（浏览器里重采样成 16 kHz 单声道 WAV），视频 ≤40MB / 60 秒。
- **视频会先算 token**：预计超过 18000 token 会弹窗确认，超过 28000 直接拦下来，并告诉你“这个分辨率最多几秒”。
- **朗读默认开着**：回答完自动合成语音（走服务器的 `/tts`），可以点“重新朗读”或下载 WAV；长文只读前 1500 字。
- **设置面板**里能改：自动朗读、语音语言（20 种 + 自动识别）、音色（female / male）、转写语言（22 种）、最大输出 token（默认 1024）。
- 后端、上下文、视频参数不在这里改，写在 `config.json`，重启生效。

## 四、参数怎么调

`config.json`：

```json
{
  "backend": "auto",
  "device": "auto",
  "ctx": 32768,
  "threads": 0,
  "tts": { "lang": "zh", "voice": "female" },
  "video": { "fps": 2, "maxSeconds": 60 },
  "download": { "mirror": "https://hf-mirror.com" }
}
```

| 字段 | 作用 | 8GB 建议 |
| --- | --- | --- |
| `backend` | `auto` / `cuda` / `vulkan` / `cpu` | 保持 `auto` |
| `device` | 指定哪块卡，如 `CUDA0` | `auto`，多卡时再写死 |
| `ctx` | 上下文长度，模型上限 32768 | 想省显存可降到 16384，实测满配也才 2.7GB |
| `threads` | 纯 CPU 时的线程数，0 = 自动（这台是 14） | 有独显不用管 |
| `tts` | 默认朗读语言与音色 | `zh` / `female` |
| `video.fps` | 视频抽帧率 | 本模型固定 2 fps，改了无效 |
| `video.maxSeconds` | 视频时长上限 | 60，配合下面的分辨率表用 |

引擎启动参数（`tools\run.ps1` 里拼的，手工启动时照抄）：

| 参数 | 作用 |
| --- | --- |
| `-m` / `-mm` | 主模型 + 多模态塔路径 |
| `-c 32768` | 上下文，模型上限就是 32K |
| `--temp 0` | 贪婪解码，官方推荐 |
| `--reasoning off --no-reasoning-preserve` | **非推理模型必须关**，否则模板里会留思考标记 |
| `--alias lfm3-omni-2b` | API 里返回的模型名 |
| `--path app/web` | 直接把内置前端挂在根路径 |
| `--video-fps 2` | 视频抽帧（本模型固定 2 fps） |
| `--video-ffmpeg-dir bin/ffmpeg` | 用包内自带的 ffmpeg，不依赖 PATH |
| `--tts-lang zh --tts-voice female` | 语音合成的默认语言/音色 |
| `--parallel 1` | 单槽，多开只会互相抢显存 |
| `-ngl 999 -dev CUDA0` | 全部层上 GPU |
| `--cors-origins localhost` | 只允许本机页面调用 |

## 五、实测效果

1. 文本模态

   ![](https://raw.githubusercontent.com/huihanglai/pic/pic/20261115161608165.png)

2. 图片模态

   ![image-20261115162148445](https://raw.githubusercontent.com/huihanglai/pic/pic/image-20261115162148445.png)

3. 视频模态

   ![image-20261115162251470](https://raw.githubusercontent.com/huihanglai/pic/pic/image-20261115162251470.png)

4. 音频模态

![image-20261115162425862](https://raw.githubusercontent.com/huihanglai/pic/pic/image-20261115162425862.png)

## 资源下载

- **官方地址**
  - 模型（GGUF）：[LiquidAI/LFM3-Omni-2B-GGUF](https://huggingface.co/LiquidAI/LFM3-Omni-2B-GGUF/tree/main)
  - 原始模型卡（架构、语言列表、基准）：[LiquidAI/LFM3-Omni-2B](https://huggingface.co/LiquidAI/LFM3-Omni-2B)
  - llama.cpp 部署文档：[docs.liquid.ai/deployment/on-device/llama-cpp](https://docs.liquid.ai/deployment/on-device/llama-cpp)
  - llama.cpp Releases（b11960 起支持）：[ggml-org/llama.cpp/releases](https://github.com/ggml-org/llama.cpp/releases)
  - LFM3 发布博客：[liquid.ai/blog/lfm3](https://www.liquid.ai/blog/lfm3)
- **国内镜像**：[hf-mirror.com/LiquidAI/LFM3-Omni-2B-GGUF](https://hf-mirror.com/LiquidAI/LFM3-Omni-2B-GGUF/tree/main)

## 小结

LFM3-Omni 2B 是我目前见过**最省显存的全模态方案**：1.02GB 主模型 + 483MB 多模态塔，8GB 卡上只占 2.7GB，加载 2 秒、文本 100 tok/s、语音 2.7× 实时，一个模型把看图、看带声音的视频、听写、朗读全包了。它的短板也很清楚——2B 的体量，视觉常识和数字、缩写这类细节不如图文专模，ASR 也要人工核对。

想跑起来只有三步：下两个 GGUF、双击 `启动.bat`、浏览器自己弹出来。剩下的问题就是你想让它帮你看什么了。

有问题欢迎在评论区留言。如果这期教程帮到了你，记得点赞、收藏、转发。
