# A3 Qwen3-TTS 性能报告

报告日期 2026-11-30。测试版本为 vLLM 0.34.0 运行栈和 Omni main `597b163bbc`。

## C40 总结

C40 的首包 P95 为 **1175.2 ms**，超过 800 ms。端到端 RTF P95 为 **0.565**，低于 1。

两次测试均使用 Qwen3-TTS 1.7B Base，在同一类设备上跑 40 并发。

| 指标 | 0.29.0 已含融合优化的基线 | 本报告 | 变化 |
|---|---:|---:|---:|
| 首包 P95（ms） | 1783.4 | 1175.2 | 降低 34.1% |
| RTF P95 | 0.870 | 0.565 | 降低 35.1% |
| 音频吞吐（秒音频每秒） | 48.45 | 71.84 | 达到原来的 **1.48 倍** |
| 严格零缓冲连续 | 92/240 | 1/240 | 少 91 条通过 |

历史基线的分块序列为 `[4,4,8,16,25]`，本报告使用 `[2,6,8]`。历史 P95 取三轮指标的中位数，本报告合并三轮请求后计算 P95。表中数据反映两套部署的整体表现，无法分离单项优化的收益。

## 1. 并发边界

每项条件单独判断。最高通过档要求三轮全部达标。C 表示客户端并发数。

| 条件 | 最高通过档 | 相邻未全通过档 |
|---|---:|---: |
| 严格零缓冲连续 | **C3** | C4 |
| 首包 P95 ≤ 500 ms | **C11** | C12 |
| RTF P95 < 0.8 | **C67** | C68 |
| RTF P95 < 1 | **C71** | C72 |

首包 P95 ≤ 800 ms 和 RTF P95 < 1 同时达标的最高已测档为 C25。

## 2. 典型档位

加粗档位为上文各项条件的最高通过档。

| 并发 | 首包 P95（ms） | RTF P95 | 吞吐（秒音频每秒） | 零缓冲连续 |
|---:|---:|---:|---:|---:|
| 1 | 119.8 | 0.198 | 5.07 | 48/48 |
| **3** | 249.5 | 0.263 | 11.41 | 96/96 |
| 8 | 354.8 | 0.325 | 25.21 | 68/96 |
| **11** | 429.6 | 0.363 | 30.65 | 69/96 |
| 16 | 566.7 | 0.375 | 43.31 | 60/96 |
| **25** | 785.9 | 0.477 | 53.83 | 103/150 |
| 32 | 969.3 | 0.510 | 64.75 | 107/192 |
| 40 | 1175.2 | 0.565 | 71.84 | 1/240 |
| 64 | 1857.1 | 0.692 | 95.91 | 0/384 |
| **67** | 1871.5 | 0.724 | 85.20 | 0/402 |
| **71** | 4685.1 | 0.912 | 86.10 | 0/426 |
| 128 | 7476.0 | 1.504 | 94.60 | 0/768 |

共测 28 个并发档，7,854 条正式请求通过音频有效性校验。超过 C64 时，首包和 RTF 包含 Stage0 排队。

### 固定分块补测（2026-12-01）

沿用原测试的版本、样本和其余服务参数。固定分块序列为 `[4,4,8,16,25]`，首段 4 帧，稳态 25 帧。每档测三轮，共 2,994 条有效请求。P95 按每档合并请求计算。

C40 相比 `[2,6,8]`，首包 P95 从 1175.2 ms 降至 1005.0 ms，RTF P95 从 0.565 变为 0.564，零缓冲连续通过数从 1/240 增至 199/240。本轮最高已测零缓冲全通过档为 C11。

| 并发 | 首包 P95（ms） | RTF P95 | 吞吐（秒音频每秒） | 零缓冲连续 |
|---:|---:|---:|---:|---:|
| 1 | 117.7 | 0.196 | 5.16 | 48/48 |
| 3 | 218.3 | 0.251 | 11.91 | 96/96 |
| 8 | 310.8 | 0.310 | 26.16 | 96/96 |
| 11 | 426.3 | 0.341 | 32.16 | 96/96 |
| 16 | 521.3 | 0.364 | 44.08 | 94/96 |
| 25 | 659.5 | 0.462 | 54.48 | 133/150 |
| 32 | 772.9 | 0.493 | 65.42 | 169/192 |
| 40 | 1005.0 | 0.564 | 71.98 | 199/240 |
| 64 | 1621.0 | 0.709 | 93.69 | 179/384 |
| 67 | 1620.4 | 0.735 | 85.95 | 210/402 |
| 71 | 4836.2 | 0.925 | 85.98 | 142/426 |
| 128 | 7360.0 | 1.508 | 92.70 | 149/768 |

