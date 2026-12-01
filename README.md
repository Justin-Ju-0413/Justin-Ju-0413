# 巨嘉兴 · Justin Ju

香港城市大学电机工程系 MPhil 学生 · [个人主页](https://justin-ju-0413.github.io/) · [English](./README.en.md)

我研究 RISC-V 加速器上的数据搬运。在华南理工大学做毕业设计时，我把一个 INT8 卷积阵列接到了蜂鸟 E203 上。现在，我用 Chipyard 和 Gemmini 追踪推理过程中数据怎样在处理器、片上存储和计算阵列之间移动。

![数据从片上存储沿着多条通路流向计算阵列的插画](./.github/dataflow-banner.webp)

## 两次解码之间，哪些数据值得留在片上？

Mamba-2 的每一步都会用到上一步留下的状态。把状态留在片上 SRAM 可以省下一次写回和读入，却也会挤占下一次矩阵投影的空间。我用真实权重在 CPU 上复算了第一层的两个解码步，再用合成状态在 Gemmini 上比较两种放置方式，看省下的搬运能否抵消重新分块的代价。

我也从 BERT-Tiny 的前馈层选取分块，对两段矩阵投影和中间由主机执行的激活分别计时，再看投影宽度怎样影响完成同一块计算的总用时。

## 我的第一个 RISC-V 加速器

这个 4 × 4 处理单元阵列通过 NICE 接口连接蜂鸟 E203，使用 INT8 输入和 INT32 累加。仓库里可以找到 RTL 回归、SoC 联调和 FPGA 上板准备的步骤。后续的 NICE v2 小原型可以单独测试把一个字载入片上缓冲区，再读回缓冲区状态。[运行 CNN 加速器](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/blob/main/docs/QUICKSTART.md) · [查看 NICE v2 原型](https://github.com/Justin-Ju-0413/riscv_cnn_accelerator/releases/tag/mphil-nice-v2-poc-v0.1.0)

## 我做的本地工具

- **AIUsageTracker Desktop** 把不同 AI 工具的 Token 用量汇到一个 Windows 面板。可以从年度趋势点进某个月，再按来源和模型查看。仓库附有合成数据演示。[打开用量面板项目](https://github.com/Justin-Ju-0413/AIUsageTracker-Desktop)
- **AIHome** 把散落在项目里的 `AGENTS.md` 和 `SKILL.md` 放到同一块看板上，也可以切到关系图查看依赖。[试用示例工作区](https://github.com/Justin-Ju-0413/aihome#getting-started--快速开始)
- **MoneyNote** 是一款本地优先的记账应用，支持导入账单和核对重复流水。[打开快速开始](https://github.com/Justin-Ju-0413/moneynote#-快速开始)
- **ComfyUI AMD ROCm Kit** 收录了我在 Windows 和 Radeon RX 9070 XT 上使用的固定版本、模型清单和工作流。[查看部署步骤](https://github.com/Justin-Ju-0413/comfyui-amd-rocm-kit#quick-start--最短使用路径)

欢迎在对应仓库的 Issues 里交流实验复现或工具使用问题。
