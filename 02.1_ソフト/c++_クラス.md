クラスを作る例
```cpp
class Motor{
	Private:
		int
	Public:
}:

```


スコープ解決演算子
void Motor :: begin(){} ->Motorクラスが持っているbegin()という意味

コンストラクタの定義
```cpp
Motor :: motor(const int _ pin1, const _ pin2 )
	 : pin1(_ pin1) , pin2(_ pin2 //<-初期化子リスト  
	 {
		 pinMode(pin1, OUTPUT);
		 pinMode(pin2, OUTPUT);
	 }

```
実行速度が上がる
