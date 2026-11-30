# A2 Qwen3-TTS 性能报告

报告日期 2026-11-30。测试版本为 Omni v0.34.0 发行版 `06a28821a7`。

## 1. 并发边界

每项条件单独判断。最高通过档要求三轮全部达标。C 表示客户端并发数。

| 条件 | 最高通过档 | 相邻未全通过档 | 判定依据 |
|---|---:|---:|---|
| 严格零缓冲连续 | **C2** | C3 | C2 96/96，C3 92/96。C3 最大欠载 8.39 ms |
| 首包 P95 ≤ 500 ms | **C9** | C10 | C9 412.16 至 420.42 ms，C10 511.58 至 518.33 ms |
| RTF P95 < 0.8 | **C62** | C63 | C62 0.7794 至 0.7950，C63 0.7836 至 0.8230 |
| RTF P95 < 1 | **C71** | C72 | C71 0.9144 至 0.9485，C72 1.2668 至 1.3637 |

首包 P95 ≤ 800 ms 和 RTF P95 < 1 同时达标的最高已测档为 C19。

### C40 相对历史基线的端到端变化

两次测试均使用 Qwen3-TTS 1.7B Base，在同一类设备上跑 40 并发。

| 指标 | 0.29.0 原生基线 | 本报告 | 变化 |
|---|---:|---:|---:|
| 首包 P95（ms） | 3296.4 | 1436.8 | 降低 56.4% |
| RTF P95 | 1.834 | 0.614 | 降低 66.5% |
| 音频吞吐（秒音频每秒） | 23.06 | 66.92 | 达到原来的 **2.90 倍** |
| 严格零缓冲连续 | 0/240 | 7/240 | 多 7 条通过 |

C40 的 RTF P95 低于 1，首包 P95 仍超过 800 ms。

历史基线的分块序列为 `[4,4,8,16,25]`，本报告使用 `[2,6,8]`。历史 P95 取三轮指标的中位数，本报告合并三轮请求后计算 P95。表中数据反映两套部署的整体表现，无法分离单项优化的收益。

## 2. 典型档位

加粗档位为上文各项条件的最高通过档。

| 并发 | 首包 P95（ms） | RTF P95 | 吞吐（秒音频每秒） | 零缓冲连续 |
|---:|---:|---:|---:|---:|
| 1 | 142.0 | 0.203 | 5.00 | 48/48 |
| **2** | 210.0 | 0.240 | 8.49 | 96/96 |
| 8 | 391.8 | 0.337 | 24.60 | 64/96 |
| **9** | 417.6 | 0.365 | 24.38 | 56/96 |
| 16 | 685.1 | 0.392 | 41.76 | 58/96 |
| **19** | 771.7 | 0.458 | 43.29 | 65/114 |
| 32 | 1218.7 | 0.556 | 61.18 | 5/192 |
| 40 | 1436.8 | 0.614 | 66.92 | 7/240 |
| **62** | 2339.7 | 0.786 | 80.97 | 0/372 |
| 64 | 2267.5 | 0.798 | 83.54 | 0/384 |
| **71** | 4845.8 | 0.948 | 76.77 | 0/426 |
| 128 | 8857.2 | 1.737 | 80.81 | 0/768 |

共测 29 个并发档，8,034 条正式请求通过音频有效性校验。超过 C64 时，首包和 RTF 包含 Stage0 排队。C64 合并 RTF P95 为 0.798，单轮最高为 0.8082，因此 C64 未达到三轮均低于 0.8 的要求。

## 3. 测试口径

模型为 `Qwen/Qwen3-TTS-12Hz-1.7B-Base`。每条请求使用同一段 36 字中文、3.48 秒参考音频及参考文本，通过流式接口返回 24 kHz 单声道 PCM。

Talker 和 Code2Wav 共用一个 NPU 设备。四个 API 进程共享同一套引擎，固定分块序列为 `[2,6,8]`。

两轮 C64 预热后，每个并发档测三轮。首包是客户端收到第一段音频的等待时间。RTF 是端到端请求耗时除以输出音频时长。典型档位表按合并请求计算 P95。

零缓冲连续按收到首段音频后立即起播计算。后续音频到达时只要出现欠载，该请求就记为未通过。

设备为 A2 的 5 号卡，与另一进程共享。另一进程的采样显存为 1181 MiB。

## 4. 启动参数

镜像为 `quay.nju.edu.cn/ascend/vllm-omni:v0.34.0`，CANN 版本为 9.3.0。实测使用模型快照 `fd4b254389122332181a7c3db7f27e918eec64e3`。

将下方配置保存为 `deploy.yaml`。初始化 CANN 环境后，在该文件所在目录运行启动命令。

```bash
export ASCEND_RT_VISIBLE_DEVICES=5

vllm serve Qwen/Qwen3-TTS-12Hz-1.7B-Base \
	--omni \
	--api-server-count 4 \
	--trust-remote-code \
	--deploy-config deploy.yaml \
	--host 127.0.0.1 \
	--port 18434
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
