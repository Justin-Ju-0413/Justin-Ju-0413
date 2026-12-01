# Justin Ju · 巨嘉兴

MPhil student in Electrical Engineering at City University of Hong Kong · [Personal website](https://justin-ju-0413.github.io/?lang=en) · [中文](./README.md)

I study data movement in RISC-V accelerators. For my undergraduate project at South China University of Technology, I connected an INT8 convolution array to the Hummingbird E203. I now use Chipyard and Gemmini to trace how data moves between the host processor, on-chip memory and the compute array during inference.

![Illustration of data moving from on-chip memory to a compute array](./.github/dataflow-banner.webp)

## What should stay on chip between decoding steps?

Each Mamba-2 decoding step needs state from the previous one. Keeping that state in SRAM saves a round trip to memory, but leaves less room for the next matrix projection. I ran a two-step CPU reference for the first layer using the model weights. On Gemmini, I use synthetic state to test whether the traffic saved by keeping it on chip outweighs the cost of changing the projection tiles.

I also work with tiles from the feed-forward block in BERT-Tiny. I timed the two matrix projections and the host-side activation between them separately, then varied the projection width to see how long it took to finish the same work.

## My first RISC-V accelerator

I connected a 4 × 4 processing-element array to the Hummingbird E203 through its NICE interface, with INT8 inputs and INT32 accumulation. The repository covers RTL regression, SoC integration and the setup for FPGA bring-up. A later NICE v2 prototype lets you load a single word into a scratchpad and read back its status. [Run the CNN accelerator](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/main/docs/QUICKSTART.md) · [Explore the NICE v2 prototype](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/releases/tag/mphil-nice-v2-poc-v0.1.0)

## Tools I build for local use

- **AIUsageTracker Desktop** brings token usage from several AI tools into one Windows dashboard. Drill down from a year to a month, then explore usage by source and model. A demo runs on synthetic data. [Open the project](https://github.com/Justin-Ju-0413/AIUsageTracker-Desktop)
- **AIHome** collects the `AGENTS.md` and `SKILL.md` files scattered across projects into a board, with a graph for exploring dependencies. [Try the demo workspace](https://github.com/Justin-Ju-0413/aihome#getting-started--快速开始)
- **MoneyNote** is a local-first finance app for importing bills and checking duplicate transactions. [Get started](https://github.com/Justin-Ju-0413/moneynote#-快速开始)
- **ComfyUI AMD ROCm Kit** collects the pinned versions, model manifests and workflows I use on Windows with a Radeon RX 9070 XT. [See the setup guide](https://github.com/Justin-Ju-0413/comfyui-amd-rocm-kit#quick-start--最短使用路径)

Questions about reproducing an experiment or running a tool are welcome in the relevant repository’s Issues.
