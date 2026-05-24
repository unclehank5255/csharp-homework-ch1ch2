# HW-01

## CH1 作業

---

### 1.變數型態整理
// 整數型態（儲存沒有小數點的整數）
int count = 10;

// 雙精度浮點數（儲存有小數點的數字）
double price = 99.9;

// 字元（儲存單一個字元，使用單引號）
char level = 'A';

// 字串（儲存文字，使用雙引號）
string name = "Pikachu";

// 布林值（儲存真或假）
bool isOpen = true;

---

### 2.變數宣告方法
// 宣告變數
int score;

// 同時宣告多變數
int x, y, z;

// 宣告同時給初始值
int hp = 100;
string name = "Hank";

---

### 3.型別轉換
// 1. 隱式轉換（自動，小→大）
int i = 10;
long l = i;       // int → long
double d = i;     // int → double

// 2. 顯式轉換（強制，大→小）
double pi = 3.14;
int n = (int)pi;  // 結果: 3

// 3. Convert 類別
string s = "100";
int x = Convert.ToInt32(s);
double y = Convert.ToDouble("3.14");

// 4. Parse / TryParse
int a = int.Parse("42");

// TryParse 更安全（不會炸）
bool ok = int.TryParse("abc", out int b);
// ok = false, b = 0

### 4.運算符的用法與優先級
// 算術運算符
+  -  *  /  %（取餘數）

// 比較運算符
==  !=  >  <  >=  <=

// 邏輯運算符
&&（AND）  ||（OR）  !（NOT）

// 賦值運算符
=  +=  -=  *=  /=

//優先級（高→低）：
! → * / % → + - → < > <= >= → == != → && → || → =
跟數學一樣，先乘除後加減。邏輯的話，&& 比 || 優先，就像「而且」的條件比「或者」更嚴格，所以先算。不確定的時候加括號最安全。