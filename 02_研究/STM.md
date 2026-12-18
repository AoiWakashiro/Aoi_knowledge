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
## LED点灯

```c
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);//LED点灯
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);//LED点灯
```

```c
while (1){
	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
	
	HAL_Delay_(500);
	
	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
	
	HAL_Delay(500);
}
```

## GPIO入力
- ボタンを読むとき
 ```c
 //設定
GPIO_InitStruct.Pin = GPIO_PIN_13;
GPIO_InitStruct.Mode = GPIO_MODE_INPUT;
GPIO_InitStruct.Pull = GPIO_PULLUP;

HAL_GPIO_Init(GPIOC, &GPIO_InitStruct);
 ```

- GPIO_PULLUPとは
内部で以下のようになる
```
 3.3V
  |
[抵抗]
  |
PC13
```

スイッチが押されていないと、HIGHが入力される。

```c
if(HAL_GPIO_ReadPin(GPIOC,GPIO_PIN_13) == GPIO_PIN_RESET){
	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
}else{
	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);	
}
```

```
ボタンON　→　LED点灯
ボタンOFF　→　LED消灯
```

