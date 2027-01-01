## const 
メンバを初期化、参照型メンバを初期化

## static
一時的ではなく、プログラム全体で一つだけ保持したいとき

| 場所           | 意味            |
| ------------ | ------------- |
| 関数内          | 値を保持する        |
| クラス内変数       | 全オブジェクトで共有    |
| ファイル内グローバル変数 | 他ファイルから見えなくする |

関数内の例
```cpp
#include <iostream>
using namespace std;

void count() {
    static int x = 0;
    x++;
    cout << x << endl;

}

int main() {
    count();
    count();
    count();
}
```

実行結果
```
1
2
3
```

static を付けると
- 最初の一回だけ生成される
- 関数が終わっても消えない
- 値を保持し続ける

クラス内の例
```cpp
#include <iostream>
using namespace std;

class Student {
public:
    static int count;
    Student() {
        count++;
    }
};

int Student::count = 0;
int main() {
    Student s1;
    Student s2;
    Student s3;
    cout << Student::count << endl;
}
```

実行結果
```
3
```

普通の変数の場合はs1,s2,s3はすべて別の変数。
staticな変数の場合はs1,s2,s3は一つのcountという変数を共有している

Motorクラスの場合
```cpp
class Motor {
	public:
	    static int motorNum;
	    Motor() {
	        motorNum++;
	    }
};
int Motor::motorNum = 0;
Motor m1;
Motor m2;
Motor m3;
Motor m4;
cout << Motor::motorNum;
```

実行結果
```
4
```

モータの数を数えることができる

staticメンバ関数の例
クラス全体に関係する関数
```cpp
class Math {
	public:
	    static int add(int a, int b) {
	        return a + b;
	    }
};
```

呼び出し
```cpp
cout << Math::add(3, 5);
```

実行結果
```
8
```

普通の関数の場合
```cpp
Math m;
m.add(3, 5);
```

となるが、staticな関数の場合
```cpp
Marh::add(3, 5);
```

の一行で済む。
static関数はthisを持たないためオブジェクトを必要とせず、メンバ変数に直接アクセスできない

Motorクラス内での使用例
```cpp
class Motor{
public:
	static int pwmFreq;
	void begin(){
		analogWrite_Frequency(pwmFreq);
	}
}
```

```cpp
int Motor::pwmFreq = 1000;
```

とするとすべてのMotorオブジェクトで共有される

