# 組合語言產生
* 時機
    * 一旦中間碼產生完畢,程式就可以輕易的將中間碼轉換成組合語言。
* 方法
  * 將中間碼指令轉為組合語言指令
  * 必須考慮佔存器的載入與儲存
* 範例
```
sum i T0

⇩

LD R1 sum

LD R2 i

ADD R3 R1 R2

ST R3 T0
```
# 指令的改寫
* 對常數值的載入指令改寫為LDI

# gcc編譯器
* C語言→(剖析)→generic法樹→(產生)→gimple中間碼→(語意分析)RTL中間碼→(最佳化)→(組合語言產生)→組合語言
* 高階語言→(掃描)→詞彙串列→(剖析)→語法樹→(語意分析)→語意樹→(中間碼產生)→中間碼→(組合語言產生)→組合語言→(組譯器)→目的檔「機器碼」

## 要求gcc譯器輸出rtl中間碼
* 指令:加上-dr參數,可gcc輸出rtl中間碼

![image](https://user-images.githubusercontent.com/79677951/173847367-cba5d674-e9ab-4149-897a-2ef445450a09.png)

# lexer
> lexer.c : 詞彙掃描程式，可以分辨字串(" ")，和字元，可以讀檔後對檔案做分析
```
#include <stdio.h>
#include <string.h>
#include <ctype.h>

#define TMAX 10000000  
#define SMAX 100000

enum { Id, Int, Keyword, Literal, Char };

char *typeName[5] = {"Id", "Int", "Keyword", "Literal", "Char"};

char code[TMAX];
char strTable[TMAX], *strTableEnd=strTable; // 創建一個字符列表，後面的pointer代表迭代位置
char *tokens[TMAX];
int tokenTop=0;
int types[TMAX];

// define 函數會加上誇號()，函數的值會直接return到前面
#define isDigit(ch) ((ch) >= '0' && (ch) <='9')  

#define isAlpha(ch) (((ch) >= 'a' && (ch) <='z') || ((ch) >= 'A' && (ch) <= 'Z'))

int readText(char *fileName, char *text, int size) {  // 使用C語言讀檔案
  FILE *file = fopen(fileName, "r");
  int len = fread(text, 1, size, file);
  text[len] = '\0';
  fclose(file);
  return len;
}

/* strTable =
#\0include\0"sum.h"\0int\0main\0.....
*/
char *next(char *p) {
  while (isspace(*p)) p++;

  char *start = p; //         include "sum.h"
                   //         ^      ^
                   //  start= p      p
  int type;
  if (*p == '\0') return NULL;
  if (*p == '"') {
    p++;
    while (*p != '"') p++;
    p++;
    type = Literal;
  } else if (*p >='0' && *p <='9') { // 數字
    while (*p >='0' && *p <='9') p++;
    type = Int;
  } else if (isAlpha(*p) || *p == '_') { // 變數名稱或關鍵字
    while (isAlpha(*p) || isDigit(*p) || *p == '_') p++;
    type = Id;
  } else { // 單一字元
    p++;
    type = Char;
  }
  int len = p-start;
  char *token = strTableEnd;  // token紀錄開始位置
  // strncpy 可以把start的位置往後len存到前面的 starTableEnd(pointer) 裡面
  strncpy(strTableEnd, start, len);  
  strTableEnd[len] = '\0';  // printf遇到這個會自動停止
  strTableEnd += (len+1);  // 迭代到下一個位置
  types[tokenTop] = type;
  tokens[tokenTop++] = token;
  printf("token=%s\n", token);
  return p;
}

void lex(char *code) {  // 程式主要運行的地方
  char *p = code;
  while (1) {
    p = next(p);
    if (p == NULL) break;
  }
}

void dump(char *strTable[], int top) {
  for (int i=0; i<top; i++) {
    printf("%d:%s\n", i, strTable[i]);
  }
}

int main(int argc, char * argv[]) {
  readText(argv[1], code, sizeof(code)-1);
  puts(code);  // 打印一次，看到程式長怎樣
  lex(code);
  dump(tokens, tokenTop);
}
```

# 03a-compiler
使用CodeBlock的```mingw32-make```，可以編譯Makefile，執行裡面的命令
> compiler.c : 比較完整的compiler
```
#include <assert.h>
#include "compiler.h"

int E();
void STMT();
void IF();
void BLOCK();

int tempIdx = 0, labelIdx = 0;

#define nextTemp() (tempIdx++)
#define nextLabel() (labelIdx++)
#define emit printf

int isNext(char *set) {  // 判斷下一個字符是否符合條件
  char eset[SMAX], etoken[SMAX];
  // 把set放入eset裡面，可以照著中間字串的形式 elif  el if
  // 加上空格是因為確認要比對文字，通常是用雜湊表去比對，不過代碼就會更長了
  sprintf(eset, " %s ", set);  
  sprintf(etoken, " %s ", tokens[tokenIdx]);
  return (tokenIdx < tokenTop && strstr(eset, etoken) != NULL);
}

int isEnd() {
  return tokenIdx >= tokenTop;
}

char *next() {
  // printf("token[%d]=%s\n", tokenIdx, tokens[tokenIdx]);
  return tokens[tokenIdx++];
}

char *skip(char *set) {
  if (isNext(set)) {
    return next();
  } else {
    printf("skip(%s) got %s fail!\n", set, next());
    assert(0);
  }
}

// F = (E) | Number | Id
int F() {
  int f;
  if (isNext("(")) { // '(' E ')'
    next(); // (
    f = E();
    next(); // )
  } else { // Number | Id
    f = nextTemp();
    char *item = next();
    emit("t%d = %s\n", f, item);
  }
  return f;
}

// E = F (op E)*
int E() {
  int i1 = F();
  while (isNext("+ - * / & | ! < > =")) {
    char *op = next();
    int i2 = E();
    int i = nextTemp();
    emit("t%d = t%d %s t%d\n", i, i1, op, i2);
    i1 = i;
  }
  return i1;
}

// ASSIGN = id '=' E;   // 普通陳述句
void ASSIGN() {
  char *id = next();
  skip("=");  // 有點像cin.get()，會直接吃掉，沒有找到就會報錯
  int e = E();
  skip(";");
  emit("%s = t%d\n", id, e);
}

// WHILE = while (E) STMT
void WHILE() {  // 遞迴下降法，這邊只是打印出邏輯，沒有真的迴圈
  int whileBegin = nextLabel();  // 讓compiler可以用if goto 去跳
  int whileEnd = nextLabel();
  emit("(L%d)\n", whileBegin);  // 跟printf一樣
  skip("while");
  skip("(");
  int e = E();
  emit("if not T%d goto L%d\n", e, whileEnd);
  skip(")");
  STMT();
  emit("goto L%d\n", whileBegin);
  emit("(L%d)\n", whileEnd);
}

// STMT = WHILE | BLOCK | ASSIGN  // 主要判斷邏輯
void STMT() {
  if (isNext("while"))
    return WHILE();
  // else if (isNext("if"))
  //   IF();
  else if (isNext("{"))
    BLOCK();
  else 
    ASSIGN();
}

// STMTS = STMT*
void STMTS() {
  while (!isEnd() && !isNext("}")) {  // 碰到檔案結束和碰到右大誇號就結束
    STMT();
  }
}

// BLOCK = { STMTS }
void BLOCK() {
  skip("{"); 
  STMTS();
  skip("}");
}

// PROG = STMTS
void PROG() {
  STMTS();
}

void parse() {
  printf("============ parse =============\n");
  tokenIdx = 0;
  PROG();
}
```
c4 程式碼只有短短500多行，但是他是編譯器的精華，而且裡面有用很多虛擬機的東西

https://github.com/ccc-c/c4/wiki/vm

rubi 立即編譯是使用機器碼先寫到記憶體裡，後面的程式碼就可以執行

https://github.com/ccc-c/rubi/
