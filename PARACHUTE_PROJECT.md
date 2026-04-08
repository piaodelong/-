# 降落伞触发装置 - 固件开发进度文档

## 项目概述

基于 Betaflight 4.5+ 固件，在 FLYWOOF411V2 飞控板（STM32F411 + MPU6500）上开发的**降落伞自动触发装置**。该装置装载于无人机上，通过检测失重和姿态异常来自动触发降落伞释放机构。

**本设备没有任何电机，不是飞控，是纯粹的降落伞触发传感器模块。**

## 硬件平台

| 项目 | 规格 |
|---|---|
| MCU | STM32F411CEU6 |
| 陀螺仪/加速度计 | MPU6500 (SPI1) |
| OSD | MAX7456 (SPI2) |
| Flash | W25Q128FV (SPI2) |
| 气压计 | BMP280 (I2C1) |
| 晶振 | 8MHz HSE |

## 三路输出引脚

| 引脚 | 功能 | 驱动方式 | 硬件资源 | 上电状态 | 触发后状态 |
|---|---|---|---|---|---|
| PB0 | 电控锁 | GPIO 推挽输出 | 无定时器 | 低电平（锁关闭） | 高电平（开锁） |
| PA8 | 舵机 1 | TIM1_CH1 PWM 50Hz | APB2 高级定时器 | 1500us（90°） | 500us（0°） |
| PB3 | 舵机 2 | TIM2_CH2 PWM 50Hz | APB1 通用定时器 | 1500us（90°） | 500us（0°） |

## 触发条件

两个条件为 **OR** 关系，满足任一即触发：

1. **失重检测**：加速度计合加速度 < 0.2g，持续 ≥ 100ms
2. **姿态超限**：|roll| > 60° 或 |pitch| > 60°，持续 ≥ 80ms

## 核心行为：一次性触发，永久锁死

```
上电 → 舵机 90° / 电控锁关闭
  → 等待加速度计校准完成
  → 等待 3 秒保护窗口
  → 开始检测（100Hz）
  → 条件满足 → 触发！
    → PB0 高电平 / 舵机 0° / 状态锁死（STATE_LATCHED）
  → 之后任何传感器变化都不再响应
  → 只有断电重启才能复位
```

**触发后不可逆**，符合降落伞实际使用场景——伞开了就不能收回。

## 修改的文件清单

### 1. `src/config/configs/syq/config.h`（板级配置）

- **删除了** `MOTOR1_PIN` ~ `MOTOR4_PIN` 四个电机引脚定义（本设备无电机）
- PA8、PB3、PB0 仅保留在 `TIMER_PIN_MAPPING` 中，不被 Betaflight 电机/舵机子系统占用
- 其余引脚定义（SPI、I2C、UART、ADC 等）保持不变

### 2. `src/main/drivers/test.c`（核心逻辑，全部自定义代码）

- **PA8 舵机初始化**：`servoPA8_initPWM()` — TIM1_CH1, 50Hz PWM, AF1, 高级定时器需 `TIM_CtrlPWMOutputs`
- **PB3 舵机初始化**：`servoPB3_initPWM()` — TIM2_CH2, 50Hz PWM, AF1, 通用定时器
- **PB0 电控锁初始化**：GPIO 推挽输出，默认低电平
- **脉宽设置**：`servoSetPulse_PA8()` / `servoSetPulse_PB3()` — 直接写 TIM->CCR 寄存器，零延迟
- **触发判断**：`isFreefallDetected()` + `isAttitudeExceeded()` + `isDebouncedTriggerActive()`
- **状态机**：`STATE_IDLE` → `STATE_LATCHED`（一次性，不可逆）
- **安全保护**：加速度计校准检查 + 3 秒启动保护窗口 + 去抖

### 3. `src/main/drivers/test.h`（头文件）

- 对外暴露 `pb0_init()` 和 `pb0_toggle_task()` 两个接口
- 未修改

### 4. `src/main/fc/tasks.c`（任务注册）

- `tasksInit()` 末尾调用 `pb0_init()` 并启用 `TASK_PB0_TOGGLE`
- 任务定义：`pb0_toggle_task`，100Hz，低优先级
- 未修改（之前已写好）

### 5. `src/main/scheduler/scheduler.h`（任务枚举）

- 在 `TASK_COUNT` 之前添加了 `TASK_PB0_TOGGLE` 枚举值
- 未修改（之前已写好）

## PWM 参数

| 参数 | 值 | 说明 |
|---|---|---|
| 频率 | 50Hz | 标准舵机刷新率 |
| 预分频 | `SystemCoreClock / 1MHz - 1` | 定时器时钟降到 1MHz，1 tick = 1us |
| ARR | 19999 | 周期 20000us = 20ms = 50Hz |
| 0° 脉宽 | 500us | `SERVO_PULSE_0DEG` |
| 90° 脉宽 | 1500us | `SERVO_PULSE_90DEG` |

## 定时器资源分配（无冲突）

| 定时器 | 通道 | 引脚 | 用途 | AF |
|---|---|---|---|---|
| TIM1 | CH1 | PA8 | 舵机 1 PWM | AF1 (GPIO_AF_TIM1) |
| TIM2 | CH2 | PB3 | 舵机 2 PWM | AF1 (GPIO_AF_TIM2) |
| TIM3 | CH3 | PB0 | 未使用（PB0 做 GPIO） | — |

## 编译与烧录

```bash
make TARGET=SYQ        # 或你实际使用的 target 名
```

产物通过 DFU 或 ST-Link 烧录到 STM32F411。

## 当前状态

- [x] PB0 电控锁 GPIO 控制 — 已完成并验证
- [x] PA8 舵机 TIM1_CH1 PWM — 已完成并验证
- [x] PB3 舵机 TIM2_CH2 PWM — 已完成并验证
- [x] 失重检测 + 姿态超限检测 — 已完成并验证
- [x] 去抖逻辑 — 已完成并验证
- [x] 一次性触发 + 永久锁死（STATE_LATCHED）— 已完成并验证
- [x] 上电舵机 90°，触发后 0° — 已完成并验证
- [x] config.h 删除无用电机定义 — 已完成
- [x] 编译通过并烧录成功 — 已验证
