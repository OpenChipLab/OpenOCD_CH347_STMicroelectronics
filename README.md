# STM32CubeIDE OpenOCD：CH347 适配分支

这是 [STMicroelectronics/OpenOCD](https://github.com/STMicroelectronics/OpenOCD) 的 fork，基于 `openocd-cubeide-r6`。此分支[增加了 CH347 接口支持](https://github.com/OpenChipLab/OpenOCD_CH347_STMicroelectronics/commit/e4723dc)。**这是 OpenChipLab 的分支，不是 ST 官方发行版，也不会自动出现在 STM32CubeIDE 安装的 OpenOCD 里。**

- 已有 ST-Link 或只想用 CubeIDE 的标准调试流程：看 [ST 上游仓库](https://github.com/STMicroelectronics/OpenOCD)。
- 需要评估 CH347：确认运行的是本分支的构建，按实际探头和目标选择接口及目标脚本。先验证连接与器件识别，再做烧录。编译选项、驱动和脚本路径要对应同一构建。
- 使用或构建 OpenOCD：参考 [OpenOCD 手册](https://openocd.org/doc/html/index.html)。下方保留原始 ST 分支说明及许可信息。


[更多 OpenChipLab 工具](https://github.com/OpenChipLab)


---

## STMicroelectronics/OpenOCD

### 1. Overview
The Open On-Chip Debugger (OpenOCD) is a free software aiming to provide debugging, in-system programming and boundary-scan testing.

To be used within STM32CubeIDE, STMicroelectronics modified OpenOCD to support:
* All STM32 MCU and MPU devices
* All ST-Link variants and features

STMicroelectronics is actively working at merging these modifications in the official OpenOCD.
In the mean time, these modifications are available in this repository.

This software component is licensed under GNU General Public License v2

For more information regarding OpenOCD please refer to:
* the original [README](README)
* OpenOCD [website](http://openocd.org/) or documentation: [HTML](http://openocd.org/doc/html/index.html) - [PDF](http://openocd.org/doc/pdf/openocd.pdf)

### 2. Contributing guide
This part serves as a checklist before contributing to this repository.

##### Before opening an issue
To report a bug/request please file an issue in the right repository
(example for [OpenOCD](https://github.com/STMicroelectronics/OpenOCD/issues/new)).
But check the following boxes before posting an issue:

- [ ] `Make sure you are using the latest commit (major releases are Tagged, but corrections are available as new commits).`
- [ ] `Make sure your issue is not already reported/fixed on GitHub or discussed on a previous Issue.` Don't forget to browse into the **Closed** Issues.

##### Pull Requests
For the moment, the Pull Request feature is not deployed. STMicroelectronics is working on a Contributor License Agreement procedure

**Copyright &copy; 2022 STMicroelectronics. All rights reserved.**
