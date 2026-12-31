### エンコーダー使用時の構造体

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
元のコード
```c
#define MM_PER_COUNT (3.14159265f * 50.0f / 2000.0f)

typedef struct { TIM_HandleTypeDef *htim; uint16_t prev; } Encoder;

void Encoder_Init(Encoder *e, TIM_HandleTypeDef *htim) {
    e->htim = htim;
    HAL_TIM_Encoder_Start(htim, TIM_CHANNEL_ALL);
    e->prev = __HAL_TIM_GET_COUNTER(htim);
}

// 前回からの移動距離[mm]
float Encoder_Delta(Encoder *e) {
    uint16_t now = __HAL_TIM_GET_COUNTER(e->htim);
    int16_t diff = (int16_t)(now - e->prev); // オーバーフローも正しく扱える
    e->prev = now;
    return diff * MM_PER_COUNT;
}
```

`typedef` で名前を付けると、`struct` と書かずに `Encoder` 型として使える。
```c
typedef struct {
    TIM_HandleTypeDef *htim;  // 使うタイマ(の場所)
    uint16_t prev;            // 前回のカウント値
} Encoder;
```


```c
Encoder enc_x, enc_y;          // 実体を2個作る
Encoder_Init(&enc_x, &htim2);  // &はアドレスを渡す
Encoder_Init(&enc_y, &htim3);
float dsx = Encoder_Delta(&enc_x);
```

関数内の `e->prev` は `(*e).prev` と同じで、「eが指す構造体のprev」です。ポインタで渡すので、呼び出し元の `prev` が書き換わり、次の呼び出しに残ります。値渡し(`Encoder e`)にするとコピーが変わるだけなので、正しく動きません。
`prev` を構造体に持たせることで、同じ関数を何個のエンコーダにも使いまわせる。

③　PI制御
元のコード
```c
typedef struct { float kp, ki, integral, limit; } PI;

float PI_Update(PI *c, float target, float measured, float dt) {
    float err = target - measured;
    float i_new = c->integral + c->ki * err * dt;
    float out = c->kp * err + i_new;
    if (out > c->limit)       out = c->limit;
    else if (out < -c->limit) out = -c->limit;
    else c->integral = i_new;   // 飽和中は積分を止める
    return out;                 // 符号はDIRピン、絶対値はPWMへ
}
```


```c
PI pi = { .kp = 1.0f, .ki = 0.5f, .limit = 999.0f };
float out = PI_Update(&pi, 200.0f, speed, 0.01f);
```

`.kp =` の書き方は指示付き初期化子で、指定しなかった `integral` は0になります。数値は仮の値で、`limit` はPWMの最大値に合わせます。

`kp`や`ki`は設定値、`integral`は前回から引き継ぐ状態です。モータごとに `PI` を1個用意すれば、積分値が混ざりません。
