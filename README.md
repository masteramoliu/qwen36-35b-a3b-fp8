---
license: apache-2.0
tags:
  - gguf
  - moe
  - fp8
  - qwen3
language:
  - en
  - zh
---

> 权重体积过大（>2GB / 总量超 GitHub 配额），GitHub 仓库仅作说明与入口；实际权重仍在魔搭模型仓库，直链见下文。

# Qwen3.6-35B-A3B-FP8（GGUF q8_0）

Qwen3.6 35B-A3B 混合专家（MoE）模型的 FP8 权重，转封装为单文件 GGUF（q8_0 量化），可在 llama.cpp 及兼容 GGUF 的推理引擎中加载。

> ### 🖥 想在 Windows 上直接跑起来？用配套客户端
>
> **[llama.cpp 客户端（b11149）· 本地大模型桌面客户端](https://github.com/masteramoliu/kunlun-fashi-llamacpp-engine)** —— 一键安装包（599.2 MB），Electron 图形界面，随包自带 llama.cpp b11149 + CUDA 13 引擎。
>
> - **模型库 → 扫描本地模型**：`C:\lcj` 里已有本仓库的 `Qwen3.6-35B-A3B-FP8-q8_0.gguf` 就自动识别并标"推荐"
> - 没有就点**下载推荐模型**：直接从本仓库下载到 `C:\lcj`，**断点续传**（`.part` 临时文件，完成原子落盘）
> - 点**启动服务**：`http://127.0.0.1:8081/v1`，模型名 `Qwen3.6-35B-A3B-FP8-q8_0`，OpenAI 兼容，可直接接 WorkBuddy
> - 默认 `-ngl 41 --n-cpu-moe 41` + **内嵌 MTP 投机解码**，实测 **43.9 tok/s**，显存只占 5.5~5.8 GB
>
> 手工下载 + 自行拼参数那套当然也能用，客户端只是把它自动化了。

> ### 🖥 另一种引擎：FreeToken（MoE 专家卸载内核）
>
> **[FreeToken · 本地 MoE 推理引擎](https://github.com/masteramoliu/kunlun-freetoken-engine)** —— 一键安装包，自带 Python 3.12 + torch 2.14.1 CUDA 13 + 官方预编译内核，装完不联网也能跑。
>
> - **原生加载 GGUF**：直接把本仓库的 `Qwen3.6-35B-A3B-FP8-q8_0.gguf` 选进去，不转换、不重打包
> - 接口 `http://127.0.0.1:1919/v1`，模型名 `Qwen3.6-35B-A3B-FP8-q8_0`，OpenAI 兼容（另带 Anthropic `/v1/messages`）
> - MoE 策略 `auto / 显存优先融合 / 专家卸载到内存 / 全内存 / 显存+内存混合`，显存不够时自动把专家放内存
> - 想用另一套内核对比效果时，两个引擎换端口跑即可（FreeToken 默认 1919，llama.cpp 那套默认 8081）


## 模型规格

| 项目 | 值 |
| --- | --- |
| 架构 | qwen35moe（MoE） |
| 总参 / 活跃 | 35B-A3B |
| 量化格式 | GGUF q8_0（FP8 源权重） |
| 许可证 | Apache-2.0 |

## 文件清单

| 文件名 | 大小（字节） | 说明 |
| --- | ---: | --- |
| `Qwen3.6-35B-A3B-FP8-q8_0.gguf` | 37,802,149,952 | 完整模型权重（单文件 GGUF） |

## 下载方式

### ModelScope SDK

```bash
pip install modelscope
```

```python
from modelscope import snapshot_download
model_dir = snapshot_download('masteramo/qwen36-35b-a3b-fp8')
```

### Git 克隆

```bash
git clone https://www.modelscope.cn/masteramo/qwen36-35b-a3b-fp8.git
```

### 直链下载

```
https://www.modelscope.cn/models/masteramo/qwen36-35b-a3b-fp8/resolve/master/Qwen3.6-35B-A3B-FP8-q8_0.gguf
```

## 使用说明

- 下载完成后，请核对 GGUF 文件大小为 `37,802,149,952` 字节，文件头魔数为 `GGUF`。
- 将该 `.gguf` 文件指向兼容 GGUF 的推理引擎即可加载；无需额外分片合并。
- 不想自己拼 llama.cpp 参数的话，用配套的 [**llama.cpp 客户端（b11149）**](https://github.com/masteramoliu/kunlun-fashi-llamacpp-engine)，下载、扫描、启动、接入 WorkBuddy 全在界面里完成。
- 习惯 FreeToken 那套 MoE 卸载内核的，用 [**FreeToken**](https://github.com/masteramoliu/kunlun-freetoken-engine)，同一个 GGUF 直接加载，默认端口 1919。
- 模型权重基于 Qwen3.6 系列，许可证 Apache-2.0，使用时请遵守相应条款。
