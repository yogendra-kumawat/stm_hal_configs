# 🛠️ STM32 Personal Reference Guide

> **My go-to cheat sheet for STM32CubeIDE — copy-paste snippets, CubeMX configs, and wiring notes for every peripheral I use regularly.**

---

## 🧭 Table of Contents

- [Clock Configuration](#-clock-configuration-hse--pll--48-mhz)
- [PWM — Servo Motor Control](#-pwm--servo-motor-control)
- [UART — Serial Receiver (Interrupt)](#-uart--serial-receiver-interrupt-driven)
- [USB CDC — Virtual COM Port](#-usb-cdc--virtual-com-port)
- [I²C — MPU6050 IMU](#-i²c--mpu6050-imu)
- [GPIO — Buttons & LEDs](#-gpio--buttons--leds)
- [Shift Registers (74HC595)](#-shift-registers-74hc595)
- [Common Packet Formats](#-common-serial-packet-formats)
- [CubeMX Quick-Config Checklist](#-cubemx-quick-config-checklist)

---

## ⏱️ Clock Configuration (HSE → PLL → 48 MHz)

> Used when USB CDC is needed — USB requires exactly **48 MHz**.

### CubeMX Clock Tree Settings

| Parameter | Value |
|-----------|-------|
| Input | HSE = **8 MHz** |
| PLL Source | HSE / 1 |
| PLL Multiplier | × 6 |
| SYSCLK | **48 MHz** |
| AHB Prescaler | / 1 → HCLK = **48 MHz** |
| APB1 Prescaler | / 2 → PCLK1 = **24 MHz** |
| APB2 Prescaler | / 1 → PCLK2 = **48 MHz** |
| USB Prescaler | / 1 → USB = **48 MHz** ✅ |
| APB1 Timer clocks | × 2 = **48 MHz** |

> ⚠️ **USB will not enumerate** if the USB clock ≠ 48 MHz exactly. Always use HSE (external crystal) for USB projects — HSI is not accurate enough.

### Generated `SystemClock_Config()` (HAL)

```c
void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  RCC_OscInitStruct.OscillatorType      = RCC_OSCILLATORTYPE_HSE;
  RCC_OscInitStruct.HSEState            = RCC_HSE_ON;
  RCC_OscInitStruct.HSEPredivValue      = RCC_HSE_PREDIV_DIV1;
  RCC_OscInitStruct.PLL.PLLState        = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource       = RCC_PLLSOURCE_HSE;
  RCC_OscInitStruct.PLL.PLLMUL          = RCC_PLL_MUL6;   // 8 × 6 = 48 MHz
  HAL_RCC_OscConfig(&RCC_OscInitStruct);

  RCC_ClkInitStruct.ClockType      = RCC_CLOCKTYPE_HCLK | RCC_CLOCKTYPE_SYSCLK
                                   | RCC_CLOCKTYPE_PCLK1 | RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource   = RCC_SYSCLKSOURCE_PLLCLK;
  RCC_ClkInitStruct.AHBCLKDivider  = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV2;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;
  HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_1);
}
```

---

## 🎛️ PWM — Servo Motor Control

### CubeMX Timer Settings (TIM2 @ 48 MHz clock)

| Parameter | Value | Why |
|-----------|-------|-----|
| Clock Source | Internal | |
| Prescaler | **47** | 48 MHz / 48 = **1 MHz** effective |
| Counter Period (ARR) | **19999** | 1 MHz / 20000 = **50 Hz** ✅ (standard servo) |
| Channels | CH1, CH2, CH3 | One per servo |
| Mode | PWM Generation | |

> **Pulse width range:** 1000–2000 µs (at 1 MHz clock) = 0°–180°

### `setServoAngle()` — Maps degrees to timer ticks

```c
// Timer clock after prescaler = 1 MHz
// 1 tick = 1 µs
// Servo range: 1000 µs (0°) to 2000 µs (180°)
// NOTE: maxPulseWidth = 5000 if your timer period is larger;
//       use 2000 for a standard 20 ms / 1 MHz setup.

void setServoAngle(int angle1, int angle2, int angle3)
{
    int minPulseWidth = 1000;   // 1 ms → 0°
    int maxPulseWidth = 2000;   // 2 ms → 180°  (use 5000 if ARR is bigger)

    int pulse1 = ((angle1 * (maxPulseWidth - minPulseWidth)) / 180) + minPulseWidth;
    int pulse2 = ((angle2 * (maxPulseWidth - minPulseWidth)) / 180) + minPulseWidth;
    int pulse3 = ((angle3 * (maxPulseWidth - minPulseWidth)) / 180) + minPulseWidth;

    __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_1, pulse1);
    __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_2, pulse2);
    __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_3, pulse3);
}
```

### Initialization in `main()` — `USER CODE BEGIN 2`

```c
HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_1);
HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_2);
HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_3);
```

### PWM for LEDs (0–255 brightness → 0–999 timer ticks)

```c
// TIM1, Prescaler=0, Period=999 → PWM resolution = 1000 steps
void setColor(int r, int g, int b)
{
    __HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_1, (r * 999) / 255);
    __HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_2, (g * 999) / 255);
    __HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_3, (b * 999) / 255);
}
```

---

## 📡 UART — Serial Receiver (Interrupt-Driven)

### Global variable + start listening (`USER CODE BEGIN 2`)

```c
/* USER CODE BEGIN PV */
uint8_t rx_data[10];   // adjust size to your packet length
/* USER CODE END PV */

/* USER CODE BEGIN 2 */
HAL_UART_Receive_IT(&huart1, rx_data, 10);  // arm interrupt, 10-byte packet
/* USER CODE END 2 */
```

### Interrupt callback — parse packet + re-arm

```c
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    if (huart->Instance == USART1)
    {
        // Verify header byte
        if (rx_data[0] == 'A') {
            HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);  // blink LED on valid packet
        }

        // Parse 3 three-digit ASCII angles from packet "A090045120"
        // Bytes 1-3 = angle1, 4-6 = angle2, 7-9 = angle3
        int angle1 = (rx_data[1]-'0')*100 + (rx_data[2]-'0')*10 + (rx_data[3]-'0');
        int angle2 = (rx_data[4]-'0')*100 + (rx_data[5]-'0')*10 + (rx_data[6]-'0');
        int angle3 = (rx_data[7]-'0')*100 + (rx_data[8]-'0')*10 + (rx_data[9]-'0');

        setServoAngle(angle1, angle2, angle3);

        // ⚠️ CRITICAL: Re-arm interrupt or it only fires once
        HAL_UART_Receive_IT(&huart1, rx_data, 10);
    }
}
```

### Non-blocking TX (interrupt-based)

```c
/* USER CODE BEGIN PV */
volatile uint8_t uart_tx_ready = 1;
char uart_buf[100];
int  uart_buf_len;
/* USER CODE END PV */

// In main loop:
if (uart_tx_ready == 1) {
    uart_tx_ready = 0;
    uart_buf_len = sprintf(uart_buf, "A_X:%d G_Y:%d\r\n", accel_x, gyro_y);
    HAL_UART_Transmit_IT(&huart1, (uint8_t*)uart_buf, uart_buf_len);
}

// Callback: unlock after TX completes
void HAL_UART_TxCpltCallback(UART_HandleTypeDef *huart) {
    if (huart->Instance == USART1)
        uart_tx_ready = 1;
}
```

### USART1 CubeMX Settings

| Parameter | Value |
|-----------|-------|
| Baud Rate | 9600 / **115200** / **230400** |
| Word Length | 8 bits |
| Stop Bits | 1 |
| Parity | None |
| Mode | TX + RX |
| NVIC | USART1 global interrupt ✅ enabled |

---

## 🔌 USB CDC — Virtual COM Port

> Lets the STM32 appear as a **serial port** on the PC — no USB-to-TTL adapter needed.

### CubeMX Setup (step by step)

1. **Clock** → set to 48 MHz exactly (see Clock section above)
2. **Connectivity** → USB → enable **Device (FS)**  `Speed: Full Speed 12 Mbit/s`
3. **Middleware** → USB_DEVICE → Class: **Communication Device Class (CDC)**
4. CubeMX auto-generates `usbd_cdc_if.c` — edit only the `CDC_Receive_FS` function

### `usbd_cdc_if.c` — Receive + Echo back 3 bytes

```c
/* In usbd_cdc_if.c — USER CODE BEGIN PRIVATE_TYPES */
extern uint8_t buffer[50];   // declare in main.c, extern here

/* CDC_Receive_FS — called when PC sends data to STM32 */
static int8_t CDC_Receive_FS(uint8_t* Buf, uint32_t *Len)
{
    USBD_CDC_SetRxBuffer(&hUsbDeviceFS, &Buf[0]);
    USBD_CDC_ReceivePacket(&hUsbDeviceFS);

    memcpy(buffer, Buf, *Len);          // copy to your global buffer
    CDC_Transmit_FS((uint8_t*)buffer, 3); // echo 3 bytes back to PC

    return USBD_OK;
}
```

### Sending data from STM32 to PC

```c
// Anywhere in your code — send a string to the PC serial monitor
uint8_t msg[] = "Hello PC\r\n";
CDC_Transmit_FS(msg, sizeof(msg) - 1);

// Check for busy before sending:
USBD_CDC_HandleTypeDef *hcdc =
    (USBD_CDC_HandleTypeDef*)hUsbDeviceFS.pClassData;
if (hcdc->TxState == 0) {
    CDC_Transmit_FS(msg, len);
}
```

### Python side — read from USB CDC

```python
import serial
ser = serial.Serial('COM_PORT', 115200, timeout=1)  # baud doesn't matter for USB CDC
data = ser.readline().decode('utf-8').strip()
print(data)
```

> ⚠️ **USB CDC ignores baud rate** — it runs at USB full-speed (12 Mbit/s) regardless of what you set in `serial.Serial()`.

---

## 🔷 I²C — MPU6050 IMU

### CubeMX Settings

| Parameter | Value |
|-----------|-------|
| I2C1 Clock Speed | **100 kHz** (standard mode) |
| Addressing Mode | 7-bit |
| MPU6050 I²C address | `0x68 << 1 = 0xD0` (HAL uses 8-bit shifted address) |

### Key Registers

| Register | Address | Purpose |
|----------|---------|---------|
| WHO_AM_I | `0x75` | Returns `0x68` — confirms sensor alive |
| PWR_MGMT_1 | `0x6B` | Write `0x00` to wake from sleep |
| ACCEL_XOUT_H | `0x3B` | Start of 14-byte burst (Accel + Temp + Gyro) |
| GYRO_XOUT_H | `0x43` | Start of 6-byte gyro burst |

### Initialization

```c
#define MPU6050_ADDR (0x68 << 1)

void MPU6050_Init(void) {
    uint8_t check, data = 0;
    HAL_I2C_Mem_Read(&hi2c1, MPU6050_ADDR, 0x75, 1, &check, 1, 100);
    if (check == 0x68) {
        HAL_I2C_Mem_Write(&hi2c1, MPU6050_ADDR, 0x6B, 1, &data, 1, 100);
    }
}
```

### Read All (14-byte burst — Accel + Temp + Gyro)

```c
int16_t Accel_X, Accel_Y, Accel_Z;
int16_t Gyro_X,  Gyro_Y,  Gyro_Z;

void MPU6050_Read_All(void) {
    uint8_t buf[14];
    HAL_I2C_Mem_Read(&hi2c1, MPU6050_ADDR, 0x3B, 1, buf, 14, 100);

    Accel_X = (int16_t)(buf[0]  << 8 | buf[1]);
    Accel_Y = (int16_t)(buf[2]  << 8 | buf[3]);
    Accel_Z = (int16_t)(buf[4]  << 8 | buf[5]);
    // buf[6], buf[7] = Temperature — skip if not needed
    Gyro_X  = (int16_t)(buf[8]  << 8 | buf[9]);
    Gyro_Y  = (int16_t)(buf[10] << 8 | buf[11]);
    Gyro_Z  = (int16_t)(buf[12] << 8 | buf[13]);
}
```

### Scale factors (default config, no register changes)

| Sensor | Full scale | 1 LSB |
|--------|-----------|-------|
| Accelerometer | ±2g | 16384 LSB/g |
| Gyroscope | ±250°/s | 131 LSB/°/s |

---

## 💡 GPIO — Buttons & LEDs

### Output (LED blink / shift register data)

```c
// CubeMX: GPIO_MODE_OUTPUT_PP, no pull, low speed
HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);    // ON
HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);  // OFF
HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);                 // toggle
```

### Input (button / trigger)

```c
// CubeMX: GPIO_MODE_INPUT, pull = GPIO_NOPULL (use external resistor)
//         or GPIO_PULLUP (active LOW button — no resistor needed)
if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_RESET) {
    // Button pressed (active LOW)
}
```

---

## 🔗 Shift Registers (74HC595)

> Used to drive many LEDs from just 3 GPIO pins (data, clock, latch).

### Pin mapping convention

| STM32 Pin | 74HC595 Pin | Function |
|-----------|-------------|---------|
| `data_a_Pin` (GPIOA) | DS (pin 14) | Serial data in |
| `register_clk_Pin` (GPIOA) | SH_CP (pin 11) | Shift clock |
| `register_clc_Pin` (GPIOA) | ST_CP (pin 12) | Latch (active HIGH pulse) |

> ⚠️ Keep latch (`register_clc_Pin`) **HIGH** normally so data stays stored. Pulse LOW→HIGH to latch a new value.

### Clock one bit in

```c
// Write data bit BEFORE clocking
HAL_GPIO_WritePin(GPIOA, data_a_Pin, GPIO_PIN_RESET);  // bit = 0

// Clock pulse
HAL_GPIO_WritePin(GPIOA, register_clk_Pin, GPIO_PIN_RESET);
// (tiny delay here if needed — setcolor() call acts as delay)
HAL_GPIO_WritePin(GPIOA, register_clk_Pin, GPIO_PIN_SET);

// Return data line HIGH so next shift propagates a 1
HAL_GPIO_WritePin(GPIOA, data_a_Pin, GPIO_PIN_SET);
```

---

## 📦 Common Serial Packet Formats

### ASCII angle packet — 10 bytes (robotic arm / servo)

```
Format:  A  [3-digit angle1]  [3-digit angle2]  [3-digit angle3]
Example: A  090  045  120
Bytes:   A  0 9 0  0 4 5  1 2 0   = 10 bytes total

Python send:
  msg = f"A{a1:03d}{a2:03d}{a3:03d}".encode()  # e.g. b"A090045120"
  ser.write(msg)

STM32 parse:
  angle1 = (rx[1]-'0')*100 + (rx[2]-'0')*10 + (rx[3]-'0');
```

### 4-byte binary packet — RGB + channel (POV display)

```
Byte 0: Channel ID (1=LED group A, 2=LED group B, 4=motor)
Byte 1: Blue  (0–255)
Byte 2: Green (0–255)
Byte 3: Red   (0–255)

Python send:
  packet = bytearray([channel, b, g, r])
  ser.write(packet)
```

### 61-byte ASCII height matrix — 5×4 LED array

```
Format:  A  [5 rows × 4 cols × 3-digit height]
Example: A009014000020...   (1 + 60 = 61 bytes)

Python send:
  msg = bytearray(b"A" + b"000" * 20)
  msg[row*12 + col*3 + 1 : row*12 + col*3 + 4] = str(h).zfill(3).encode()
  ser.write(msg)

STM32 parse:
  int offset = 1;
  for (r=0; r<5; r++)
    for (c=0; c<4; c++) {
      heights[r][c] = (rx[offset]-'0')*100 + (rx[offset+1]-'0')*10 + (rx[offset+2]-'0');
      offset += 3;
    }
```

### MPU6050 sensor telemetry — ASCII line (gun controller)

```
Format:  Press:[0/1] | A_X:[val] A_Y:[val] A_Z:[val] | G_X:[val] G_Y:[val] G_Z:[val]\r\n

Python parse:
  pairs      = line.split('|')
  click      = int(pairs[0].split(':')[1])
  accel_vals = [int(v.split(':')[1]) for v in pairs[1].split()]
  gyro_vals  = [int(v.split(':')[1]) for v in pairs[2].split()]
```

---

## ✅ CubeMX Quick-Config Checklist

### For any UART project

- [ ] Connectivity → USARTx → Mode: Asynchronous
- [ ] Baud: 9600 / 115200 / 230400 (match Python side)
- [ ] NVIC → USARTx global interrupt → **Enabled**
- [ ] `USER CODE BEGIN 2` → `HAL_UART_Receive_IT(&huartX, rx_data, N);`
- [ ] Add `HAL_UART_RxCpltCallback` and re-arm at the end

### For any PWM (servo / LED) project

- [ ] Timers → TIMx → Clock Source: Internal Clock
- [ ] Channel N → PWM Generation CHN
- [ ] Prescaler & Period → match required frequency (see table below)
- [ ] `USER CODE BEGIN 2` → `HAL_TIM_PWM_Start(&htimX, TIM_CHANNEL_N);`

### For USB CDC project

- [ ] HSE enabled + PLL configured → 48 MHz SYSCLK
- [ ] USB Prescaler → /1 → 48 MHz to USB
- [ ] Connectivity → USB → Device (FS) ✅
- [ ] Middleware → USB_DEVICE → CDC class ✅
- [ ] Edit `CDC_Receive_FS` in `usbd_cdc_if.c`
- [ ] `memcpy(buffer, Buf, *Len);` to capture received data

### For I²C (MPU6050) project

- [ ] Connectivity → I2C1 → I2C mode
- [ ] Clock Speed: 100 kHz (standard) or 400 kHz (fast)
- [ ] Call `MPU6050_Init()` in `USER CODE BEGIN 2`
- [ ] Use `HAL_I2C_Mem_Read` with address `(0x68 << 1)`

---

## 📐 Timer Frequency Reference

> Formula: `f_PWM = f_clock / ((Prescaler + 1) × (Period + 1))`

| Use case | Clock | Prescaler | Period | PWM freq |
|----------|-------|-----------|--------|----------|
| Servo (standard) | 48 MHz | 47 | 19999 | **50 Hz** |
| Servo (standard) | 8 MHz | 7 | 19999 | **50 Hz** |
| LED PWM (fast) | 8 MHz | 0 | 799 | **10 kHz** |
| LED PWM (high-res) | 8 MHz | 7 | 999 | **1 kHz** |
| Motor ESC | 8 MHz | 79 | 1999 | **50 Hz** |

---

## 🔌 Quick Wiring Reference

### Servo to STM32

```
Servo brown/black  → GND  (common with STM32)
Servo red          → 5V   (external supply recommended)
Servo orange/white → TIM_CHx pin (PA0/PA1/PA2 for TIM2)
```

### MPU6050 (GY-521) to STM32

```
VCC  → 3.3V
GND  → GND
SCL  → PB6 (I2C1_SCL)
SDA  → PB7 (I2C1_SDA)
AD0  → GND (sets I2C address to 0x68)
INT  → optional (not used in polling mode)
```

### HC-05 Bluetooth to STM32

```
VCC  → 5V
GND  → GND
TX   → PA10 (USART1_RX)
RX   → PA9  (USART1_TX) via 1kΩ + 2kΩ voltage divider (5V→3.3V)
```

### 74HC595 Shift Register to STM32

```
VCC (pin 16) → 3.3V or 5V
GND (pin 8)  → GND
OE  (pin 13) → GND (always enabled)
MR  (pin 10) → VCC (never reset)
DS  (pin 14) → data_a_Pin (GPIOA)
SH_CP (pin 11) → register_clk_Pin (GPIOA)
ST_CP (pin 12) → register_clc_Pin (GPIOA)
Q0–Q7 (pins 15,1–7) → LED anodes (via 220Ω each)
```

---

*Personal reference — updated as new peripherals are added.*
