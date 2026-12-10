# ADC 기반 PWM 제어 및 이상 전압 감지 시스템

## 1. 프로젝트 소개
STM32 Nucleo-F103RB를 이용하여 ADC 입력 전압에 따라
PWM 듀티비를 제어하고, 이상 전압을 LED로 표시하는 시스템이다.
UART를 통해 ADC 값과 PWM 제어 상태를 확인할 수 있다.

## 2. 시스템 사양

| 항목 | 설정 |
|---|---|
| MCU | STM32F103RB |
| Clock Source | HSI / 2 × PLL 16 |
| SYSCLK | 64 MHz |
| ADC Clock | 10.667 MHz |
| ADC | ADC1, PA0, 12 bit, 1 kHz |
| ADC Sampling Time | 55.5 Cycles |
| PWM | TIM1 CH1, PA8, 20 kHz |
| TIM1 PSC | 0 |
| TIM1 ARR | 3199 |
| TIM1 초기 CCR | 1600 |
| ADC Trigger | TIM3 TRGO Update Event |
| TIM3 PSC | 63 |
| TIM3 ARR | 999 |
| UART | USART2, 115200 bps, 8N1 |
| DMA | Circular Mode |
| GPIO | PA5, PB0 |
| 개발 환경 | VS Code, PlatformIO, STM32CubeMX |
| 시뮬레이션 | Proteus (STM32F103C8) |
| 측정 장비 | Analog Discovery 2 |

### 2.1 주파수 설정

- SYSCLK = (8 MHz / 2) × 16 = 64 MHz
- PWM = 64 MHz / [(0 + 1) × (3199 + 1)] = 20 kHz
- ADC Trigger = 64 MHz / [(63 + 1) × (999 + 1)] = 1 kHz

## 3. 동작 방법

1. ADC를 이용하여 입력 전압을 1 kHz로 취득한다.
2. DMA를 이용하여 ADC 데이터를 저장한다.
3. ADC 값에 따라 PWM 듀티비를 제어한다.
4. 입력 전압이 약 1.0~2.5 V 범위를 벗어나면 LED가 점등된다.
5. UART를 통해 ADC 값과 CCR 값을 출력한다.
6. ADC 변환 완료 시 PB0를 토글하여 샘플링 주기를 확인한다.

### 3.1 Proteus 회로도

![STM32 Schematic](schematic/STM32_Schematic.png)

### 3.2 펌웨어 빌드 및 시뮬레이션 실행

1. 프로젝트를 다운로드한다.
2. VS Code에서 PlatformIO를 이용하여 프로젝트를 연다.
3. PlatformIO Build를 실행한다.
4. 다음 경로에 생성된 펌웨어 파일을 확인한다.

   `.pio/build/nucleo_f103rb/firmware.elf`

5. proteus 폴더의 STM32_ADC_PWM_Control.pdsprj 파일을 실행한다.
6. STM32F103C8의 Program File에 생성된 firmware.elf를 지정한다.
7. 시뮬레이션을 실행하여 PWM, ADC, UART 및 GPIO 동작을 확인한다.

※ PC 환경에 따라 Proteus의 Program File 경로를 다시 지정해야 할 수 있다.

## 4. 시연 영상

[프로젝트 시연 영상 (YouTube)] https://youtu.be/QE8w0G5yIsI