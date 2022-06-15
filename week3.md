# 筆記參考

1. [系統程式 -- 第七章](https://www.slideshare.net/ccckmit/7-73472909)
2. [系統程式 -- 第八章](https://www.slideshare.net/ccckmit/8-73472916)
3. [別人的筆記](https://github.com/stereomp3/sp110b/blob/master/note/03.md)
4. [別人的筆記2](https://github.com/Uriel58/sp110b/wiki/week3-0302)

# 語法理論
* 高階語言的核心式 " 語法理論 "
    + 利用生成規則 BNF、EBNF描述程式的語法，生成的是一顆樹
    - 對語法樹進行 編譯 或是 解譯(直譯) 的動作，編譯比直譯還要快
    + 詞彙層次: 使用正規表達式(RE: Regular Expression)
    - 語句層次: 使用Context-free Grammar(CFG)
* 生成規則
> 由近代語言學之父的喬姆斯基(Chomsky)所提出

> 是生成語法(GenerativeGrammar理論的基礎
* 用途
    + 用來描述「自然語言」的語法,像是中文、英文等。

![image](https://user-images.githubusercontent.com/79677951/173841501-f3b71455-6f55-454a-bc9d-aedf8bab5bd1.png)

+ 宣告變數有給初始值放在data段
- 宣告變數沒有給初始值放在bss段
+ malloc動態矩陣放在heap
- 區域變數，函數返回點放在stack

# 正規表達式
```[0-9]+(\.[0-9]*)?```: 可以出來 3.72、32、245.7191

- ```[0-9]+```: 0到9選擇一個數，選擇1次以上
+ ```(\.[0-9]*)? ```: (. + 0到9選擇一個數，選擇0次以上)，可以選擇不執行(執行1次或是0次)
- 在正規表達式.有特殊涵意(代表所有字元)，要用.字符需要在前面加\
+ ```[a-zA-Z]```: 代表所有字母

```
BNF語法(以生成數學式為例)

E = N | E [+-*/] E
N = [0-9]+
這樣寫會有歧義，所以需要改成下面的寫法

E = T | E [+-] T
T = F | T [*/] F
F = N | '(' E ')'  // 加減就()起來先做
N = [0-9]+
BNF 會有左遞迴，所以把他改成EBNF，就不會陷入無窮迴圈


E = T ([+-] T)*
T = F ([*/] F)*
F = N | '(' E ')'
N = [0-9]+

下面是生成樹的樣子
(3+5)*8-6

1. BNF                        2. EBNF

           E                              E
      E    -     T                  T     -     T
      T          F               F  *  F        F
   T  * F        N              (E)    N        N
   F   (E)       6             T + T   8        6
   N  E + T                    F   F
   8  T   F                    N   N
      F   N                    3   5
      N   5
      3
```

# C0語言
> 很像C但是很簡單的程式語言
編譯器的六大階段

1. 詞彙掃描(Scan | Lexical Analysis)

    -    將整個程式碼分成一個一個的基本詞彙 (token)
2. 語法剖析(Parsing | Syntax Analysis)

    +    剖析器利用語法規則進行比對，逐步建立語法樹

    +    研究所會考，這邊只講LL的遞迴下降法，就是上面寫的EBNF

3. 語意分析(Semantic Analysis)

    -    為語法數加註節點型態，並檢查型態是否相容，然後輸出語意樹，告訴系統誰先做誰後做
4. 中間碼產生(Pcode Generator)

    +    語意樹被轉換成中間碼
5. 最佳化(Optimization)

    -    考慮暫存器的配置問題，降低指令數，增加效率，但有時候增加速度代碼反而變多
    +    這個是每個工程師最需要投入的地方，很多東西都需要提升效能
6. 組合語言產生(Assembly Code Generator)

    +    將中間碼轉換為組合語言輸出
![image](https://user-images.githubusercontent.com/79677951/173842752-4f68d4d6-0351-4f77-8058-124241b90b19.png)
