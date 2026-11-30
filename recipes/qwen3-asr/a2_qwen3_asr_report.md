# A2 Qwen3-ASR 性能报告

报告日期 2026-11-30。

## 1. 结论

在单个 Ascend 910B3 设备上，Qwen3-ASR-1.7B 使用 Rust 前端后，128 并发达到 **111.01 请求/秒**，较 Python 基线提升 **93.77%**。首段文本 P95 为 **986.73 ms**。

64 并发达到 **90.31 请求/秒**，提升 **76.93%**，首段文本 P95 为 **653.95 ms**。两组共 5,760 个正式请求全部成功，同一音频的转写文本一致。

## 2. 当前基线与优化效果

模型为 `Qwen/Qwen3-ASR-1.7B`，测试使用 vLLM 0.34.0（`62d4bc3c7e33`）和 vLLM-Ascend（`19c063b5471f`）。两组在同一个 Ascend 910B3 设备上运行，使用同一条 5 秒中文音频。Rust 组使用原生转写补丁，音频特征提取采用串行 Mel，两组的模型推理均由同版本 EngineCore 执行。

两组均使用 FULL 图模式，显存预算为 `--gpu-memory-utilization 0.7`。最大序列数为 128，单批 token 上限为 2048，上下文上限为 512。两组均启用异步调度，关闭前缀缓存和多模态处理缓存。

原生 `vllm bench serve` 调用 `/v1/audio/transcriptions`，上传完整音频并流式接收文本。64 并发每轮 320 个请求，128 并发每轮 640 个请求，各测三轮。延迟从客户端发起请求时算起，分别计至首段文本和最后一个转写响应块。汇总表取三轮中位数。

| 方案 | 并发 | 有效轮次/计划轮次 | 吞吐（请求/秒） | 相对 Python | P95 首段文本（ms） | P95 完整返回（ms） |
|---|---:|---:|---:|---:|---:|---:|
| Python 基线 | 64 | 3/3 | 51.04 | 基线 | 1137.35 | 1408.63 |
| Python 基线 | 128 | 3/3 | 57.29 | 基线 | 2114.60 | 3018.03 |
| Rust 前端 | 64 | 3/3 | 90.31 | +76.93% | 653.95 | 879.83 |
| Rust 前端 | 128 | 3/3 | 111.01 | +93.77% | 986.73 | 1591.73 |

| 方案 | 并发 | 第 1 轮 req/s | 第 2 轮 req/s | 第 3 轮 req/s | 平均首段文本中位数（ms） | 平均完整返回中位数（ms） |
|---|---:|---:|---:|---:|---:|---:|
| Python 基线 | 64 | 51.49 | 51.04 | 50.58 | 785.35 | 1186.28 |
| Python 基线 | 128 | 57.29 | 57.38 | 54.59 | 1300.15 | 2147.80 |
| Rust 前端 | 64 | 90.31 | 86.85 | 90.62 | 428.28 | 674.86 |
| Rust 前端 | 128 | 107.61 | 111.04 | 111.01 | 560.11 | 1099.82 |

## 3. A2 与 A3 同口径结果对比

A2 和 A3 使用相同的模型权重、音频、vLLM 和 vLLM-Ascend 提交、Rust 补丁及服务参数。下表反映整机差异，包含 CPU、驱动和运行环境的影响。[A3 性能报告](a3_qwen3_asr_report.md)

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
Benchmark duration (s):                  6.21
Total input tokens:                      1600
Total generated tokens:                  3520
Request throughput (req/s):              51.49
Output token throughput (tok/s):         566.41
Peak output token throughput (tok/s):    677.00
Peak concurrent requests:                130.00
RTFx (Inverse Real-Time Factor):         257.46
Total token throughput (tok/s):          823.87
---------------Time to First Token----------------
Mean TTFT (ms):                          783.07
Median TTFT (ms):                        797.29
P50 TTFT (ms):                           797.29
P95 TTFT (ms):                           1106.77
P99 TTFT (ms):                           1183.50
----------------End-to-end Latency----------------
Mean E2EL (ms):                          1186.03
Median E2EL (ms):                        1217.38
P50 E2EL (ms):                           1217.38
P95 E2EL (ms):                           1381.26
P99 E2EL (ms):                           1399.18
==================================================
```

### Python 基线，128 并发

```text
============ Serving Benchmark Result ============
Successful requests:                     640
Failed requests:                         0
Maximum request concurrency:             128
Benchmark duration (s):                  11.17
Total input tokens:                      3200
Total generated tokens:                  7040
Request throughput (req/s):              57.29
Output token throughput (tok/s):         630.18
Peak output token throughput (tok/s):    758.00
Peak concurrent requests:                207.00
RTFx (Inverse Real-Time Factor):         286.44
Total token throughput (tok/s):          916.62
---------------Time to First Token----------------
Mean TTFT (ms):                          1300.15
Median TTFT (ms):                        1209.58
P50 TTFT (ms):                           1209.58
P95 TTFT (ms):                           2090.56
P99 TTFT (ms):                           2530.59
----------------End-to-end Latency----------------
Mean E2EL (ms):                          2146.49
Median E2EL (ms):                        2109.55
P50 E2EL (ms):                           2109.55
P95 E2EL (ms):                           2935.89
P99 E2EL (ms):                           3376.32
==================================================
```

### Rust 前端，64 并发

```text
============ Serving Benchmark Result ============
Successful requests:                     320
Failed requests:                         0
Maximum request concurrency:             64
Benchmark duration (s):                  3.54
Total input tokens:                      1600
Total generated tokens:                  3520
Request throughput (req/s):              90.31
Output token throughput (tok/s):         993.43
Peak output token throughput (tok/s):    1370.00
Peak concurrent requests:                175.00
RTFx (Inverse Real-Time Factor):         451.56
Total token throughput (tok/s):          1444.98
---------------Time to First Token----------------
Mean TTFT (ms):                          428.28
Median TTFT (ms):                        394.81
P50 TTFT (ms):                           394.81
P95 TTFT (ms):                           691.63
P99 TTFT (ms):                           724.81
----------------End-to-end Latency----------------
Mean E2EL (ms):                          674.86
Median E2EL (ms):                        630.34
P50 E2EL (ms):                           630.34
P95 E2EL (ms):                           911.77
P99 E2EL (ms):                           953.90
==================================================
```

### Rust 前端，128 并发

```text
============ Serving Benchmark Result ============
Successful requests:                     640
Failed requests:                         0
Maximum request concurrency:             128
Benchmark duration (s):                  5.95
Total input tokens:                      3200
Total generated tokens:                  7040
Request throughput (req/s):              107.61
Output token throughput (tok/s):         1183.71
Peak output token throughput (tok/s):    1501.00
Peak concurrent requests:                261.00
RTFx (Inverse Real-Time Factor):         538.05
Total token throughput (tok/s):          1721.76
---------------Time to First Token----------------
Mean TTFT (ms):                          564.38
Median TTFT (ms):                        472.94
P50 TTFT (ms):                           472.94
P95 TTFT (ms):                           1104.69
P99 TTFT (ms):                           1163.60
----------------End-to-end Latency----------------
Mean E2EL (ms):                          1136.54
Median E2EL (ms):                        1061.66
P50 E2EL (ms):                           1061.66
P95 E2EL (ms):                           1724.79
P99 E2EL (ms):                           1900.20
==================================================
```
