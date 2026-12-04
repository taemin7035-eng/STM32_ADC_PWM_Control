# ADC 기반 PWM 제어 및 이상 전압 감지 시스템

## 1. 프로젝트 소개
STM32 Nucleo-F103RB를 이용하여 ADC 입력 전압에 따라
PWM 듀티비를 제어하고, 이상 전압을 LED로 표시하는 시스템이다.
UART를 통해 ADC 값과 PWM 제어 상태를 확인할 수 있다.

## 2. 시스템 사양

| 항목 | 설정 |
|---|---|
| MCU | STM32F103RB |
| SYSCLK | 64 MHz |
| ADC | ADC1, PA0, 1 kHz |
| PWM | TIM1 CH1, PA8, 20 kHz |
| ADC Trigger | TIM3 TRGO |
| UART | USART2, 115200 bps, 8N1 |
| DMA | Circular Mode |
| GPIO | PA5, PB0 |
| 개발 환경 | VS Code, PlatformIO, STM32CubeMX |
| 시뮬레이션 | Proteus |
| 측정 장비 | Analog Discovery 2 |

## 3. 동작 방법
1. ADC를 이용하여 입력 전압을 1 kHz로 취득한다.
2. DMA를 이용하여 ADC 데이터를 저장한다.
3. ADC 값에 따라 PWM 듀티비를 제어한다.
4. 입력 전압이 약 1.0~2.5 V 범위를 벗어나면 LED가 점등된다.
5. UART를 통해 ADC 값과 CCR 값을 출력한다.
6. ADC 변환 완료 시 PB0를 토글하여 샘플링 주기를 확인한다.

## 4. 시연 영상
YouTube 링크: 영상 업로드 후 추가