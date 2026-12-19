# HPM6E00_FUII_PORT 用户使用手册 UG

适用于上海先楫半导体 HPM6E00 系列高性能微控制器

![封面 Logo](HPM6E00_FULL_PORT_UG_V1.0/images/cover_logo.png)

文档版本：Rev1.0（2024/08/05）

> 原文 PDF：`HPM6E00_FULL_PORT_UG_V1.0.pdf`  
> 文中板卡名称按原文写作 **HPM6E00_FUII_PORT**。

---

## 目录

- [表格目录](#表格目录)
- [图片目录](#图片目录)
- [第一章 HPM6E00_FUII_PORT 简介](#第一章-hpm6e00_fuii_port-简介)
- [第二章 硬件电路](#第二章-硬件电路)
  - [2.1 电路模块介绍](#21-电路模块介绍)
    - [2.1.1 系统架构](#211-系统架构)
    - [2.1.2 电源](#212-电源)
    - [2.1.3 树莓派扩展 IO 接口](#213-树莓派扩展-io-接口)
    - [2.1.4 DEBUG 接口](#214-debug-接口)
    - [2.1.5 USB 接口](#215-usb-接口)
    - [2.1.6 JTAG 接口](#216-jtag-接口)
    - [2.1.7 按键](#217-按键)
    - [2.1.8 LED](#218-led)
    - [2.1.9 CAN 接口](#219-can-接口)
    - [2.1.10 EtherCAT 端口](#2110-ethercat-端口)
    - [2.1.11 TSN 端口](#2111-tsn-端口)
    - [2.1.12 SPI LCD 屏](#2112-spi-lcd-屏)
    - [2.1.13 BOOT 拨码开关设置](#2113-boot-拨码开关设置)
- [第三章 软件开发套件](#第三章-软件开发套件)
  - [3.1 简介](#31-简介)
  - [3.2 环境以及依赖](#32-环境以及依赖)
  - [3.3 开发工具](#33-开发工具)
  - [3.4 sdk_env / Segger Embedded Studio For RISC-V 使用快速指南](#34-sdk_env--segger-embedded-studio-for-risc-v-使用快速指南)
  - [3.5 版本信息](#35-版本信息)
- [第四章 免责声明](#第四章-免责声明)

### 表格目录

| 表号 | 名称 |
| --- | --- |
| 表 1 | 主要器件位号对应器件功能名称 |
| 表 2 | P1 连接器列表 |
| 表 3 | JTAG 接口 |
| 表 4 | 启动配置表 |
| 表 5 | 版本信息 |

### 图片目录

| 图号 | 名称 |
| --- | --- |
| 图 1 | 顶层器件位置图 |
| 图 2 | 底层器件位置图 |
| 图 3 | HPM6E00_FUII_PORT 硬件设计框图 |
| 图 4 | 设备管理器中查看端口号 |
| 图 5 | 安装 FTDI 驱动 |
| 图 6 | 查看 Windows 设备管理器 |
| 图 7 | sdk_env 创建工程方式 |
| 图 8 | 打开 sdk prompt |
| 图 9 | 构建目标板工程 |
| 图 10 | 构建目标板 flash_xip 工程 |
| 图 11 | generate_project 帮助 |
| 图 12 | Segger Embedded Studio dynamic_mac_switch 工程 |
| 图 13 | Segger Embedded Studio 打开 dynamic_mac_switch 工程 |
| 图 14 | Segger Embedded Studio 编译 dynamic_mac_switch 工程 |
| 图 15 | Segger Embedded Studio 修改 GDB server 配置 |
| 图 16 | Segger Embedded Studio 调试 dynamic_mac_switch 工程 |
| 图 17 | Segger Embedded Studio 配置串口 |
| 图 18 | Segger Embedded Studio 连接串口 |
| 图 19 | Segger Embedded Studio 打开串口 |
| 图 20 | Segger Embedded Studio 运行 dynamic_mac_switch |
| 图 21 | start_gui 工具 |
| 图 22 | GUI project generator 工具操作界面 |
| 图 23 | dynamic_mac_switch 工程 |

---

## 第一章 HPM6E00_FUII_PORT 简介

HPM6E00_FUII_PORT 板的顶层器件位置如图 1 所示，底层器件位置如图 2 所示。表 1 给出了器件位置对应器件的名称。

![图 1：顶层器件位置图](HPM6E00_FULL_PORT_UG_V1.0/images/fig_01.png)

**图 1：顶层器件位置图**

![图 2：底层器件位置图](HPM6E00_FULL_PORT_UG_V1.0/images/fig_02.png)

**图 2：底层器件位置图**

**表 1：主要器件位号对应器件功能名称**

| 序号 | 名称 | 序号 | 名称 |
| --- | --- | --- | --- |
| 1 | RJ45 | 2 | 百兆网口变压器 |
| 3 | EtherCAT PHY | 4 | RJ45 |
| 5 | 百兆网口变压器 | 6 | EtherCAT PHY |
| 7 | RJ45 | 8 | 百兆网口变压器 |
| 9 | EtherCAT PHY | 10 | 超级电容器 |
| 11 | 拨码开关 | 12 | JTAG DEBUG 接口 |
| 13 | 树莓派接口 | 14 | SPI LCD 屏 |
| 15 | HPM6E80IVM1 | 16 | NorFlash |
| 17 | TSN PHY | 18 | 千兆网口变压器 |
| 19 | RJ45 | 20 | TSN PHY |
| 21 | 千兆网口变压器 | 22 | RJ45 |
| 23 | TSN PHY | 24 | 千兆网口变压器 |
| 25 | RJ45 | 26 | CAN 芯片 |
| 27 | CAN7 接口 | 28 | CAN 芯片 |
| 29 | CAN6 接口 | 30 | CAN 芯片 |
| 31 | CAN5 接口 | 32 | CAN 芯片 |
| 33 | CAN4 接口 | 34 | CAN 芯片 |
| 35 | CAN3 接口 | 36 | CAN 芯片 |
| 37 | CAN2 接口 | 38 | CAN 芯片 |
| 39 | CAN1 接口 | 40 | CAN 芯片 |
| 41 | CAN0 接口 | 42 | 用户按键 |
| 43 | 用户按键 | 44 | 用户按键 |
| 45 | 用户按键 | 46 | WAKEUP 按键 |
| 47 | RESET 按键 | 48 | BOOT 拨码开关 |
| 49 | USB Type-C 接口 | 50 | USB Type-C DEBUG 接口 |
| 51 | LCD 屏接口 |  |  |

---

## 第二章 硬件电路

HPM6E00_FUII_PORT 电源输入由 Debug Type-C 接口或者 USB Type-C 提供，供电不能超过 5.5V，防止过压导致板上器件损坏。I/O 接口是 3.3V 电平，如外接其他设备，需确保电平匹配，如不匹配可能导致不能正常工作或损坏芯片。

### 2.1 电路模块介绍

#### 2.1.1 系统架构

HPM6E00_FUII_PORT 系统架构如图 3 所示。

![图 3：HPM6E00_FUII_PORT硬件设计框图](HPM6E00_FULL_PORT_UG_V1.0/images/fig_03.png)

**图 3：HPM6E00_FUII_PORT 硬件设计框图**

#### 2.1.2 电源

HPM6E00_FUII_PORT 具有两种供电方式，可以选择 Debug USB Type-C 或 USB0 OTG Type-C 接口来为整板供电。

#### 2.1.3 树莓派扩展 IO 接口

HPM6E00_FUII_PORT 板载一排扩展 IO，即排针 P1。接口机械尺寸与 RASPBERRY-PI 兼容。接口信号列表如表 2 所示。

**表 2：P1 连接器列表**

| 引脚名 | 功能名 | 连接器编号 | 连接器编号 | 功能名 | 引脚名 |
| --- | --- | ---: | ---: | --- | --- |
|  | 3.3V | 1 | 2 | 5.0V |  |
| PF22 | SDA1 | 3 | 4 | 5.0V |  |
| PF23 | SCL1 | 5 | 6 | GND |  |
|  | GPIO7 | 7 | 8 | TXD | PF16 |
|  | GND | 9 | 10 | RXD | PF17 |
|  | GPIO0 | 11 | 12 | GPIO1 | PF19 |
| PY0 | GPIO2 | 13 | 14 | GND |  |
| PY1 | GPIO3 | 15 | 16 | GPIO4 | PF24 |
|  | 3.3V | 17 | 18 | GPIO5 | PF31 |
| PY7 | MOSI | 19 | 20 | GND |  |
| PY6 | MISO | 21 | 22 | GPIO6 | PA22 |
| PY4 | SCLK | 23 | 24 | CE0 | PY5 |
|  | GND | 25 | 26 | CE1 |  |
| PY3 | SDA0 | 27 | 28 | SCL0 | PY2 |
|  | GPIO21 | 29 | 30 | GND |  |
|  | GPIO22 | 31 | 32 | GPIO26 |  |
| PZ0 | GPIO23 | 33 | 34 | GND |  |
| PZ1 | GPIO24 | 35 | 36 | GPIO27 | PZ3 |
| PZ2 | GPIO25 | 37 | 38 | GPIO28 | PZ4 |
|  | GND | 39 | 40 | GPIO29 | PZ5 |

注：P1 机械尺寸和管脚功能与 RASPBERRY-PI 兼容，用户如果想驱动 RASPBERRY-PI 扩展板时请先查看扩展板与 P1 管脚功能是否能够匹配，确认功能无误后就可以开启自己的 DIY 之旅了。

#### 2.1.4 DEBUG 接口

J3 是 HPM6E00_FUII_PORT 板上的 USB 转 Uart 接口，连接器类型是 Type-C，通过 U9 CH340E 芯片连接 MCU Uart0 接口。注意：使用该接口时需要安装 CH340 驱动，安装完成后连接到 PC 时在设备管理器中可以看到端口号，如图 4 所示：

![图 4：设备管理器中查看端口号](HPM6E00_FULL_PORT_UG_V1.0/images/fig_04.png)

**图 4：设备管理器中查看端口号**

#### 2.1.5 USB 接口

J2 是 HPM6E00_FUII_PORT 板上的 USB0 接口，连接器类型是 Type-C。支持 USB 2.0 OTG。同时支持 USB 串行启动和 ISP，即通过 USB 给芯片下载 bin 文件，下载工具通过官网获取。

#### 2.1.6 JTAG 接口

HPM6E00_FUII_PORT 提供 20Pin 牛角插座 JTAG 接口 (CN1) 连接芯片的 DEBUG 口，引脚分布如表 3 所示。

**表 3：JTAG 接口**

| 功能 | 物理管脚 | 物理管脚 | 功能 |
| --- | ---: | ---: | --- |
| VREF | 1 | 2 | VREF |
| TRST | 3 | 4 | GND |
| TDI | 5 | 6 | GND |
| TMS | 7 | 8 | GND |
| TCK | 9 | 10 | GND |
| NC | 11 | 12 | GND |
| TDO | 13 | 14 | GND |
| NC | 15 | 16 | GND |
| NC | 17 | 18 | GND |
| NC | 19 | 20 | GND |

#### 2.1.7 按键

HPM6E00_FUII_PORT 板载六个按键，2 个拨码开关。SW3 为 RESET 按键，SW3 为 WAKEUP 按键，SW4、SW5、SW6、SW7 均为 USER 按键，SW6 为 BOOT 拨码开关，SW1 为 ETHERCAT 直驱输入数字 IO 拨码开关。

USER KEY 连接主控 PE2、PE5、PE6、PE7，默认上拉，用户可以使用该按键做功能实现。RESET 用于芯片硬件复位，拉低有效。WAKEUP 按键用于唤醒芯片，该按键连接到芯片的 wakeup 管脚，专用于芯片唤醒，默认下拉，高电平有效。即芯片通过程序休眠后，按住按键，保持高电平一段时间 (24M 8 个 clk) 后唤醒。更多 WAKEUP 的使用请参考 HPM6E00 用户手册。

#### 2.1.8 LED

HPM6E00_FUII_PORT 板载 LED 功能如下。其中，LED19 为电源指示灯，LED22、LED23 为 USER 灯，LED24、LED25、LED26、LED27、LED28、LED29、LED30、LED31 为 CAN 工作状态指示灯，LED6、LED7、LED8、LED9、LED10、LED11、LED12、LED13、LED14、LED15、LED16、LED17、LED18 为 EtherCAT 直驱输出指示灯。

#### 2.1.9 CAN 接口

J5、J6、J7、J8、J9、J10、J11、J12 是 HPM6E00_FUII_PORT 板上的 CAN 接口，该接口使用 3.81 间距接插件，方便用户使用 CAN 功能，其中 CAN 芯片选用 TJA1042T/3。

#### 2.1.10 EtherCAT 端口

HPM6E00_FUII_PORT 提供三个 EtherCAT 端口，其中 P0 为输入端口，HPM6E00_FUII_PORT 使用 3 颗 PHY 芯片（JL1111）通过 MII 接口连接 MCU，支持百兆，提供 EtherCAT 功能。同时，EtherCAT 部分，搭载一颗 I2C 接口 EEPROM，用于存储 EtherCAT 信息。

#### 2.1.11 TSN 端口

HPM6E00_FUII_PORT 提供三个 TSN 端口，HPM6E00_FUII_PORT 使用 3 颗 PHY（YT8531C）芯片通过 RGMII 接口与 MCU 相连，各端口支持 1000/100/10M。

#### 2.1.12 SPI LCD 屏

HPM6E00_FUII_PORT 板载 SPI LCD 屏（J4），支持 172x320 像素。屏幕与板子通过 8pin FPC 线连接，或者，通过 12PIN 屏幕排线直接焊接到板子上。默认为 FPC 线连接。

#### 2.1.13 BOOT 拨码开关设置

芯片默认是通过拨码开关设置对应 `BOOT_MODE[1:0]=[PA03:PA02]` 引脚选择启动模式，配置如表 4 所示。

**表 4：启动配置表**

| 拨码开关 [1:0] | 启动模式 | 说明 |
| --- | --- | --- |
| OFF OFF | XPI NOR FLASH 启动 | 从连接在 XPI0 上的串行 NOR FLASH 启动（芯片内部自带 FLASH） |
| OFF ON | 在系统编程（ISP）/串行启动 | 从 UART0/USB0 上烧写固件、OTP，或从 UART0/USB0 启动 |
| ON OFF | 在系统编程（ISP）/串行启动 | 从 UART0/USB0 上烧写固件、OTP，或从 UART0/USB0 启动 |
| ON ON | 保留模式 | 保留模式 |

---

## 第三章 软件开发套件

### 3.1 简介

HPM SDK（HPM 软件开发套件，以下简称 SDK）是基于 BSD 3-Clause 许可证，针对 HPM 出品的系列 SoC 底层驱动软件包，提供了 SoC 上所集成 IP 模块底层驱动代码，集成多种中间件与 RTOS。

### 3.2 环境以及依赖

- 使用 sdk_env 工具。
- 手工搭建 SDK 开发环境，具体请参考 SDK 目录下 `README.md` 文件。

### 3.3 开发工具

SDK 支持第三方 IDE 开发，如 Segger Embedded Studio For RISC-V，该 IDE 可以在 Segger 官网下载最新版本。先楫半导体为开发者购买了商业的 license，用户可以通过邮件的方式，在 Segger 官网申请 license。

### 3.4 sdk_env / Segger Embedded Studio For RISC-V 使用快速指南

1. 下载安装 Segger Embedded Studio，版本号为 8.10
2. 下载最新版本 `sdk_env_vx.x.x.zip` 压缩包后解压（本文以 `sdk_env_v1.6.0` 为例）

注：解压目标路径中只可包含英文字母以及下划线，不可包含空格、中文等字符。

3. 运行 `sdk_env_v1.6.0\tools\FTDI_InstallDriver.exe` 以安装可用于调试的 FT2232 驱动。

![图 5：安装 FTDI 驱动](HPM6E00_FULL_PORT_UG_V1.0/images/fig_05.png)

**图 5：安装 FTDI 驱动**

正确安装驱动后，使用 USB Type-C 线缆将 HPM6E00_FUII_PORT 上的 J3 连接到 PC 后，在 Windows 设备管理器中应能看到一个 USB Serial Port 以及一个 Dual RS232-HS (Interface 0)，如图 6 所示：

![图 6：查看 Windows 设备管理器](HPM6E00_FULL_PORT_UG_V1.0/images/fig_06.png)

**图 6：查看 Windows 设备管理器**

4. sdk_env 目录下有两种创建工程的方式，即命令行工具和 GUI Project Generator 工具，用户可根据自己的喜好选择适合自己的方式。

![图 7：sdk_env创建工程方式](HPM6E00_FULL_PORT_UG_V1.0/images/fig_07.png)

**图 7：sdk_env 创建工程方式**

以命令行工具为例，双击打开 `sdk_env_v1.6.0` 下 `start_cmd.cmd`，该脚本将打开一个 Windows command prompt（以下将此 Windows cmd prompt 简称为 sdk prompt），如果之前步骤配置正确，将会看到如图 8 所示。

![图 8：打开 sdk prompt](HPM6E00_FULL_PORT_UG_V1.0/images/fig_08.png)

**图 8：打开 sdk prompt**

5. 在 sdk prompt 中切换路径至 SDK 具体的一个示例程序，以 `tsn_dynamic_mac_switch` 为例。

```text
cd SDK\sdk_env_v1.6.0\hpm_apps\customer\full_port\software\apps\tsn_simplest_switch
```

6. 运行以下命令进行支持目标板查询。

```text
generate_project -list
```

7. 确认目标板名称后（以 HPM6E00_FUII_PORT 为例）可以通过运行以下命令进行工程构建，若构建成功，将看到如下类似提示。

```text
generate_project -x F:\SDK\sdk_env_v1.6.0\hpm_apps\boards -b hpm6e00_full_port
```

![图 9：构建目标板工程](HPM6E00_FULL_PORT_UG_V1.0/images/fig_09.png)

**图 9：构建目标板工程**

注：`generate_project` 可以生成多种工程类型，如：`flash_xip`（链接完成后的应用程序将会在 flash 地址空间原地执行），`debug`（链接完成后的应用程序将会在片上 SRAM 中执行，掉电后程序不能保存）等。

![图 10：构建目标板 flash_xip 工程](HPM6E00_FULL_PORT_UG_V1.0/images/fig_10.png)

**图 10：构建目标板 flash_xip 工程**

注：当调试 flash 目标时，建议把启动配置（具体请参考表 4）拨为在系统编程（ISP）模式，以免 flash 内已烧录的程序对当前调试过程产生影响。

注：更多 `generate_project` 使用方法可以通过执行以下命令查看。

```text
generate_project -h
```

![图 11：generate_project 帮助](HPM6E00_FULL_PORT_UG_V1.0/images/fig_11.png)

**图 11：generate_project 帮助**

8. 当前目录下将生成名为 `HPM6E00_FUII_PORT_build` 的目录。该目录下 `segger_embedded_studio` 的目录中可找到 Segger Embedded Studio 的工程文件 `dynamic_mac_switch.emProject`，双击可打开该工程。

![图 12：Segger Embedded Studio dynamic_mac_switch 工程](HPM6E00_FULL_PORT_UG_V1.0/images/fig_12.png)

**图 12：Segger Embedded Studio dynamic_mac_switch 工程**

![图 13：Segger Embedded Studio 打开dynamic_mac_switch 工程](HPM6E00_FULL_PORT_UG_V1.0/images/fig_13.png)

**图 13：Segger Embedded Studio 打开 dynamic_mac_switch 工程**

9. 使用 Segger Embedded Studio 打开 `dynamic_mac_switch` 工程即可进行编译。

![图 14：Segger Embedded Studio 编译 dynamic_mac_switch 工程](HPM6E00_FULL_PORT_UG_V1.0/images/fig_14.png)

**图 14：Segger Embedded Studio 编译 dynamic_mac_switch 工程**

10. 编译完成后右击工程，选择 “Options”，在左侧栏 “Debug” 下选择 GDB Server，在 GDB Server Command Line 中修改为如下所示配置。

Note：`cmsis_dap.cfg` 只针对 cmsis-dap 调试器，其他调试请按照《HPM6E00EVK 用户使用手册》中描述修改相应的配置文件。

![图 15：Segger Embedded Studio 修改GDB server配置](HPM6E00_FULL_PORT_UG_V1.0/images/fig_15.png)

**图 15：Segger Embedded Studio 修改 GDB server 配置**

11. 使用 Segger Embedded Studio 进行 `dynamic_mac_switch` 调试。

![图 16：Segger Embedded Studio 调试 dynamic_mac_switch 工程](HPM6E00_FULL_PORT_UG_V1.0/images/fig_16.png)

**图 16：Segger Embedded Studio 调试 dynamic_mac_switch 工程**

12. 在 Segger Embedded Studio 中配置串口。

![图 17：Segger Embedded Studio 配置串口](HPM6E00_FULL_PORT_UG_V1.0/images/fig_17.png)

**图 17：Segger Embedded Studio 配置串口**

13. 在 Segger Embedded Studio 中连接串口。

![图 18：Segger Embedded Studio 连接串口](HPM6E00_FULL_PORT_UG_V1.0/images/fig_18.png)

**图 18：Segger Embedded Studio 连接串口**

14. 在 Segger Embedded Studio 中打开串口。

![图 19：Segger Embedded Studio 打开串口](HPM6E00_FULL_PORT_UG_V1.0/images/fig_19.png)

**图 19：Segger Embedded Studio 打开串口**

15. 运行 `dynamic_mac_switch`。

![图 20：Segger Embedded Studio 运行 dynamic_mac_switch](HPM6E00_FULL_PORT_UG_V1.0/images/fig_20.png)

**图 20：Segger Embedded Studio 运行 dynamic_mac_switch**

16. sdk_env 提供了 GUI project generator 工具，用户亦可使用该工具生成工程。

![图 21：start_gui 工具](HPM6E00_FULL_PORT_UG_V1.0/images/fig_21.png)

**图 21：start_gui 工具**

17. 双击打开 `start_gui`

18. 在 GUI project generator 界面中：

1. 使能 User Board Path
2. 找到 BOARD 所在的路径
3. 在 “BOARDS” 下拉列表中选择 `hpm6e00_full_port`
4. 使能 User Application Path
5. 找到程序所在的路径
6. 在 “SAMPLES” 下拉列表中选择 `dynamic_mac_switch`
7. 点击 “Generate Project” 按钮，即可生成 flash_xip 类型的 `dynamic_mac_switch` 工程
8. 点击 “Open with IDE” 即可打开 `dynamic_mac_switch` 工程

![图 22：GUI project generator工具操作界面](HPM6E00_FULL_PORT_UG_V1.0/images/fig_22.png)

**图 22：GUI project generator 工具操作界面**

![图 23：dynamic_mac_switch 工程](HPM6E00_FULL_PORT_UG_V1.0/images/fig_23.png)

**图 23：dynamic_mac_switch 工程**

### 3.5 版本信息

**表 5：版本信息**

| 日期 | 版本 | 描述 |
| --- | --- | --- |
| 2024/08/05 | Rev1.0 | 初版发布。 |

---

## 第四章 免责声明

上海先楫半导体科技有限公司（以下简称：“先楫”）保留随时更改、更正、增强、修改先楫半导体产品和/或本文档的权利，恕不另行通知。用户可在先楫官方网站 <https://www.hpmicro.com> 获取最新相关信息。

本声明中的信息取代并替换先前版本中声明的信息。
