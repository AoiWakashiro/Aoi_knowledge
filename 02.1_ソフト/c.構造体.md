C++との違い

|役割|C++|C言語|
|---|---|---|
|データをまとめる|class / struct|struct(変数だけ)|
|操作する関数|メンバ関数 `enc.delta()`|外の関数 `Encoder_Delta(&enc)`|
|対象の指定|`this`(暗黙)|第1引数のポインタ(明示)|
|初期化|コンストラクタ(自動)|`Init`関数などを自分で呼ぶ|
|アクセス制限|`private`など|なし|
[[../02.2制御/ロータリーエンコーダー制御|ロータリーエンコーダー制御]]のコード解説

②Encoder
```c
typedef struct {
    TIM_HandleTypeDef *htim;  // 使うタイマ(の場所)
    uint16_t prev;            // 前回のカウント値
} Encoder;
```

