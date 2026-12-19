# PCB Redesign Case 02 · 128 channels, two more parts off board

**[Download both Altium Designer projects (ZIP)](https://github.com/knitpcb/pcb-case-02/raw/refs/heads/main/PCB-02-128CH-AD.zip)** · [Watch the walkthrough](https://youtu.be/o2mgS1AcJaI) · [中文说明](#中文说明)

Knit copied a two-sided layout across 128 input channels. All 128 matched on readback, but the number of footprint origins on or outside the board outline rose from **308 to 310**. Both boards still have 1,826 components. The two new flags are on the bottom side of CH24.

## Find the two parts in Altium Designer

1. Extract the ZIP. Start in `02-after`, open `Matrix_SHDQ.PrjPcb`, then open `Matrix_SHDQ_20261208.PcbDoc`. Each folder contains a PCB-only project. The filenames match, so open one version at a time.
2. At [03:38](https://www.youtube.com/watch?v=o2mgS1AcJaI&t=218s), find `C1_CH24`, `R2_CH24` and the resistor between them, `R1_CH24`. Zoom in on the right edge with the bottom copper visible.
3. Compare each footprint origin with the right edge at **X = 210.068 mm** in the saved board coordinates. Repeat in `01-before`.

| Reference | Before, X (mm) | After, X (mm) | After, relative to the edge |
| --- | ---: | ---: | --- |
| `C1_CH24` | 207.117 | 210.068 | On the edge |
| `R2_CH24` | 210.024 | 210.238 | 0.170 mm outside |
| `R1_CH24` | 207.117 | 209.306 | 0.762 mm inside |

The count here comes from checking footprint origins against the outline. Counting an origin exactly on the edge as inside gives **308 → 309**. The recording does not specify Knit's internal rule. Watch [05:38](https://www.youtube.com/watch?v=o2mgS1AcJaI&t=338s) to see why checking origins alone misses the copper on R1.

## Try the 0.200 mm shift

Pause at [06:42](https://www.youtube.com/watch?v=o2mgS1AcJaI&t=402s). Move all eight CH24 parts 0.200 mm inward in the model. All 17 pad centers are now inside. How many pads still have copper beyond the outline?

<details>
<summary>Reveal the answer and measurements</summary>

Both pads of C1 extend about 0.2445 mm past the edge, both pads of R2 about 0.4145 mm, and pad 2 of R1 about 0.223 mm. Measure to the outer copper edge of each rotated rectangular pad. The shift is a 3D experiment only. The saved result preserves the layout shown before the experiment. Check the [power trace at 07:22](https://www.youtube.com/watch?v=o2mgS1AcJaI&t=442s) before moving parts in a working copy.

</details>

## 中文说明

**[下载第二期改版前后两份 AD 工程](https://github.com/knitpcb/pcb-case-02/raw/refs/heads/main/PCB-02-128CH-AD.zip)**

两版都是 PCB 布局工程，各含一份项目文件和一份 PCB。解压后先从 `02-after` 打开 `Matrix_SHDQ.PrjPcb`，双击 `Matrix_SHDQ_20261208.PcbDoc`，显示底层铜。再单独打开 `01-before` 对照。

- **板外为什么多了两颗？** 两版各有 1,826 个器件、6,070 个焊盘、1,392 个网络。顶底层各 64 路。按封装参考点复算，`C1_CH24` 压在右板边，`R2_CH24` 超出 0.170 mm。把压线点也列为待查，计数从 308 变为 310。只算严格越界则为 309。
- **为什么还要看 R1？** `R1_CH24` 的参考点在板内，但 2 号焊盘的铜形越过板边。尝试把 CH24 整组内移 0.200 mm 后，17 个焊盘中心都在板内，仍有 5 块焊盘的铜形越界。片中的试移只在 3D 模型中演示，未写入工程。

**仅供复核，不能直接投板。** 仍需处理板边间距、连接与铺铜，完成 DRC 和生产前复核。

## File integrity

These are review snapshots. Resolve edge clearance, routing and copper pours, then run design rule and fabrication checks before manufacturing. Local file paths were removed from the publication copies. Component, pad, net, trace, via and rule data were verified against each source board.

ZIP SHA-256 · `77d0351f62c3e44b43e578e81b9aa51fb8ee011fc6b27bd8633bad50e35c973b`
