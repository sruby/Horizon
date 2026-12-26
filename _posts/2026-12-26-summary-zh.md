---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 19 条内容中筛选出 1 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 扩展 FP8/NVFP4 与多硬件推理支持](#item-tech-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 扩展 FP8/NVFP4 与多硬件推理支持](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 已发布，面向使用 CUDA、ROCm、Intel XPU 或 CPU 部署推理服务的团队；该版本包含 1,055 次提交，来自 427 名贡献者，其中 107 名为新贡献者。新增内容包括 Hopper SM90 上通过 FlashAttention 4 实现的原生 FP8-KV attention、full attention 使用 NVFP4 且 sliding-window 层使用 FP8 的 KV-cache 组合、可选 CAKE 与 XPU\_ATTN 后端，以及 Qwen4 MoE、Molmo3、Cohere Transcribe 2.0 等模型和多模态支持。Rust 前端还加入 Anthropic \`/v1/messages\`、\`/v1/messages/render\`、\`/v1/responses/render\`、beam search 和 gRPC KV-cache 事件流；发布说明报告 GLM-5.3-Flash 特定解码路径端到端吞吐提升 11.8%–12.0%、Humming WNA16 提升 1.1–3.4 倍、精确 Triton top-k/top-p 采样器约快 3 倍，但这些结果绑定具体模型与硬件，且所给材料没有独立验证。PyPI 提供 CUDA 13.2 构建并支持 \`pip install vllm\`，同时发布 ROCm 10.1、XPU、CPU Docker 镜像，以及 CUDA 13.2 \`cp311-abi3\` 的 x86\_64 和 arm64 wheel 资产。

github · khluu · 12月25日 10:21

**「背景」** 理解这版需要区分模型适配与执行后端：模型条目决定某个架构能否被加载，attention/KV-cache 条目决定实际使用的注意力与缓存实现，平台条目则限定可用的 GPU、加速器或 CPU 路径。FP8-KV、NVFP4 KV cache、CAKE 和 XPU\_ATTN 都带有明确的模型、架构或后端条件，因此“列出模型支持”不等于每个平台都能使用同一优化。

**「影响」** 部署者可按平台升级：CUDA 13.2 使用 \`pip install vllm\`，ROCm 10.1 使用 \`--extra-index-url https://wheels.vllm.ai/rocm/0.36.0/rocm101\`，XPU 则使用该版本专用索引；直接混用默认 PyPI wheel 可能无法匹配 ROCm 或 XPU 后端。GPU 部署还应确认原生 FP8-KV 路径要求 Hopper SM90，并按目标模型复测吞吐；默认 Docker 镜像使用 Python 3.14，CUDA wheel 采用 \`cp311-abi3\`，环境差异需要在升级时核对。这一版延续了跨硬件路线：2026 年 7 月 25 日关于 v0.26.0 的报道已列出 AMD ROCm 压缩、稀疏执行和投机解码，以及 Intel XPU 的 DSpark 投机解码，而 v0.36.0 将覆盖扩展到新的模型、低精度 KV-cache 和专用后端。

<details><summary>参考链接</summary>
<ul>
<li>vLLM v0.26.0 Turns the AMD GitHub Story Into a Cross-Vendor Inference Contest</li>

</ul>
</details>

**标签**: `#vLLM`, `#LLM inference`, `#model serving`, `#GPU optimization`, `#open source`

---
{% endraw %}
