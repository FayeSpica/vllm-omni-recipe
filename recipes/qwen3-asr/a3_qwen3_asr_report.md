# A3 Qwen3-ASR 性能报告

报告日期 2026-11-30。

## 1. 结论

在单个 Ascend 910 A3 设备上，Qwen3-ASR-1.7B 使用 Rust 前端后，128 并发达到 **185.24 请求/秒**，较 Python 基线提升 **53.00%**。首段文本 P95 为 **563.46 ms**。

64 并发达到 **148.75 请求/秒**，提升 **45.87%**，首段文本 P95 为 **362.24 ms**。两组共 5,760 个正式请求全部成功，同一音频的转写文本一致。

## 2. 当前基线与优化效果

模型为 `Qwen/Qwen3-ASR-1.7B`，测试使用 vLLM 0.34.0（`62d4bc3c7e33`）和 vLLM-Ascend（`19c063b5471f`）。两组在同一个 Ascend 910 A3 设备上运行，使用同一条 5 秒中文音频。Rust 组使用原生转写补丁，音频特征提取采用串行 Mel，两组的模型推理均由同版本 EngineCore 执行。

两组均使用 FULL 图模式，显存预算为 `--gpu-memory-utilization 0.7`。最大序列数为 128，单批 token 上限为 2048，上下文上限为 512。两组均启用异步调度，关闭前缀缓存和多模态处理缓存。

原生 `vllm bench serve` 调用 `/v1/audio/transcriptions`，上传完整音频并流式接收文本。64 并发每轮 320 个请求，128 并发每轮 640 个请求，各测三轮。延迟从客户端发起请求时算起，分别计至首段文本和最后一个转写响应块。汇总表取三轮中位数。

| 方案 | 并发 | 有效轮次/计划轮次 | 吞吐（请求/秒） | 相对 Python | P95 首段文本（ms） | P95 完整返回（ms） |
|---|---:|---:|---:|---:|---:|---:|
| Python 基线 | 64 | 3/3 | 101.98 | 基线 | 548.17 | 805.86 |
| Python 基线 | 128 | 3/3 | 121.07 | 基线 | 981.19 | 1461.87 |
| Rust 前端 | 64 | 3/3 | 148.75 | +45.87% | 362.24 | 544.05 |
| Rust 前端 | 128 | 3/3 | 185.24 | +53.00% | 563.46 | 971.09 |

| 方案 | 并发 | 第 1 轮 req/s | 第 2 轮 req/s | 第 3 轮 req/s | 平均首段文本中位数（ms） | 平均完整返回中位数（ms） |
|---|---:|---:|---:|---:|---:|---:|
| Python 基线 | 64 | 101.98 | 103.01 | 99.41 | 359.05 | 602.56 |
| Python 基线 | 128 | 117.29 | 121.07 | 121.14 | 570.33 | 1019.00 |
| Rust 前端 | 64 | 141.31 | 158.88 | 148.75 | 223.57 | 411.40 |
| Rust 前端 | 128 | 185.24 | 188.95 | 184.40 | 277.91 | 659.25 |

## 3. A2 与 A3 同口径结果对比

A2 和 A3 使用相同的模型权重、音频、vLLM 和 vLLM-Ascend 提交、Rust 补丁及服务参数。下表反映整机差异，包含 CPU、驱动和运行环境的影响。[A2 性能报告](a2_qwen3_asr_report.md)

| 方案 | 并发 | A2 req/s | A3 req/s | A3 相对 A2 |
|---|---:|---:|---:|---:|
| Python 基线 | 64 | 51.04 | 101.98 | +99.79% |
| Python 基线 | 128 | 57.29 | 121.07 | +111.34% |
| Rust 前端 | 64 | 90.31 | 148.75 | +64.71% |
| Rust 前端 | 128 | 111.01 | 185.24 | +66.87% |

## 4. 原始 vLLM bench 输出

原始输出取各方案和并发档位的第 1 轮。

### Python 基线，64 并发