## 3. 测试口径

模型为 `Qwen/Qwen3-TTS-12Hz-1.7B-Base`。每条请求使用同一段 36 字中文、3.48 秒参考音频及参考文本，通过流式接口返回 24 kHz 单声道 PCM。

Talker 和 Code2Wav 共用一个 NPU 芯片。四个 API 进程共享同一套引擎，固定分块序列为 `[2,6,8]`。

两轮 C64 预热后，每个并发档测三轮。首包是客户端收到第一段音频的等待时间。RTF 是端到端请求耗时除以输出音频时长。典型档位表按合并请求计算 P95。

零缓冲连续按收到首段音频后立即起播计算。后续音频到达时只要出现欠载，该请求就记为未通过。

## 4. 启动参数

镜像为 `quay.nju.edu.cn/fayeomni/vllm-omni:v0.34.0-a3`，CANN 版本为 9.3.0。实测使用模型快照 `fd4b254389122332181a7c3db7f27e918eec64e3`。

将已校验的 Omni main 源码放在 `src/`，使服务优先加载该版本。

将下方配置保存为 `deploy.yaml`。初始化 CANN 环境后，用 `ASCEND_RT_VISIBLE_DEVICES` 指定分配的 NPU，再运行启动命令。

```bash
export PYTHONPATH="$PWD/src${PYTHONPATH:+:$PYTHONPATH}"

vllm serve Qwen/Qwen3-TTS-12Hz-1.7B-Base \
	--omni \
	--api-server-count 4 \
	--trust-remote-code \
	--deploy-config deploy.yaml \
	--host 127.0.0.1 \
	--port 18435
```

### 完整部署配置

```yaml
model_runner: v2
async_chunk: true
connectors:
  connector_of_shared_memory:
    name: SharedMemoryConnector
    extra:
      decode_streaming: false
      talker_first_audio: false
      codec_streaming: true
      connector_get_sleep_s: 0.01
      connector_get_max_wait_first_chunk: 3000
      connector_get_max_wait: 300
      codec_chunk_frames: 8
      codec_left_context_frames: 72
      initial_codec_chunk_frames: 2
      decode_batch_max_size: 8
      npu_talker_first_audio: false
      codec_chunk_ramp:
      - 2
      - 6
      - 8
      npu_incremental_codec: true
stages:
- stage_id: 0
  max_num_seqs: 64
  gpu_memory_utilization: 0.3
  trust_remote_code: true
  enable_prefix_caching: false
  async_scheduling: true
  max_num_batched_tokens: 2048
  max_model_len: 4096
  devices: '0'
  output_connectors:
    to_stage_1: connector_of_shared_memory
  default_sampling_params:
    temperature: 0.9
    top_k: 50
    max_tokens: 4096
    min_tokens: 2
    repetition_penalty: 1.05
  silence_ban_frames: 0
  subtalker_sampling_params:
    do_sample: true
    temperature: 0.9
    top_k: 50
    top_p: 1.0
- stage_id: 1
  dtype: bfloat16
  max_num_seqs: 128
  gpu_memory_utilization: 0.3
  enforce_eager: false
  trust_remote_code: true
  enable_prefix_caching: false
  async_scheduling: true
  max_num_batched_tokens: 65536
  max_model_len: 65536
  devices: '0'
  input_connectors:
    from_stage_0: connector_of_shared_memory
  default_sampling_params:
    temperature: 0.0
    top_p: 1.0
    top_k: -1
    max_tokens: 65536
    repetition_penalty: 1.0
platforms:
  rocm:
    model_runner: v2
    stages:
    - stage_id: 1
      enforce_eager: true
  npu:
    model_runner: v2
    stages:
    - stage_id: 0
      enforce_eager: false
      compilation_config:
        cudagraph_mode: FULL_AND_PIECEWISE
    - stage_id: 1
      async_scheduling: false
      additional_config:
        npu_incremental_codec: true
      compilation_config:
        cudagraph_mode: PIECEWISE
  xpu:
    stages:
    - stage_id: 1
      enforce_eager: true
  musa:
    model_runner: v1
```
