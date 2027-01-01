# 智能鱼缸喂食与照明控制系统

[![MCU](https://img.shields.io/badge/MCU-STM32F103C8T6-03234B?style=flat-square)](https://www.st.com/en/microcontrollers-microprocessors/stm32f103c8.html)
[![Framework](https://img.shields.io/badge/Framework-STM32%20HAL-0091FF?style=flat-square)](smart_system/Drivers/)
[![IDE](https://img.shields.io/badge/IDE-Keil%20MDK%205-00A3A3?style=flat-square)](smart_system/MDK-ARM/smart_fisher.uvprojx)
[![Language](https://img.shields.io/badge/Language-C-A8B9CC?style=flat-square&logo=c)](smart_system/User/)
[![License](https://img.shields.io/badge/License-MIT-4CAF50?style=flat-square)](LICENSE)

这是一套基于 STM32F103C8T6 的鱼缸控制器。DS1302 提供时间，SG90 舵机按计划投喂，鱼缸灯和植物补光灯分别定时开关。通过 OLED 和五个按键即可查看水位、调整计划或手动投喂。

[硬件资料](#硬件资料) · [快速开始](#快速开始) · [日常操作](#日常操作) · [接线与标定](#接线与标定) · [固件结构](#固件结构)

<p align="center">
  <a href="PCB图片/3D顶层.png"><img src="PCB图片/3D顶层.png" alt="PCB 顶层 3D 预览，展示主控插座、按键、指示灯和 OLED 接口" width="840"></a>
  <br>
  <sub>PCB 顶层 3D 预览 · 点击图片查看原图</sub>
</p>

## 硬件资料

| 用途 | 文件 |
| --- | --- |
| 查看元件布局 | [顶层 3D](PCB图片/3D顶层.png) · [底层 3D](PCB图片/3D底层.png) |
| 核对走线 | [顶层布线](PCB图片/顶层.png) · [底层布线](PCB图片/底层.png) |
| 核对电路与接口 | [电路原理图 PDF](PCB原理图_SCH_Schematic2_1_2026-04-20.pdf) |
| 修改设计或制板 | [嘉立创 EDA 工程和 Gerber 压缩包](PCB工程文件和制版文件/) |

## 快速开始

工程使用 Keil MDK 5 和 ARM Compiler 5.06 update 7（build 960）。器件包为 `Keil.STM32F1xx_DFP.2.4.1`，CMSIS CORE 组件来自 `ARM.CMSIS.4.5.0`。如 Keil 提示缺少组件，可通过 Pack Installer 安装对应版本。

1. 按[引脚表](#接线与标定)接线。SG90 使用能满足负载电流的 5 V 电源，与主控共地。首次调试先让料仓保持空置。
2. 打开 [`smart_fisher.uvprojx`](smart_system/MDK-ARM/smart_fisher.uvprojx)，选择 `smart_fisher` 目标，执行 `Project → Rebuild all target files`。编译成功后可在 `smart_system/MDK-ARM/smart_fisher/` 找到 `smart_fisher.hex`。
3. 通过 SWD 连接 ST-Link，在 Keil 中选择 `ST-Link Debugger` 和 `SW` 接口，执行 `Flash → Download`，随后复位开发板。
4. 核对 OLED 上的日期和时间，在主界面短按 `K1`。确认舵机能顺畅摆动并回到中位，再装入少量饲料测试单次出料量。

### 首次校时

启动时，固件会保留 DS1302 的有效时间。检测到停振、读取失败或时间无效时，固件会尝试写入编译时间。按键菜单用于设置运行计划，校时需通过固件完成。

如需用电脑时间近似校时，将 [`app_internal.h`](smart_system/User/app_internal.h) 中的 `APP_RTC_SYNC_FROM_BUILD_AT_BOOT` 临时设为 `1U`，完整重编译、烧录并启动一次。随后改回 `0U`，重新编译并烧录，避免每次复位都回到编译时刻。

## 日常操作

上电时优先加载 Flash 中保存的有效配置。首次运行或配置校验失败时，固件采用 [`app_controller.c`](smart_system/User/app_controller.c) 中的默认值。

| 项目 | 默认设置 | 调整范围与行为 |
| --- | --- | --- |
| 自动喂食 | 每天 08:30、18:30 | 每天 1～3 个时点，启用第三个时点时预设为 21:00 |
| 单次投喂量 | 舵机摆动 2 次 | 每次 1～5 次，手动和定时喂食共用此设置 |
| 鱼缸灯 | 08:00–22:00 | TIM3 输出 PWM，开启时占空比为 90% |
| 植物补光灯 | 09:00–17:00 | GPIO 独立控制开关 |

两路灯都支持跨午夜运行。例如，将开启时间设为 22:00、关闭时间设为 06:00，灯会亮到次日清晨。将同一路灯的开关时间设为相同值即可全天关闭。

### 按键与保存

| 按键 | 主界面 | 设置菜单 |
| --- | --- | --- |
| `K0` | 进入鱼缸灯设置 | 依次切换到补光灯、喂食设置，再按一次保存并退出 |
| `K1` | 手动喂食一次 | 增加当前值，长按连续增加 |
| `K2` | — | 减少当前值，长按连续减少 |
| `K3` / `K4` | — | 选择上一个或下一个字段，小时和分钟可分别调整 |

修改后的参数会立即参与调度。要让设置在断电后保留，请在喂食设置页按 `K0` 返回主界面。

### 定时喂食注意事项

固件按小时和分钟匹配计划，错过的时点不会补喂。当天的触发记录保存在 RAM 中，若在计划触发的同一分钟内复位，可能再次投喂。请错开各个喂食时点，舵机忙时收到的新请求会被忽略。

OLED 上的“喂食 x/y”表示当天已触发的计划数和计划总数。手动喂食不计入该数字。

## 接线与标定

| 模块 | STM32 引脚 | 接口说明 |
| --- | --- | --- |
| OLED | `PB8` / `PB9` | SCL / SDA，软件 I²C，上拉至 3.3 V |
| DS1302 | `PB12` / `PB13` / `PB14` | CE / CLK / DAT |
| SG90 | `PA8` | TIM1_CH1，舵机控制信号 |
| 鱼缸灯 / 补光灯 | `PB1` / `PB6` | TIM3_CH4 / GPIO |
| 水位传感器 | `PA5` | ADC1_IN5，模拟输入电压应在 0～VDDA 范围内 |
| 红 / 黄 / 绿指示灯 | `PA6` / `PA7` / `PB0` | TIM3_CH1 / CH2 / CH3 |
| K0 / K1 / K2 / K3 / K4 | `PA0` / `PA2` / `PA4` / `PB11` / `PC14` | 五个独立按键 |
| SWDIO / SWCLK | `PA13` / `PA14` | ST-Link 下载与调试 |

### 水位标定

固件对 ADC 读数做平滑处理，默认水位越高，读数越大。OLED 显示相对水位，读数从 1200 到 2000 线性映射为 0% 到 100%，超出范围时显示对应端点值。

| 平滑后的 ADC 读数 | 水位状态 | 指示灯 |
| --- | --- | --- |
| 小于 1200 | 干燥 | 红 |
| 1200～1799 | 低水位 | 绿 |
| 1800～1999 | 中水位 | 黄 |
| 2000 及以上 | 高水位 | 红 |

干燥和高水位都会亮红灯，可结合 OLED 百分比区分。更换传感器后，先记录干燥和各目标水位下的稳定读数，再调整 [`app_internal.h`](smart_system/User/app_internal.h) 中的 `APP_WATER_ADC_*` 阈值和百分比上下限。

## 固件结构

[主程序](smart_system/Core/Src/main.c)完成外设初始化后，在裸机主循环中调用 [`AppController_Task()`](smart_system/User/app_controller.c)。按键和舵机状态随主循环更新，约每 200 ms 采样一次水位、读取时钟、检查计划并刷新显示。

| 源码入口 | 职责 |
| --- | --- |
| [`app_menu.c`](smart_system/User/app_menu.c) | 按键消抖、长按连发、设置菜单和 OLED 显示 |
| [`app_schedule.c`](smart_system/User/app_schedule.c) · [`app_time.c`](smart_system/User/app_time.c) | RTC 初始化、时间计算、灯光时段与每日投喂调度 |
| [`app_device.c`](smart_system/User/app_device.c) | 舵机状态机、灯光输出、水位采样与指示灯 |
| [`app_storage.c`](smart_system/User/app_storage.c) | 参数范围检查、Flash 读写与校验 |
| [`Hardware/`](smart_system/Hardware/) · [`smart_fisher.ioc`](smart_system/smart_fisher.ioc) | OLED、DS1302 驱动与 STM32CubeMX 外设配置 |

配置占用片内 Flash 的最后一页。对于 64 KB 的芯片，地址范围为 `0x0800FC00–0x0800FFFF`。目前 Keil 工程的链接范围包含该页，扩展固件时应预留这段空间并检查 MAP 文件。整片擦除会清空用户设置。

## 许可证

原创代码和说明文档采用 [MIT 许可证](LICENSE)。STM32 HAL、CMSIS、江协科技 OLED 驱动等第三方组件的来源和许可见 [第三方声明](THIRD_PARTY_NOTICES.md)。
