# 你好，我是 c 👋

专注于 **智能移动机器人全栈开发、嵌入式硬件/固件、机电结构设计（CAD/3D 打印）与自动化控制** 的工程实践者。习惯将每一个项目从 **电路设计 / 机械建模 / 底层代码** 到 **仿真量化验证、自动化 CI 与中英双语技术文档** 完整闭环开源。

[![ROS 2](https://img.shields.io/badge/ROS_2-Humble-22314E?logo=ros&logoColor=white)](https://github.com/cc1234-stacky/ros2-mobile-robot-handbook)
[![KiCad / JLCEDA](https://img.shields.io/badge/PCB-KiCad_%2F_JLCEDA_Pro-00979D)](#精选开源工程)
[![Build123d / CAD](https://img.shields.io/badge/CAD-Build123d_STEP_%2F_DXF-1F6FEB)](#精选开源工程)
[![OpenCV](https://img.shields.io/badge/Vision-OpenCV_%2F_3D_Mapping-5C3EE8?logo=opencv&logoColor=white)](#精选开源工程)
[![C / 8051 / PLC](https://img.shields.io/badge/Embedded-C_%2F_8051_%2F_Siemens_PLC-00646E)](#精选开源工程)
[![CSDN Blog](https://img.shields.io/badge/CSDN-技术博客-FC5531)](https://blog.csdn.net/husshhssh)

---

## 精选开源工程

| 仓库 | 核心技术栈与量化成果 | 配套技术长文 |
| :--- | :--- | :---: |
| **[ros2-mobile-robot-handbook](https://github.com/cc1234-stacky/ros2-mobile-robot-handbook)** `v1.0.0` | **智能循迹、单目视觉三维建模与避障移动机器人全栈工程**<br>• 自研 **`100×70 mm` 0-DRC 双面 PCB 载板**（33 器件 / 28 网络全连通 / `0 Ω` 单点共地 / `1000 μF` 防欠压）+ 嘉立创导入包 & 4 阶段 Bring-Up 报告<br>• **3 套 0-DFM 免支撑 3D 打印支架** + **19 件套 0 干涉整车总成** + **ISO A3 2D 工程图（`.DXF`）** + REP-103 `URDF`<br>• **单目视觉 2D 巡线与 3D 空间建模**（`2,417` 彩色体素，含噪 3D RMSE **`5.05 mm`**）；视觉融合紧弯 **RMSE `-19.7%` / 超调 `-30.8%`**<br>• ROS 2 `colcon` 功能包 + GitHub Actions CI **6/6 全通过**（20 项单测 + 58 项工程产物审计） | [CSDN `v1.0.0` 长文](https://blog.csdn.net/husshhssh/article/details/172630502) |
| **[embedded-control-engineering-lab](https://github.com/cc1234-stacky/embedded-control-engineering-lab)** | **嵌入式 MCU、工业 PLC 与神经网络软测量工程合集**<br>• **8051 底层外设 4 合 1**：`74LS373+6116` 外部 SRAM 扩展、`ADC0809/DAC0832`（含 Proteus 工程）、`11.0592 MHz` 交通灯状态机与串口遥测、双 `74HC595` `8×8` 点阵动态滚动 GIF<br>• **西门子 S7-300 PLC 温控（AWL）**：`FC105` 与手动标度等价校核，滞环优化减少 **`77.5%`** 触点开关磨损<br>• **零工具箱动量 BP 神经网络软测量（MATLAB + 无泄漏 Python）**：PTA **`MRE 0.79%`**、HDPE **`MRE 0.04%`**<br>• GitHub Actions CI **5/5 全通过** | 即将上线 CSDN |

---

## 技术栈速览

- **硬件与 EDA**：嘉立创 EDA 专业版、KiCad、Multisim、Proteus、万用表/示波器 Bring-Up、电源树热耗与 DRC 校核
- **嵌入式与工控**：C / C++、AT89C51 / STC89C52、Arduino / ESP8266（UART/SPI/I2C/PWM/ADC/中断 FSM）、西门子 S7-300 AWL 语句表
- **机器人与视觉**：Ubuntu Linux、ROS 2 Humble（`colcon`、`URDF`、`PointCloud2`）、Python、OpenCV、单目视觉 IPM / ORB-SfM / ONNX 深度建图、PID 闭环控制
- **结构与建模**：Build123d (OpenCASCADE B-Rep `.STEP`/`.STL`)、FDM 3D 打印 DFM 校核、`ezdxf` ISO 2D 工程出图、MATLAB 仿真与神经网络建模
- **工程化与文档**：Git / GitHub Actions CI、Markdown / Mermaid / LaTeX、中英文双语技术手册与故障排查 SOP

---

## 联系与交流

- **CSDN 技术博客**：[https://blog.csdn.net/husshhssh](https://blog.csdn.net/husshhssh)
- **GitHub**：[@cc1234-stacky](https://github.com/cc1234-stacky)
