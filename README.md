# AI8051U 16 路机械臂控制板 (Hardware / PCB)

基于 **STC AI8051U-34K64-LQFP48** 与 **PCA9685PW** 的 16 路机械臂控制板硬件工程（嘉立创 EDA 专业版）。

## 核心特性
- **板卡尺寸**：`100 × 100 mm`（双层板，四角 `R=3mm` 圆角，4 角 M3 `GND` 安装孔对称内缩 `5 mm`）
- **主控芯片**：`AI8051U-34K64-LQFP48`（3.3V 供电，40 MHz 内部 HIRC，120 MHz TFPU）
- **舵机驱动**：`PCA9685PW,118`（`C2678753`，I2C 地址 `0x40`，16 路 50 Hz PWM，220Ω 串联保护）
- **供电与保护**：
  - Type-C (`USB1`) 与 5V 15A 接线端子 (`J3`) **Auto USB-Priority 自动优先切换 + 防倒灌**
  - 15A 防反接 (`Q1 AOD403`) + **10A / 约 1.8–2.6s 延时锁存过流保护**（`INA193` + `TL431` + `LM393` + `Q6 AOD403`）
- **板载外设**：0.96 寸 I2C OLED (`J1`)、4×4 矩阵键盘 (`J2`)、EC11 旋转编码器 (`ENC1`)、DHT11 (`J_DHT11`)、3V 有源蜂鸣器 (`BZ1`)
- **双路 CLI 接口**：`USB-CDC` 虚拟串口 (`USB1`) + `UART4` 物理串口 (`J_UART4`, 115200 8N1)

## 仓库文件说明
- `ai8051u_arm_pcb.eprj2`：嘉立创 EDA 专业版完整工程（含双页紧致图框原理图 `P1_MCU_Power_IO` / `P2_Servo_Driver` 与 `100 × 100 mm` `PCB1`）
- `Gerber_PCB1_2026-12-24.zip`：新版 `100 × 100 mm` 生产用 Gerber 制造文件压缩包（含 PTH/NPTH/Via 钻孔与飞针测试文件）
- `BOM_PCB1_2026-12-24.xlsx`：新版物料清单（45 种 / 121 颗器件，已替换停产物料为 `PCA9685PW,118` 与 `KT-0603G`，全量带 LCSC 编号）
- `PickAndPlace_PCB1_2026-12-24.xlsx`：新版贴片坐标文件（单位 `mm`）
- `ProDoc_Board1_2026-11-23.epro2`：早期板级文档归档
- `AI8051U_机械臂控制板_使用说明与工作流程.md`：板卡工作流程、丝印对照、下载与使用说明文档

## 配套固件仓库
- Firmware: [3357212328/ai8051u_arm_slave_device](https://github.com/3357212328/ai8051u_arm_slave_device)
