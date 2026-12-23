# How Can My Run It estimates GTA 6 PC performance

[Can My Run It](https://canmyrunit.com/) estimates GTA 6 performance by comparing a chosen CPU, GPU and amount of system RAM with a desktop reference build. The estimate starts at 30 FPS for a Ryzen 7 3700X, Radeon RX 6700 with 10 GB of VRAM and 16 GB of system RAM at native 1440p, High settings and ray tracing on. Those settings and the starting frame rate are model assumptions. Rockstar lists PlayStation 5 and Xbox Series X|S as of November 29, 2026. Its PC requirements are pending. [Rockstar's game page](https://www.rockstargames.com/VI) · [Console launch announcement](https://ir.take2games.com/node/32696/pdf)

## Why that reference build?

The PS5 and Xbox Series X both use eight-core Zen 2 CPUs and 16 GB of GDDR6 shared memory. Their GPUs have different architectures and resource budgets from a desktop PC. The Ryzen 7 3700X is a desktop Zen 2 reference. The RX 6700 was chosen after Digital Foundry compared that desktop card with the PS5 across several games. AMD lists 10 GB of dedicated VRAM on the RX 6700. The PC model handles dedicated VRAM and system RAM independently. [Sony PS5 specs](https://blog.playstation.com/2020/03/18/unveiling-new-details-of-playstation-5-hardware-technical-specs/) · [Microsoft Series X specs](https://www.xbox.com/en-US/consoles/xbox-series-x) · [Digital Foundry test](https://www.youtube.com/watch?v=PuLHRbalyGs) · [AMD RX 6700 specs](https://www.amd.com/en/products/graphics/desktops/radeon/6000-series/amd-radeon-rx-6700.html)

## Estimate formula

Divide a selected GPU's G3D Mark by the reference RX 6700 G3D Mark, and divide a selected CPU's CPU Mark by the reference Ryzen 7 3700X CPU Mark. The lower of the two ratios sets the starting performance. The reference marks come from the calculator's November 28, 2026 snapshot. [Benchmark inputs and reference examples](https://canmyrunit.com/gta-6-system-requirements)

```text
gpu_ratio = selected_gpu_G3D_Mark / reference_RX_6700_G3D_Mark
cpu_ratio = selected_cpu_CPU_Mark / reference_Ryzen_7_3700X_CPU_Mark

raw_fps = 30 * min(gpu_ratio, cpu_ratio)
         * resolution_factor * preset_factor * rt_factor * upscaling_factor
         * vram_factor * ram_factor
displayed_fps = round(clamp(raw_fps, 12, 144))
```

The FPS factors and VRAM changes are independent estimates. Each row supplies one factor and one additive term.

| Setting | Option | FPS multiplier | VRAM change |
|---|---|---:|---:|
| Resolution | 1080p | 1.45 | 0 GB |
| Resolution | 1440p | 1.00 | 2 GB |
| Resolution | 4K | 0.50 | 5.5 GB |
| Preset | Low | 1.40 | 0 GB |
| Preset | Medium | 1.18 | 1 GB |
| Preset | High | 1.00 | 2 GB |
| Preset | Ultra | 0.75 | 3.5 GB |
| Ray tracing | Off | 1.45 | 0 GB |
| Ray tracing | Low | 1.15 | 1.2 GB |
| Ray tracing | High | 1.00 | 2 GB |
| Upscaling | Native | 1.00 | 0 GB |
| Upscaling | Quality | 1.30 | −0.5 GB |
| Upscaling | Performance | 1.55 | −1 GB |
| Upscaling | Frame generation | 1.70 | 0.6 GB |

The frame generation mode includes generated frames in the displayed FPS. It says nothing about input latency, feature support or native rendering throughput. The checker marks entries without hardware ray tracing separately. The RAM factor is `installed_GB / 16` below 16 GB. With exactly 16 GB it is 0.92 at 4K or Ultra. It is 1.00 otherwise.

## How does the VRAM penalty work?

The VRAM target starts at 4 GB and adds the four changes in the table. The model rounds that total to one decimal place. It asks for 8.0 GB at native 1080p High with high ray tracing, 10.0 GB at 1440p and 13.5 GB at 4K.

```text
target = round_to_1_decimal(4 + resolution_GB + preset_GB + rt_GB + upscaling_GB)
if target > dedicated_VRAM_GB + 0.05:
    overflow = (target - dedicated_VRAM_GB) / dedicated_VRAM_GB
    vram_factor = max(0.55, 1 - 0.60 * overflow)
else:
    vram_factor = 1
```

An 8 GB card at a 10 GB target has 25% overflow and a 0.85 factor. A 10 GB or 16 GB card at the same target has a factor of 1.00. With CPU and GPU ratios fixed at 1.00 and 16 GB of RAM, the model displays 26 FPS and 30 FPS respectively. This example isolates the penalty. The coefficients and 0.55 floor are fixed heuristics without GTA 6 PC benchmark calibration.

## Where the benchmark inputs come from

[Benchmark source table](benchmark-sources.csv) records the exact catalogue model, PassMark row label, metric and chart URL for all 50 CPU and 54 GPU options in the November 28 snapshot. The GPU rows also include board VRAM and the source used to check that capacity. The checker models desktop GPUs and distinguishes variants such as 8 GB and 16 GB. PassMark chart averages can change as submissions are added. [High-end CPU Mark chart](https://www.cpubenchmark.net/high_end_cpus.html) · [High-mid-range CPU Mark chart](https://www.cpubenchmark.net/mid_range_cpus.html) · [G3D Mark chart](https://www.videocardbenchmark.net/high_end_gpus.html) · [PassMark's chart notes](https://www.cpubenchmark.net/graph_notes.html)

The checker uses the following PassMark rows without a capacity suffix. For each entry, the G3D Mark comes from the listed row without a separate VRAM-specific score. Board capacity comes from the linked hardware specification.

| Checker model | PassMark G3D Mark row |
|---|---|
| GeForce RTX 3080 10GB | GeForce RTX 3080 |
| GeForce RTX 4060 Ti 8GB | GeForce RTX 4060 Ti |
| Intel Arc A770 16GB | Intel Arc A770 |

PassMark's data terms restrict republication of score collections, including scores compiled from its public charts. PassMark excludes comparison, ranking, recommendation and “can I run it” sites from data licensing when those sites primarily publish benchmark scores for the public. This package links to the source charts and contains no PassMark scores. [PassMark benchmark data terms](https://www.passmark.com/services/market-analysis.php)

## What can this estimate tell you?

The estimate is useful for comparing how the same assumptions treat two builds or presets. CPU Mark is a general aggregate and does not model game-thread behavior, cache sensitivity, drivers, streaming or CPU/GPU frame-time overlap. A VRAM shortage can appear as texture fallback or spikes in frame times in a real game. The numerical penalty approximates none of those individually. The displayed FPS range and status labels are properties of the heuristic. Validate hardware decisions against Rockstar's PC requirements and independent game benchmarks when they become available. [Microsoft's video-memory budget documentation](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_4/ns-dxgi1_4-dxgi_query_video_memory_info)

Try the same assumptions with a build in the [GTA 6 PC checker](https://canmyrunit.com/).

## Steam Deck (LCD & OLED) and shared memory

The desktop estimator intentionally omits Valve's Steam Deck APU. Both the Steam Deck LCD and Steam Deck OLED share 16 GB of LPDDR5 memory across CPU and GPU within a 4–15 W APU envelope (4 Zen 2 cores, 8 RDNA 2 compute units), whereas the desktop reference separates 16 GB system RAM from 10 GB dedicated GDDR6 VRAM on a 175 W board.

Detailed hardware tables, OLED vs LCD notes, and release/port status:
- English: [GTA 6 on Steam Deck](https://canmyrunit.com/gta-6-steam-deck)
- Português (Brasil): [GTA 6 roda no Steam Deck?](https://canmyrunit.com/pt-br/gta-6-steam-deck)
- Español: [¿GTA 6 corre en Steam Deck?](https://canmyrunit.com/es/gta-6-steam-deck)
- 简体中文: [Steam Deck 能玩 GTA 6 吗？](https://canmyrunit.com/zh/gta-6-steam-deck)

## Free embeddable GTA 6 PC checker widget

Gaming blogs, hardware guides, and community wikis can embed the browser-based GTA 6 1440p High FPS estimator directly—no account, no ads, no third-party tracking scripts, and hosted updates maintained automatically:

```html
<iframe src="https://canmyrunit.com/embed/gta-6" title="GTA 6 PC Checker" width="100%" height="360" loading="lazy" sandbox="allow-scripts allow-popups" referrerpolicy="no-referrer" style="max-width:640px;border:0;display:block;"></iframe>
<p style="margin:6px 0 0;font:12px/1.4 system-ui,sans-serif;color:#646a75;">Powered by <a href="https://canmyrunit.com/" style="color:inherit;text-decoration:underline;">CanMyRunIt.com</a></p>
```

Append `?theme=dark` to the `src` URL for dark-mode pages (`https://canmyrunit.com/embed/gta-6?theme=dark`).

## Live pages & multi-game checker

| Page | Purpose |
|---|---|
| [Can My PC Run GTA 6?](https://canmyrunit.com/) | Interactive local GPU / CPU / RAM estimator (1080p, 1440p, 4K, RT, upscaling) |
| [GTA 6 PC Requirements](https://canmyrunit.com/gta-6-system-requirements) | Reference desktop breakdown, VRAM impact, and hardware source tables |
| [GTA 6 on Steam Deck](https://canmyrunit.com/gta-6-steam-deck) | LCD vs OLED hardware comparison, release window, and port status |
| [Is GTA 6 on PC?](https://canmyrunit.com/is-gta-6-on-pc) | Official Rockstar platform tracker and reported PC window notes |
| [Can I Run This Game?](https://canmyrunit.com/can-i-run-it) | Compare your desktop specs against official minimum & recommended specs for 12 PC games |
| [Meu PC roda GTA 6? (PT-BR)](https://canmyrunit.com/pt-br) | Brazilian Portuguese checker & guides |
| [¿Mi PC corre GTA 6? (ES)](https://canmyrunit.com/es) | Spanish checker & guides |
| [我的电脑能玩 GTA 6 吗？ (ZH)](https://canmyrunit.com/zh) | Simplified Chinese checker & guides |
