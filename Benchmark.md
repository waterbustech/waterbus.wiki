## Benchmarking

- This part is benchmarking video codecs within a 60-second duration of an online meeting on an iPhone 13 running iOS 17.0.2. The codecs included in the benchmark are VP8, VP9, H.264, H.265, and AV1.
- The benchmark aims to quickly compare the performance differences between these codecs during a short online meeting session.

<picture>
    <source width="100%" alt="lambiengcode" media="(prefers-color-scheme: dark)" srcset="https://github.com/lambiengcode/waterbus/blob/main/benchmark/h265-benchmark-plot.png">
    <img width="100%" alt="lambiengcode" src="https://github.com/lambiengcode/waterbus/blob/main/benchmark/h265-benchmark-plot-light.png"></picture>

### Device Specifications

- **Model:** iPhone 13
- **Operating System:** iOS 17.0.2

### Results

You can view the benchmark results in the generated plots and data files. Here's how you can interpret the results:

<details open>
  <summary>VP8</summary>
  - Total encode time: 9325 (µs) in 60s call

  <picture>
    <source width="100%" alt="lambiengcode" media="(prefers-color-scheme: dark)" srcset="https://github.com/lambiengcode/waterbus/blob/main/benchmark/vp8-benchmark-plot.png">
    <img width="100%" alt="lambiengcode" src="https://github.com/lambiengcode/waterbus/blob/main/benchmark/vp8-benchmark-plot-light.png">
  </picture>
</details>
<details>
  <summary>VP9</summary>
  - Total encode time: 12091 (µs) in 60s call
  
  <picture>
    <source width="100%" alt="lambiengcode" media="(prefers-color-scheme: dark)" srcset="https://github.com/lambiengcode/waterbus/blob/main/benchmark/vp9-benchmark-plot.png">
    <img width="100%" alt="lambiengcode" src="https://github.com/lambiengcode/waterbus/blob/main/benchmark/vp9-benchmark-plot-light.png">
  </picture>
</details>
<details>
  <summary>H264</summary>
  - Total encode time: 11127 (µs) in 60s call
  
  <picture>
    <source width="100%" alt="lambiengcode" media="(prefers-color-scheme: dark)" srcset="https://github.com/lambiengcode/waterbus/blob/main/benchmark/h264-benchmark-plot.png">
    <img width="100%" alt="lambiengcode" src="https://github.com/lambiengcode/waterbus/blob/main/benchmark/h264-benchmark-plot-light.png">
  </picture>
</details>
<details>
  <summary>H265</summary>
  - Total encode time: 9264 (µs) in 60s call
  
  <picture>
    <source width="100%" alt="lambiengcode" media="(prefers-color-scheme: dark)" srcset="https://github.com/lambiengcode/waterbus/blob/main/benchmark/h265-benchmark-plot.png">
    <img width="100%" alt="lambiengcode" src="https://github.com/lambiengcode/waterbus/blob/main/benchmark/h265-benchmark-plot-light.png">
  </picture>
</details>
<details>
  <summary>AV1</summary>
  - Total encode time: 13615 (µs) in 60s call
  
  <picture>
    <source width="100%" alt="lambiengcode" media="(prefers-color-scheme: dark)" srcset="https://github.com/lambiengcode/waterbus/blob/main/benchmark/av1-benchmark-plot.png">
    <img width="100%" alt="lambiengcode" src="https://github.com/lambiengcode/waterbus/blob/main/benchmark/av1-benchmark-plot-light.png">
  </picture>
</details>