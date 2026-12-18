## ピン入力
- GPIO（General Purpose Input Output）
マイコンのピンの入力や出力用
PA5 = PortA の Pin5
```c
GPIO_InitTypeDef GPIO_InitStruct = {0};

__HAL_RCC_GPIOA_CLK_ENABLE();

GPIO_InitStruct.Pin = GPIO_PIN_5;//PA5を使用
GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;//出力モード設定
GPIO_InitStruct.Pull = GPIO_NOPULL;//プルアップ、プルダウンなし
GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;//出力速度

HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);
```