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
直径50mm、500PPR、4逓倍
```c
//定数と初期化//
#define MM_PER_COUNT (3.14159265f * 50.0f / 2000.0f)
//円周(3.14159×50)÷2000で、1カウントの距離は約0.0785mm。末尾の`f`はfloat型の定数を表す

typedef struct { TIM_HandleTypeDef *htim; uint16_t prev; } Encoder;

void Encoder_Init(Encoder *e, TIM_HandleTypeDef *htim) {
    e->htim = htim;
	    //使うタイマを記録
    HAL_TIM_Encoder_Start(htim, TIM_CHANNEL_ALL);
		//両チャンネルを使ってカウントを開始
		//以後の増減はハードウェアが行う
    e->prev = __HAL_TIM_GET_COUNTER(htim);
	    //開始時の値を基準とする
}

// 前回からの移動距離[mm]
float Encoder_Delta(Encoder *e) {
    uint16_t now = __HAL_TIM_GET_COUNTER(e->htim);
	    //now ← 現在のカウント値を代入
    int16_t diff = (int16_t)(now - e->prev); 
	    // オーバーフローも正しく扱える
	    //差を符号付16ビットにする
    e->prev = now;
	    //次回の基準を更新する
    return diff * MM_PER_COUNT
		//カウントをmmに変換する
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
	    //目標との速度差
    float i_new = c->integral + c->ki * err * dt;
	    //これまでの蓄積に、今回の「誤差×時間×ゲイン」を足した候補値
    float out = c->kp * err + i_new;
	    //P項とI項の合計
    if (out > c->limit)       out = c->limit;
    else if (out < -c->limit) out = -c->limit;
	    //～limitに収める
    else c->integral = i_new;
	    //範囲内の時のみ積分値を保存
	    //出力が頭打ちの間に積分が膨らむことを防ぐ
    return out;                 // 符号はDIRピン、絶対値はPWMへ
}
```


```c
PI pi = { .kp = 1.0f, .ki = 0.5f, .limit = 999.0f };
float out = PI_Update(&pi, 200.0f, speed, 0.01f);
```

`.kp =` の書き方は指示付き初期化子で、指定しなかった `integral` は0になる。数値は仮の値で、`limit` はPWMの最大値に合わせる。

`kp`や`ki`は設定値、`integral`は前回から引き継ぐ状態。モータごとに `PI` を1個用意すれば、積分値が混ざらない。

④　Pose
元のコード
```c
typedef struct { float x, y, theta; } Pose;

// dsx, dsy: 計測輪の移動量[mm]、dth: IMUの角度変化[rad]
void Odom_Update(Pose *p, float dsx, float dsy, float dth) {
    float dx = dsx + Y_OFF * dth;   
    float dy = dsy - X_OFF * dth; //旋回分の補正
	    //計測論は中心から離れているため、その場で旋回しただけで回る
	    //旋回で回る距離 = 中心からの距離×角度(rad)となる
	    //これを打ち消す
    float th = p->theta + dth * 0.5f; // 区間の中間の向き
    p->x += dx * cosf(th) - dy * sinf(th);
    p->y += dx * sinf(th) + dy * cosf(th);
	    //`dx`と`dy`はロボットから見た移動量なので、向き`th`
	    //だけ回転させてフィールド上の移動量にします。例えばロボ
	    //ットが左に90°向いた状態で前へ10mm進むと、フィールドではxが
	    //0、yが10mm増える
    p->theta += dth;//現在値への加算
}
```

```c
Pose pose = {0};  // x, y, thetaをすべて0にする
Odom_Update(&pose, dsx, dsy, dth);
printf("%d, %d\n", (int)pose.x, (int)pose.y);
```

実体には `.`、ポインタには `->` を使う。`Odom_Update` は結果を `return` せず、渡された `pose` を直接更新する。こうすると、3つの値をまとめて変えられる。

なお、`Encoder enc_x;` などは関数の外(グローバル)に置くと、制御ループをまたいで値が保たれる。`printf` をUARTに出すには、別途出力先の設定が必要。