```text
============ Serving Benchmark Result ============
Successful requests:                     320
Failed requests:                         0
Maximum request concurrency:             64
Benchmark duration (s):                  3.14
Total input tokens:                      1600
Total generated tokens:                  3520
Request throughput (req/s):              101.98
Output token throughput (tok/s):         1121.77
Peak output token throughput (tok/s):    1242.00
Peak concurrent requests:                164.00
RTFx (Inverse Real-Time Factor):         509.89
Total token throughput (tok/s):          1631.66
---------------Time to First Token----------------
Mean TTFT (ms):                          359.05
Median TTFT (ms):                        343.69
P50 TTFT (ms):                           343.69
P95 TTFT (ms):                           542.74
P99 TTFT (ms):                           549.21
----------------End-to-end Latency----------------
Mean E2EL (ms):                          606.34
Median E2EL (ms):                        564.31
P50 E2EL (ms):                           564.31
P95 E2EL (ms):                           805.86
P99 E2EL (ms):                           841.25
==================================================
```

### Python 基线，128 并发

```text
============ Serving Benchmark Result ============
Successful requests:                     640
Failed requests:                         0
Maximum request concurrency:             128
Benchmark duration (s):                  5.46
Total input tokens:                      3200
Total generated tokens:                  7040
Request throughput (req/s):              117.29
Output token throughput (tok/s):         1290.20
Peak output token throughput (tok/s):    1527.00
Peak concurrent requests:                275.00
RTFx (Inverse Real-Time Factor):         586.45
Total token throughput (tok/s):          1876.65
---------------Time to First Token----------------
Mean TTFT (ms):                          600.09
Median TTFT (ms):                        593.30
P50 TTFT (ms):                           593.30
P95 TTFT (ms):                           1017.10
P99 TTFT (ms):                           1117.21
----------------End-to-end Latency----------------
Mean E2EL (ms):                          1051.68
Median E2EL (ms):                        1085.25
P50 E2EL (ms):                           1085.25
P95 E2EL (ms):                           1476.34
P99 E2EL (ms):                           1542.13
==================================================
```

### Rust 前端，64 并发

```text
============ Serving Benchmark Result ============
Successful requests:                     320
Failed requests:                         0
Maximum request concurrency:             64
Benchmark duration (s):                  2.26
Total input tokens:                      1600
Total generated tokens:                  3520
Request throughput (req/s):              141.31
Output token throughput (tok/s):         1554.38
Peak output token throughput (tok/s):    1479.00
Peak concurrent requests:                226.00
RTFx (Inverse Real-Time Factor):         706.53
Total token throughput (tok/s):          2260.91
---------------Time to First Token----------------
Mean TTFT (ms):                          244.19
Median TTFT (ms):                        217.56
P50 TTFT (ms):                           217.56
P95 TTFT (ms):                           434.43
P99 TTFT (ms):                           445.83
----------------End-to-end Latency----------------
Mean E2EL (ms):                          434.84
Median E2EL (ms):                        405.51
P50 E2EL (ms):                           405.51
P95 E2EL (ms):                           620.48
P99 E2EL (ms):                           626.98
==================================================
```

### Rust 前端，128 并发

```text
============ Serving Benchmark Result ============
Successful requests:                     640
Failed requests:                         0
Maximum request concurrency:             128
Benchmark duration (s):                  3.45
Total input tokens:                      3200
Total generated tokens:                  7040
Request throughput (req/s):              185.24
Output token throughput (tok/s):         2037.66
Peak output token throughput (tok/s):    2404.00
Peak concurrent requests:                364.00
RTFx (Inverse Real-Time Factor):         926.21
Total token throughput (tok/s):          2963.87
---------------Time to First Token----------------
Mean TTFT (ms):                          287.83
Median TTFT (ms):                        242.60
P50 TTFT (ms):                           242.60
P95 TTFT (ms):                           591.77
P99 TTFT (ms):                           610.44
----------------End-to-end Latency----------------
Mean E2EL (ms):                          659.25
Median E2EL (ms):                        626.64
P50 E2EL (ms):                           626.64
P95 E2EL (ms):                           979.74
P99 E2EL (ms):                           1043.30
==================================================
```
