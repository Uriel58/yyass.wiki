https://www.runoob.com/python3/python3-tutorial.html

https://kh-coding.blogspot.com/p/python-46.html?fbclid=IwAR1fGIL7Xvs4P8sINxyhm9aSjmW5EKUW415yJNiVPAfWWIdlCykCGd7IJew

使用python3

python(python2有些問題所以不用)

輸出hello world

```
#!/usr/bin/python3
 
print("Hello, World!")
```

輸出你好，世界(並有中文支援)

```
#!/usr/bin/python
# -*- coding: UTF-8 -*-

print ("你好，世界")
```



```
$ python               # 啟動互動式編程
$ python test.py       # 執行test.py
$ chmod +x test.py     # 腳本文件添加可執行權限
$ ./test.py
```

# 語法

可以同一行顯示多條語句，用;分開

```
print ( 'hello' ); print ( 'runoob' ); 
```

output:

hello
runoob 

```
語句中包含[], {} 或() 括號就不需要使用多行連接符
ex:days = [ 'Monday' , 'Tuesday' , 'Wednesday' , 'Thursday' , 'Friday' ]
單行註釋採用#開頭
'''
這是多行註釋，使用單引號。
這是多行註釋，使用單引號。
這是多行註釋，使用單引號。
'''

"""
這是多行註釋，使用雙引號。
這是多行註釋，使用雙引號。
這是多行註釋，使用雙引號。
"""
```

Python 保留字符

| and      | exec    | not    |
| -------- | ------- | ------ |
| assert   | finally | or     |
| break    | for     | pass   |
| class    | from    | print  |
| continue | global  | raise  |
| def      | if      | return |
| del      | import  | try    |
| elif     | in      | while  |
| else     | is      | with   |
| except   | lambda  | yield  |

test.py(if else):

1. if
2. elif
3. else

```
if True :
    print ( "Answer" )
if False :
    print ( "True" )
else :
    print ( "Answer" )
    # 沒有嚴格縮進，在執行時會報錯
  print ( "False" )
```

上面代表格是很重要，print ( "False" )需對齊(tab)



```
import sys ; x = 'runoob' ; sys . stdout . write ( x + '\n' ) 
#output:
runoob
```



```
\n實現換行
#!/usr/bin/python
# -*- coding: UTF-8 -*-

x = "a"
y = "b"
# 換行輸出
print x
print y

print '---------'
# 不換行輸出
print x ,
print y ,

# 不換行輸出
print x , y

input ( "按下enter 鍵退出，其他任意鍵顯示...\n" )
#可以輸入
```



# 變量

設定變量

```
counter = 100 # 赋值整型变量
miles = 1000.0 # 浮点型
name = "John" # 字符串

print (counter)
print (miles)
print (name)
a = b = c = 1
a , b , c = 1 , 2 , “約翰” 
```

1. Numbers（數字）
   * 不可變數據
2. String（字符串）
   * 不可變數據
3. List（列表）
   * 不可變數據
4. Tuple（元組）
   * 可變數據
5. Set（集合）
   * 可變數據
6. Dictionary（字典）
   * 可變數據

### Number

1. int
2. float
3. bool
4. complex

```
#type()用來查詢變數所指的物件類型
>>> a, b, c, d = 20, 5.5, True, 4+3j
>>> print(type(a), type(b), type(c), type(d))
<class 'int'> <class 'float'> <class 'bool'> <class 'complex'>

>>> issubclass(bool, int) 
True
>>> True==1
True
>>> False==0
True
>>> True+1
2
>>> False+1
1
>>> 1 is True
False
>>> 0 is False
False
var1 = 1
# 刪除
del var1[,var2[,var3[....,varN]]]
del var_a, var_b
>>> 5 + 4 # 加法
9
>>> 4.3 - 2 # 減法
2.3
>>> 3 * 7 # 乘法
21
>>> 2 / 4 # 除法，得到一個浮點數
0.5
>>> 2 / 4 # 除法，得到一個整數
0
>>> 17 % 3 # 取餘
2
>>> 2 ** 5 # 次方
32
```



| 函數                  | 描述                                                         |
| --------------------- | ------------------------------------------------------------ |
| int(x [,base])        | 將x轉換為一個整數                                            |
| float(x)              | 將x轉換到一個浮點數                                          |
| complex(real [,imag]) | 創建一個複數 ，real -- int, long, float或字符串； imag -- int, long, float； |
| str(x)                | 將物件 x 轉換為字串                                          |
| repr(x)               | 將物件 x 轉換為表示式字串                                    |
| eval(str)             | 用來計算在字串中的有效Python表達式，並返回一個物件           |
| tuple(s)              | 將序列 s 轉換為一個元組                                      |
| list(s)               | 將序列 s 轉換為一個清單                                      |
| set(s)                | 轉換為可變集合                                               |
| dict(d)               | 創建一個字典。 d 必須是一個 （key， value）元組序列。        |
| frozenset(s)          | 轉換為不可變集合                                             |
| chr(x)                | 將一個整數轉換為一個字元                                     |
| ord(x)                | 將一個字元轉換為它的整數值                                   |
| hex(x)                | 將一個整數轉換為一個十六進位字串                             |
| oct(x)                | 將一個整數轉換為一個八進位字串                               |



### String

[0]代表第一個字元

```
str = 'Runoob'

print (str ） # 輸出字串
print （str[0：-1]） # 輸出第一個到倒數第二個的所有字元
print （str[0]） # 輸出字串第一個字元
print （str[2：5]） # 輸出從第三個開始到第五個的字元
print （str[2：]） # 輸出從第三個開始的后的所有字元
print （str * 2） # 輸出字串兩次，也可以寫成 print （2 * str）
print （ str + “TEST”） # 連接字串

# \ 轉義特殊字元，可以在字串前面添加一個 r，表示原始字串串
>>> print（'Ru\noob'）
Ru
oob
>>> print（r 'Ru\noob')
Ru\noob

var1 = 'Hello World! ' 
print （“已更新字串 ： ”， var1[： 6] + 'Runoob!')
#output
Hello Runoob!
```

- 轉義字元(用反斜杠 \轉義字元)

| 轉義字元      | 描述                                                         | 實例                                                         |
| ------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| \（在行尾時） | 續行符                                                       | >>> print("line1 \ <br /> ... line2 \ <br /> ... line3") <br />line1 line2 line3 |
| \\            | 反斜杠符號                                                   | >>> print("\\")<br /> \                                      |
| \'            | 單引號                                                       | `>>> print('\'') <br />'`                                    |
| \"            | 雙引號                                                       | `>>> print("\"") <br />"                                     |
| \a            | 響鈴                                                         | >>> print("\a")<br />執行後電腦有響聲。                      |
| \b            | 退格（Backspace）                                            | >>> print("Hello \b World!") <br />Hello World!              |
| \000          | 空                                                           | >>> print("\000")<br /><br /> >>>                            |
| \n            | 換行                                                         | >>> print("\n") <br /><br /><br /> >>>                       |
| \v            | 縱向製表符                                                   | >>> print("Hello \v World!") <br />Hello        <br />               World! <br />>>> |
| \t            | 橫向製表符                                                   | >>> print("Hello \t World!") <br />Hello                World! <br />>>> |
| \r            | 回車，將 **\r** 後面的內容移到字串開頭，並逐一替換開頭部分的字元，直至將 **\r** 後面的內容完全替換完成。 | >>> print("Hello\rWorld!") <br />World! <br />>>> print('google runoob taobao\r123456') <br />123456 runoob taobao |
| \f            | 換頁                                                         | >>> print("Hello \f World!") <br />Hello       <br />              World!<br /> >>> |
| \yyy          | 八進位數，y 代表 0~7 的字元，例如：\012 代表換行。           | >>>print("\110\145\154\154\157\40\127\157\162\154\144\41") <br />Hello World! |
| \xyy          | 十六進位數，以 \x 開頭，y 代表的字元，例如：\x0a 代表換行    | >>> print("\x48\x65\x6c\x6c\x6f\x20\x57\x6f\x72\x6c\x64\x21")<br /> Hello World! |
| \other        | 其它的字元以普通格式輸出                                     |                                                              |

- 字串運算符( a 值為字串 「Hello」，b 變數值為 「Python」)

| 操作符 | 描述                                                         | 實例                            |
| ------ | ------------------------------------------------------------ | ------------------------------- |
| +      | 字串連接                                                     | a + b 輸出結果： HelloPython    |
| *      | 重複輸出字串                                                 | a*2 輸出結果：HelloHello        |
| []     | 通過索引獲取字串中字元                                       | a[1] 輸出結果 **e**             |
| [ : ]  | 截取字串中的一部分，遵循左閉右開原則，str[0：2] 是不包含第 3 個字符的。 | a[1：4] 輸出結果 **ell**        |
| in     | 成員運算子 - 如果字串中包含給定的字元返回 True               | **'H' in a** 輸出結果 True      |
| not in | 成員運算子 - 如果字串中不包含給定的字元返回 True             | **'M' not in a** 輸出結果 True  |
| r/R    | 原始字串 - 原始字串：所有的字串都是直接按照字面的意思來使用，沒有轉義特殊或不能列印的字元。 原始字串除在字串的第一個引號前加上字母 **r**（可以大小寫）以外，與普通字串有著幾乎完全相同的語法。 | `print( r'\n' ) print( R'\n' )` |
| %      | 格式字串                                                     | 請看下一節內容。                |



```
print （“我叫 %s 今年 %d 歲！ % （'小明'， 10))
output:
我叫 小明 今年 10 歲!
```



- 字串格式化符號

| 符號 | 描述                                 |
| ---- | ------------------------------------ |
| %c   | 格式化字元及其ASCII碼                |
| %s   | 格式化字串                           |
| %d   | 格式化整數                           |
| %u   | 格式化無符號整型                     |
| %o   | 格式化無符號八進位數                 |
| %x   | 格式化無符號十六進位數               |
| %X   | 格式化無符號十六進位數（大寫）       |
| %f   | 格式化浮點數位，可指定小數點后的精度 |
| %e   | 用科學計數法格式化浮點數             |
| %E   | 作用同%e，用科學計數法格式化浮點數   |
| %g   | %f和%e的簡寫                         |
| %G   | %f 和 %E 的簡寫                      |
| %p   | 用十六進位數格式化變數的位址         |

- 格式化符號輔助指令

| 符號  | 功能                                                         |
| ----- | ------------------------------------------------------------ |
| *     | 定義寬度或者小數點精度                                       |
| -     | 用做左對齊                                                   |
| +     | 在正數前面顯示加號（ + ）                                    |
| <sp>  | 在正數前面顯示空格                                           |
| #     | 在八進位數前面顯示零（'0'），在十六進位前面顯示'0x'或者'0X'（取決於用的是'x'還是'X'） |
| 0     | 顯示的數位前面填充『0』而不是預設的空格                      |
| %     | '%%'輸出一個單一的'%'                                        |
| (var) | 映射變數（字典參數）                                         |
| m.n.  | m 是顯示的最小總寬度，n 是小數點后的位數（如果可用的話）     |

str.format() === %

- f-string

```
>>> name = 'Runoob'
>>> 'Hello %s' % name
'Hello Runoob'

>>> name = 'Runoob'
>>> f'Hello {name}' # 替換變數
'Hello Runoob'
> >> f'{1+2}' # 使用表達式
'3'

>>> w = { 'name'： 'Runoob'， 'url'： 'www.runoob.com'}
>>> f'{w[ "name"]}: {w["url"]}'
'Runoob: www.runoob.com'

>>> x = 1
>>> print（f'{x+1}'） # Python 3.6
2

>>> x = 1
>>> print（f'{x+1=}' ) # Python 3.8
x+1=2
```

- **在Python3中，所有的字串都是Unicode字串。**

##### 字串內建函數

| 序號 | 方法                                            | 描述                                                         |
| ---- | ----------------------------------------------- | ------------------------------------------------------------ |
| 1    | capitalize（)                                   | 將字串的第一個字元轉換為大寫                                 |
| 2    | center(width, fillchar)                         | 返回一個指定的寬度 width 居中的字串，fillchar 為填充的字元，預設為空格。 |
| 3    | count(str, beg= 0,end=len(string))              | 返回 str 在 string 裡面出現的次數，如果 beg 或者 end 指定則返回指定範圍內 str 出現的次數 |
| 4    | bytes.decode(encoding="utf-8", errors="strict") | Python3 中沒有 decode 方法，但我們可以使用 bytes 物件的 decode（） 方法來解碼給定的 bytes 對象，這個 bytes 物件可以由 str.encode（） 來編碼返回。 |
| 5    | encode(encoding='UTF-8',errors='strict')        | 以 encoding 指定的編碼格式編碼字串，如果出錯預設報一個ValueError 的異常，除非 errors 指定的是'ignore'或者'replace' |
| 6    | endswith（suffix， beg=0， end=len（string））  | 檢查字串是否以 suffix 結束，如果 beg 或者 end 指定則檢查指定的範圍內是否以 suffix 結束，如果是，返回 True，否則返回 False。 |
| 7    | expandtabs(tabsize=8)                           | 把字串 string 中的 tab 符號轉為空白，tab 符號預設的空白數是 8 。 |
| 8    | find(str, beg=0, end=len(string))               | 檢測 str 是否包含在字串中，如果指定範圍 beg 和 end ，則檢查是否包含在指定範圍內，如果包含返回開始的索引值，否則返回-1 |
| 9    | index(str, beg=0, end=len(string))              | 跟find（）方法一樣，只不過如果str不在字串中會報一個異常。    |
| 10   | isalnum()                                       | 如果字串至少有一個字元並且所有字元都是字母或數位則返 回 True，否則返回 False |
| 11   | isalpha()                                       | 如果字串至少有一個字元並且所有字元都是字母或中文字則返回 True， 否則返回 False |
| 12   | isdigit()                                       | 如果字串只包含數位則返回 True 否則返回 False..               |
| 13   | islower()                                       | 如果字串中包含至少一個區分大小寫的字元，並且所有這些（區分大小寫的）字元都是小寫，則返回 True，否則返回 False |
| 14   | isnumeric()                                     | 如果字串中只包含數位字元，則返回 True，否則返回 False        |
| 15   | isspace()                                       | 如果字串中只包含空白，則返回 True，否則返回 False.           |
| 16   | istitle()                                       | 如果字串是標題化的（見 title（））則返回 True，否則返回 False |
| 17   | isupper()                                       | 如果字串中包含至少一個區分大小寫的字元，並且所有這些（區分大小寫的）字元都是大寫，則返回 True，否則返回 False |
| 18   | join(seq)                                       | 以指定字串作為分隔符，將 seq 中所有的元素（的字串表示）合併為一個新的字串 |
| 19   | len(string)                                     | 返回字串長度                                                 |
| 20   | ljust(width[, fillchar\])                       | 返回一個原字串左對齊，並使用 fillchar 填充至長度 width 的新字串，fillchar 預設為空格。 |
| 21   | lower()                                         | 轉換字串中所有大寫字元為小寫.                                |
| 22   | lstrip()                                        | 截掉字串左邊的空格或指定字元。                               |
| 23   | maketrans()                                     | 創建字元映射的轉換表，對於接受兩個參數的最簡單的調用方式，第一個參數是字串，表示需要轉換的字元，第二個參數也是字串表示轉換的目標。 |
| 24   | max(str)                                        | 返回字串 str 中最大的字母。                                  |
| 25   | min(str)                                        | 返回字串 str 中最小的字母。                                  |
| 26   | replace(old, new [, max])                       | 把 將字串中的 old 替換成 new，如果 max 指定，則替換不超過 max 次。 |
| 27   | rfind(str, beg=0,end=len(string))               | 類似於 find（）函數，不過是從右邊開始查找.                   |
| 28   | rindex( str, beg=0, end=len(string))            | 類似於 index（），不過是從右邊開始.                          |
| 29   | rjust(width,[, fillchar\])                      | 返回一個原字串右對齊，並使用fillchar（預設空格）填充至長度 width 的新字串 |
| 30   | rstrip()                                        | 刪除字串末尾的空格或指定字元。                               |
| 31   | split(str="", num=string.count(str))            | 以 str 為分隔符截取字串，如果 num 有指定值，則僅截取 num+1 個子字串 |
| 32   | splitlines([keepends\])                         | 按照行（'\r'， '\r\n'， \n'）分隔，返回一個包含各行作為元素的清單，如果參數 keepends 為 False，不包含換行符，如果為 True，則保留換行符。 |
| 33   | startswith(substr, beg=0,end=len(string))       | 檢查字串是否是以指定子字串 substr 開頭，是則返回 True，否則返回 False。 如果beg和 end 指定值，則在指定範圍內檢查。 |
| 34   | strip([chars\])                                 | 在字串上執行 lstrip（）和 rstrip（）                         |
| 35   | swapcase()                                      | 將字串中大寫轉換為小寫，小寫轉換為大寫                       |
| 36   | title()                                         | 返回「標題化」的字串，就是說所有單詞都是以大寫開始，其餘字母均為小寫（見 istitle（）） |
| 37   | translate(table, deletechars="")                | 根據 table 給出的表（包含 256 個字元）轉換 string 的字元， 要過濾掉的字元放到 deletechars 參數中 |
| 38   | upper()                                         | 轉換字串中的小寫字母為大寫                                   |
| 39   | zfill (width)                                   | 返回長度為 width 的字串，原字串右對齊，前面填充0             |
| 40   | isdecimal()                                     | 檢查字串是否只包含十進位字元，如果是返回 true，否則返回 false。 |



### List

- 索引值以 **0** 為開始值，**-1** 為從末尾的開始位置。

```
# 加號 + 是清單連接運算子，星號 * 是重複操作
list = [ 'abcd', 786 , 2.23 , 'runoob', 70.2 ]
tinylist = [123, ' runoob']

print （list） # 輸出完整列表
print （list[0]） # 輸出清單第一個元素
print （ list[1：3]） # 從第二個開始輸出到第三個元素
print （ list[2：]） # 輸出從第三個元素開始的所有元素
print （tinylist * 2 ） # 輸出兩次清單
print （list + tinylist） # 連接清單

>>> a = [1, 2, 3, 4, 5, 6 ]
>>> a[0] = 9 #a[0]是矩陣的第一個值
>>> a [2:5] = [13, 14, 15]
>>> a
[9， 2， 13， 14 ， 15， 6]
>>> a[2：5 ] = [] # 將對應的元素值設置為 []
>>> a
[9， 2, 6]

>>> tup = (1, 2, 3, 4, 5, 6 ）
>>> print（tup[0]）
1
```

ex:

```
del list[2] # 刪除list第三的值
#更新
list = ['Google', 'Runoob ', 1997, 2000] 

print  (" 第三個元素為 ： “， list[2]） 
list[ 2] = 2001 
print （“更新後的第三個元素為 ： ” , list[2]) 

list1 = [' Google', 'Runoob', 'Taobao' ]  
list1. append('Baidu') 
print  (" 更新後的清單 ： “， list1)
#output:
第三個元素為 :  1997
更新後的第三個元素為 :  2001
更新後的列表 :  ['Google', 'Runoob', 'Taobao', 'Baidu']
```

##### 清單截取與拼接

L=['Google', 'Runoob', ' Taobao']

| Python 表達式 | 結果                 | 描述                                                |
| ------------- | -------------------- | --------------------------------------------------- |
| L[2]          | 'Taobao'             | 讀取第三個元素                                      |
| L[-2]         | 'Runoob'             | 從右側開始讀取倒數第二個元素： count from the right |
| L[1:]         | ['Runoob', 'Taobao'] | 輸出從第二個元素開始后的所有元素                    |



```
>>>squares = [1, 4, 9, 16, 25]  
>>> squares += [36， 49， 64， 81， 100] 
>>> squares 
[1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
```

- 比較(需要引入operator模組的 eq)

````
import operator

a = [1， 2]
b = [2, 3]
c = [2 , 3]
print("operator.eq(a,b): ", operator. eq(a,b))
print("operator.eq(c,b): ", operator. eq(c,b))
#output
operator.eq(a,b):  False
operator.eq(c,b):  True
````

- 其函數

| 函數        | 說明               |
| ----------- | ------------------ |
| len（list） | 列表元素個數       |
| max（list） | 返回清單元素最大值 |
| min（list） | 返回清單元素最小值 |
| list（seq） | 將元組轉換為清單   |

- 其方法

| 函數                                   | 方法                                                         |
| -------------------------------------- | ------------------------------------------------------------ |
| list.append（obj）                     | 在清單末尾添加新的物件                                       |
| list.count（obj）                      | 統計某個元素在清單中出現的次數                               |
| list.extend（seq）                     | 在清單末尾一次性追加另一個序列中的多個值（用新清單擴展原來的清單） |
| list.index（obj）                      | 從清單中找出某個值第一個匹配項的索引位置                     |
| list.insert（index， obj）             | 將物件插入清單                                               |
| list.pop（[index=-1\]）                | 移除清單中的一個元素（默認最後一個元素），並且返回該元素的值 |
| list.remove（obj）                     | 移除清單中某個值的第一個匹配項                               |
| list.reverse（）                       | 反向清單中元素                                               |
| list.sort（ key=None， reverse=False） | 對原清單進行排序                                             |
| list.clear（）                         | 清空清單                                                     |
| list.copy（）                          | 複製清單                                                     |

- 清單腳本操作符

| Python 表達式                         | 結果                         | 描述                 |
| ------------------------------------- | ---------------------------- | -------------------- |
| len([1, 2, 3])                        | 3                            | 長度                 |
| [1, 2, 3] + [4, 5, 6]                 | [1, 2, 3, 4, 5, 6]           | 組合                 |
| ['Hi!'] * 4                           | ['Hi!', 'Hi!', 'Hi!', 'Hi!'] | 重複                 |
| 3 in [1, 2, 3]                        | True                         | 元素是否存在於清單中 |
| for x in [1, 2, 3]: print(x, end=" ") | 1 2 3                        | 反覆運算             |



### tuple(元組)

```
>>> tup1 = ('Google', 'Runoob', 1997, 2000)
>>> tup2 = (1, 2, 3, 4, 5 )
>>> tup3 = "a", "b", "c", "d"   #  不需要括号也可以
>>> type(tup3)
<class 'tuple'>
# 創新元組
tup1 = ()
#比較
>>> tup1 = (50)
>>> type(tup1)     # 不加逗号，类型为整型
<class 'int'>

>>> tup1 = (50,)
>>> type(tup1)     # 加上逗号，类型为元组
<class 'tuple'>

#和list的使用差不多
tup1 = ('Google', 'Runoob', 1997, 2000)
tup2 = (1, 2, 3, 4, 5, 6, 7 )
 
print ("tup1[0]: ", tup1[0])
print ("tup2[1:5]: ", tup2[1:5])
#output:
tup1[0]:  Google
tup2[1:5]:  (2, 3, 4, 5)

#錯誤示範ex:tup1[0] = 100

tup1 = (12, 34.56)
tup2 = ('abc', 'xyz')
tup3 = tup1 + tup2
print (tup3)
#output:
(12, 34.56, 'abc', 'xyz')
#刪除元組(只能刪除整個元組)
tup = ('Google', 'Runoob', 1997, 2000)
 
print (tup)
del tup
print ("刪除後的元组 tup : ")
print (tup)
#output(輸出會異常):
刪除後的元组 tup : 
Traceback (most recent call last):
  File "test.py", line 8, in <module>
    print (tup)
NameError: name 'tup' is not defined
```




| 函數              | 描述                         |
| ----------------- | ---------------------------- |
| len（tuple）      | 計算元組元素個數。           |
| max（tuple）      | 返回元組中元素最大值。       |
| min（tuple）      | 返回元組中元素最小值。       |
| tuple（iterable） | 將可反覆運算系列轉換為元組。 |

- 元組是不可變的

```
>>> tup = ('r', 'u', 'n', 'o', 'o', 'b'）
>>> tup[0] = 'g' # 不支援修改元素
Traceback （most recent call last）：
File “<stdin>”， line 1， in <module>
TypeError： 'tuple' object does not support item assignment
>>> id（tup） # 查看記憶體位址
4440687904
> >> tup = （1，2，3）
>>> id（tup）
4441088800 # 記憶體位址不一樣了
```



### Dictionary(字典)

```
# 使用大括號 {} 來創建空字典
dict = {}

# 列印字典
print（ emptyDict）

# 查看字典的數量
print（“Length：”， len （emptyDict））

# 查看類型
print（type (emptyDict))
#output
{}
Length: 0
<class 'dict'>

dict['one'] = “1 - 菜鳥教程”
dict[2] = “2 - 菜鳥工具”

tinydict = {'name': 'runoob','code':1, 'site' : 'www.runoob.com'}

print (dict['one' ]） # 輸出鍵為 'one' 的值
print （dict[2] ） # 輸出鍵為 2 的值
print （tinydict） # 輸出完整的字典
print （ tinydict. keys（）） # 輸出所有key
print （tinydict. values（）） # 輸出所有值
output:
1 - 菜鳥教程
2 - 菜鳥工具
{'name': 'runoob', 'code': 1, 'site': 'www.runoob.com'}
dict_keys(['name', 'code', 'site'])
dict_values(['runoob', 1, 'www.runoob.com'])

tinydict = {'Name': 'Runoob' , 'Age': 7, 'Class':  'First'} 
print  ("tinydict['Name']: ", tinydict['Name'])  
print  ( "tinydict['Age']: ", tinydict['Age'])
#output
tinydict['Name']:  Runoob
tinydict['Age']:  7
#字典裡沒有的鍵存取資料，會輸出錯誤如下
tinydict = {'Name': 'Runoob' , 'Age': 7, 'Class':  'First'} 
print  ("tinydict['Alice']: ", tinydict['Alice'])
#output
Traceback (most recent call last):
  File "test.py", line 5, in <module>
    print ("tinydict['Alice']: ", tinydict['Alice'])
KeyError: 'Alice'

tinydict = {'Name': 'Runoob' , 'Age': 7, 'Class':  'First'} 
tinydict['Age'] =  8 # 更新 
Age tinydict['School'] = “菜鳥教程” # 添加資訊 
print （“ tinydict['Age']: ", tinydict['Age'])  
print  ("tinydict['School']: ", tinydict[ 'School'])
#output:
tinydict['Age']:  8
tinydict['School']:  菜鳥教程

# 刪除字典元素(和tuple狀況)
tinydict = {'Name': 'Runoob' , 'Age': 7, 'Class':  'First'} 
del  tinydict['Name' ] # 刪除鍵 
'Name' tinydict. clear（） # 清空字典
del tinydict # 刪除字典
print  ("tinydict['Age']: ", tinydict[ 'Age'])  
print  ("tinydict[ 'School']: ", tinydict['School'])
#output:
Traceback (most recent call last):
  File "/runoob-test/test.py", line 9, in <module>
    print ("tinydict['Age']: ", tinydict['Age'])
NameError: name 'tinydict' is not defined
```



| 函數             | 描述                                               |
| ---------------- | -------------------------------------------------- |
| len（dict）      | 計算字典元素個數，即鍵的總數。                     |
| str（dict）      | 輸出字典，可以列印的字串表示。                     |
| type（variable） | 返回輸入的變數類型，如果變數是字典就返回字典類型。 |



| 序號                                  | 函數及描述                                                   |
| ------------------------------------- | ------------------------------------------------------------ |
| dict.clear（）                        | 刪除字典內所有元素                                           |
| dict.copy（）                         | 返回一個字典的淺複製                                         |
| dict.fromkeys（）                     | 創建一個新字典，以序列seq中元素做字典的鍵，val為字典所有鍵對應的初始值 |
| dict.get（key， default=None）        | 返回指定鍵的值，如果鍵不在字典中返回 default 設置的預設值    |
| key in dict                           | 如果鍵在字典dict里返回true，否則返回false                    |
| dict.items（）                        | 以清單返回一個視圖物件                                       |
| dict.keys（）                         | 返回一個視圖物件                                             |
| dict.setdefault（key， default=None） | 和get（）類似， 但如果鍵不存在於字典中，將會添加鍵並將值設為default |
| dict.update（dict2）                  | 把字典dict2的鍵/值對更新到dict里                             |
| dict.values（）                       | 返回一個視圖物件                                             |
| pop（key[，default\]）                | 刪除字典 key（鍵）所對應的值，返回被刪除的值。               |
| popitem（）                           | 返回並刪除字典中的最後一對鍵和值。                           |

### 



# 數據類型轉換

- 隱式類型轉換 - 自動完成
- 顯式類型轉換 - 需要使用類型函數來轉換

1. 隱式

```
num_int = 123
num_flo = 1.23

num_new = num_int + num_flo

print("datatype of num_int:",type(num_int))
print ("datatype of num_flo:",type(num_flo))

print("Value of num_new:",num_new)
print("datatype of num_new:" ,type(num_new))
#output:
num_int 數據類型為: <class 'int'>
num_flo 數據類型為: <class 'float'>
num_new: 值為: 124.23
num_new 數據類型為: <class 'float'>
```

- str不能直接+int，要進行轉換

2. 顯式

```
#int()
x = int（1） # x 輸出結果為 1
y = int（2.8） # y 輸出結果為 2
z = int（“3”） # z 輸出結果為 3
#float()
x = float（1） # x 輸出結果為 1.0
y = float（2.8） # y 輸出結果為 2.8
z = float（“3”） # z 輸出結果為 3.0
w = float（“4.2”） # w 輸出結果為 4.2
#str()
x = str（“s1”） # x 輸出結果為 's1'
y = str（2） # y 輸出結果為 '2'
z = str（3.0） # z 輸出結果為 '3.0'
```



| 函數                  | 描述                                                         |
| --------------------- | ------------------------------------------------------------ |
| int(x [,base])        | 將x轉換為一個整數                                            |
| float(x)              | 將x轉換到一個浮點數                                          |
| complex(real [,imag]) | 創建一個複數， real -- int, long, float或字符串； imag -- int, long, float； |
| str(x)                | 將物件 x 轉換為字串                                          |
| repr(x)               | 將物件 x 轉換為表示式字串                                    |
| eval(str)             | 用來計算在字串中的有效Python表達式，並返回一個物件           |
| tuple(s)              | 將序列 s 轉換為一個元組                                      |
| list(s)               | 將序列 s 轉換為一個清單                                      |
| set(s)                | 轉換為可變集合                                               |
| dict(d)               | 創建一個字典。 d 必須是一個 （key， value）元組序列。        |
| frozenset(s)          | 轉換為不可變集合                                             |
| chr(x)                | 將一個整數轉換為一個字元                                     |
| ord(x)                | 將一個字元轉換為它的整數值                                   |
| hex(x)                | 將一個整數轉換為一個十六進位字串                             |
| oct(x)                | 將一個整數轉換為一個八進位字串                               |

### Set（集合）

1. 添加元素

```
s.add( x )
>>> thisset = set(("Google", "Runoob", "Taobao"))
>>> thisset. add（“Facebook”）
>>> print（thisset）
{'Taobao', 'Facebook', 'Google', 'Runoob'}
```

2. 添加元素(且參數可以是清單，元組，字典等)

```
s.update( x ) #x 可以有多個，用逗號分開
>>> thisset = set(("Google", "Runoob", "Taobao"))
>>> thisset. update（{1，3}）
>>> print (thisset)
{1, 3, 'Google', 'Taobao'， 'Runoob'}
>>> thisset. update([1,4],[5,6 ]）
>>> print（thisset）
{1 , 3, 4, 5, 6, 'Google', 'Taobao', 'Runoob'}
>>>
```

3. 移除元素(如果元素不存在，則會發生錯誤)

```
s.remove( x )
>>> thisset = set(("Google", "Runoob", "Taobao"))
>>> thisset. remove（“Taobao”）
>>> print（thisset）
{'Google'， 'Runoob'}
>>> thisset. remove（“Facebook”） # 不存在會發生錯誤
Traceback （most recent call last）：
File “<stdin>”， line 1， in <module>
KeyError: 'Facebook'
>>>
```

4. 移除元素(如果元素不存在，不會發生錯誤)

```
s.discard( x )
>>> thisset = set(("Google", "Runoob", "Taobao"))
>>> thisset. discard（“Facebook”） # 不存在不會發生錯誤
>>> print（ thisset)
{'Taobao', 'Google', 'Runoob'}
```

5. 設置隨機刪除集合中的一個元素

```
s.pop()
thisset = set(("Google", "Runoob", "Taobao", "Facebook" ))
x = thisset. pop()
print(x)
```

6. 計算集合元素個數

```
len(s)
>>> thisset = set(("Google", "Runoob", "Taobao"))
>>> len（thisset）
3
```

7. 清空集合

```
s.clear()
>>> thisset = set(("Google", "Runoob", "Taobao"))
>>> thisset. clear（）
>>> print（thisset）
set()
```

8. 判斷元素是否在集合中存在

```
x in s
>>> thisset = set(("Google", "Runoob", "Taobao"))
>>> “Runoob” in thisset
True
>>> “Facebook” in thisset
False
```

ex:

```
sites = {'Google', 'Taobao', 'Runoob' , 'Facebook', 'Zhihu', 'Baidu'}

print （sites） # 輸出集合，重複的元素被自動去掉

# 成員測試
if 'Runoob' in sites ：
print（'Runoob 在集合中'）
else ：
print（ 'Runoob 不在集合中'）


# set可以進行集合運算
a = set（ 'abracadabra')
b = set('alacazam')

print（a）

print（a - b） # a 和 b 的差集

print（a | b） # a 和 b 的並集

print（a & b） # a 和 b 的交集

print（a ^ b） # a 和 b 中不同時存在的元素

```

##### 集合內置方法

| 方法                          | 描述                                                         |
| ----------------------------- | ------------------------------------------------------------ |
| add()                         | 為集合添加元素                                               |
| clear()                       | 拿掉集合中的所有元素                                         |
| copy()                        | 拷貝一個集合                                                 |
| difference()                  | 返回多個集合的差集                                           |
| difference_update()           | 拿掉集合中的元素，該元素在指定的集合也存在。                 |
| discard()                     | 刪除集合中指定的元素                                         |
| intersection()                | 返回集合的交集                                               |
| intersection_update()         | 返回集合的交集。                                             |
| isdisjoint()                  | 判斷兩個集合是否包含相同的元素，如果沒有返回 True，否則返回 False。 |
| issubset()                    | 判斷指定集合是否為該方法參數集合的子集。                     |
| issuperset()                  | 判斷該方法的參數集合是否為指定集合的子集                     |
| pop()                         | 隨機移除元素                                                 |
| remove()                      | 拿掉指定元素                                                 |
| symmetric_difference()        | 返回兩個集合中不重複的元素集合。                             |
| symmetric_difference_update() | 拿掉目前集合中在另外一個指定集合相同的元素，並將另外一個指定集合中不同的元素插入到當前集合中。 |
| union()                       | 返回兩個集合的並集                                           |
| update()                      | 給集合添加元素                                               |



# 推導式

- 從一個數據序列構建另一個新的數據序列的結構體

1. 清單（list）推導式
2. 字典（dict）推導式
3. 集合（set）推導式
4. 元組（tuple）推導式

### 清單([])

```
#過濾掉長度小於或等於3的字串清單，並將剩下的轉換成大寫字母

>>> names = ['Bob','Tom','alice','Jerry','Wendy' ，'Smith']
>>> new_names = [name. upper()for name in names if len(name)> 3]
>>> print（new_names）
['ALICE' , 'JERRY', 'WENDY', 'SMITH']

#計算 30 以內可以被 3 整除的整數
>>> multiples = [i for i in range(30) if i % 3 == 0 ]
>>> print（multiples）
[0， 3, 6, 9, 12, 15, 18 , 21, 24, 27]
```

### 字典

```
listdemo = ['Google'，'Runoob'， 'Taobao']
# 將列表中各字串值為鍵，各字符串的長度為值， 組成鍵值對
>>> newdict = {key：len（key） for key in listdemo}
>>> newdict
{'Google'： 6， 'Runoob' : 6, 'Taobao': 6}

#提供三個數位，以三個數位為鍵，三個數位的平方為值來創建字典

>>> dic = {x: x**2 for x in (2, 4, 6) }
>>> dic
{2： 4， 4： 16， 6： 36}
>>> type（dic）
< class 'dict'>
```

### 元件推導式（產生器運算式）(())

```
>>> a = (x for x in range(1,10))
>>> a
<generator object <genexpr> at 0x7faf6ee20a50> # 傳回的是生成器物件

>>> tuple（a） # 使用 tuple（） 函數，可以直接將生成器物件轉換成元組
(1, 2, 3, 4, 5, 6, 7, 8, 9)
```



# 運算符

- 算術運算子 
- 比較（關係）
- 運算符 
- 賦值運算子 
- 邏輯運算子 
- 位運算元 
- 成員運算子 
- 身份運算子 
- 運算元優先順序

1. 算術運算子

| 運算子 | 描述                                          |
| ------ | --------------------------------------------- |
| +      | 加 - 兩個物件相加                             |
| -      | 減 - 得到負數或是一個數減去另一個數           |
| *      | 乘 - 兩個數相乘或是返回一個被重複若干次的字串 |
| /      | x 除以 y                                      |
| %      | 除法的餘數                                    |
| **     | x的y次方                                      |
| //     | 取整除 - 向下取接近商的整數                   |

2. 比較運算符

| 運算子 | 描述                                                         |
| ------ | ------------------------------------------------------------ |
| ==     | 等於 - 比較物件是否相等                                      |
| !=     | 不等於 - 比較兩個物件是否不相等                              |
| >      | 大於 - 返回x是否大於y                                        |
| <      | 小於 - 返回x是否小於y。 所有比較運算符返回1表示真，返回0表示假。 這分別與特殊的變數True和False等價。 注意，這些變數名的大寫。 |
| >=     | 大於等於 - 返回x是否大於等於y。                              |
| <=     | 小於等於 - 返回x是否小於等於y。                              |

3. 賦值運算符

| 運算子 | 描述                                                         | 實例                                                         |
| ------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| =      | 簡單的賦值運算子                                             | c = a + b 將 a + b 的運算結果賦值為 c                        |
| +=     | 加法賦值運算子                                               | c += a 等效於 c = c + a                                      |
| -=     | 減法賦值運算子                                               | c -= a 等效於 c = c - a                                      |
| *=     | 乘法賦值運算子                                               | c *= a 等效於 c = c * a                                      |
| /=     | 除法賦值運算子                                               | c /= a 等效於 c = c / a                                      |
| %=     | 取模賦值運算子                                               | c %= a 等效於 c = c % a                                      |
| **=    | 冪賦值運算子                                                 | c ** = a 等效於 c = c ** a                                   |
| //=    | 取整除賦值運算子                                             | c -= a 等效於 c = c = a                                      |
| :=     | 海象運算符，可在表達式內部為變數賦值。 **Python3.8 版本新增運算符**。 | ex:<br />if (n := len(a)) > 10: <br />    print(f"List is too long ({n} elements, expected <= 10)") |

4. 位運算符

| 運算子 | 描述                                                         | 實例                                                         |
| ------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| &      | 按位與運算符：參與運算的兩個值，如果兩個相應位都為1，則該位的結果為1，否則為0 | （a & b） 輸出結果 12 ，二進位解釋： 0000 1100               |
| \|     | 按位或運算符：只要對應的二個二進位有一個為1時，結果位就為1。 | （a \| b） 輸出結果 61 ，二進位解釋： 0011 1101              |
| ^      | 按位異或運算符：當兩對應的二進位相異時，結果為1              | （a ^ b） 輸出結果 49 ，二進位解釋： 0011 0001               |
| ~      | 按位取反運算符：對數據的每個二進位位取反，即把1變為0，把0變為1。 **~x** 類似於 **-x-1** | （~a ） 輸出結果 -61 ，二進位解釋： 1100 0011， 在一個有符號二進位數的補碼形式。 |
| <<     | 左移動運算符：運算數的各二進位全部左移若干位，由“<<”右邊的數指定移動的位數，高位丟棄，低位補0。 | a << 2 輸出結果 240 ，二進位解釋： 1111 0000                 |
| >>     | 右移動運算子：把“>>”左邊的運算數的各二進位全部右移若干位，“>>”右邊的數指定移動的位數 | a >> 2 輸出結果 15 ，二進位解釋： 0000 1111                  |

5. 邏輯運算符

| 運算子 | 邏輯表達式 | 描述                                                         |
| ------ | ---------- | ------------------------------------------------------------ |
| and    | x and y    | “與” - 如果 x 為 False，x and y 傳回 x 的值，否則返回 y 的計算值。 |
| or     | x or y     | “或” - 如果 x 是 True，它返回 x 的值，否則它返回 y 的計算值。 |
| not    | not x      | “非” - 如果 x 為 True，返回 False 。 如果 x 為 False，它返回 True。 |

6. 成員運算符

| 運算子 | 描述                                                    | 實例                                             |
| ------ | ------------------------------------------------------- | ------------------------------------------------ |
| in     | 如果在指定的序列中找到值返回 True，否則返回 False。     | x 在 y 序列中 ， 如果 x 在 y 序列中傳回 True。   |
| not in | 如果在指定的序列中沒有找到值返回 True，否則返回 False。 | x 不在 y 序列中 ， 如果 x 不在 y 序列中傳回 True |

7. 身份運算符

| 運算子 | 描述                                        | 實例                                                         |
| ------ | ------------------------------------------- | ------------------------------------------------------------ |
| is     | is 是判斷兩個標識元是不是引用自一個物件     | **x is y**， 類似 **id（x） == id（y）** ， 如果引用的是同一個物件則返回 True，否則返回 False |
| is not | is not 是判斷兩個標識碼是不是引用自不同物件 | **x is not y** ， 類似 **id（x） ！= id（y）**。 如果引用的不是同一個物件則返回結果 True，否則返回 False。 |

8. 運算符優先順序

| 運算子                                                       | 描述                               |
| ------------------------------------------------------------ | ---------------------------------- |
| `(expressions...)`,`[expressions...]`, , `{key: value...}``{expressions...}` | 圓括弧的表達式                     |
| `x[index]`, , , `x[index:index]``x(arguments...)``x.attribute` | 讀取，切片，調用，屬性引用         |
| await x                                                      | await 表達式                       |
| `**`                                                         | 乘方（指數）                       |
| `+x`, , `-x``~x`                                             | 正，負，按位非 NOT                 |
| `*`, , , , `@``/``//``%`                                     | 乘，矩陣乘，除，整除，取餘         |
| `+`, `-`                                                     | 加和減                             |
| `<<`, `>>`                                                   | 移位                               |
| `&`                                                          | 按位與 AND                         |
| `^`                                                          | 按位異或 XOR                       |
| `|`                                                          | 按位或 OR                          |
| `in,not in, is,is not, <, <=, >, >=, !=, ==`                 | 比較運算，包括成員檢測和標識號檢測 |
| `not x`                                                      | 邏輯非 NOT                         |
| `and`                                                        | 邏輯與 AND                         |
| `or`                                                         | 邏輯或 OR                          |
| `if -- else`                                                 | 條件表達式                         |
| `lambda`                                                     | lambda 表達式                      |
| `:=`                                                         | 賦值表達式                         |

如果你一定要使用<>這種比較運算符，可以使用以下的方式

```
>>> from __future__ import barry_as_FLUFL
>>> 1 <> 2
True
```

### 數學函數

| 函數            | 傳回值 （ 描述 ）                                            |
| --------------- | ------------------------------------------------------------ |
| abs(x)          | 返回數字的絕對值，如abs（-10） 返回 10                       |
| ceil(x)         | 返回數位的上入整數，如math.ceil（4.1） 返回 5                |
| cmp(x, y)       | 如果 x < y 傳回 -1， 如果 x == y 傳回 0， 如果 x > y 傳回 1。 **Python 3 已廢棄，使用 （x>y）-（x<y） 替換**。 |
| exp(x)          | 返回e的x次冪（ex），如math.exp（1） 返回2.718281828459045    |
| fabs(x)         | 返回數字的絕對值，如math.fabs（-10） 返回10.0                |
| floor(x)        | 返回數位的下舍整數，如math.floor（4.9）返回 4                |
| log(x)          | 如math.log（math.e）返回1.0，math.log（100，10）返回2.0      |
| log10(x)        | 返回以10為基數的x的對數，如math.log10（100）返回 2.0         |
| max(x1, x2,...) | 返回給定參數的最大值，參數可以為序列。                       |
| min(x1, x2,...) | 返回給定參數的最小值，參數可以為序列。                       |
| modf(x)         | 返回x的整數部分與小數部分，兩部分的數值符號與x相同，整數部分以浮點型表示。 |
| pow(x, y)       | x**y 運算后的值。                                            |
| round(x [,n])   | 返回浮點數 x 的四捨五入值，如給出 n 值，則代表捨入到小數點后的位數。**其實準確的說是保留值將保留到離上一位更近的一端。** |

### 隨機數函數

| 函數                               | 描述                                                         |
| ---------------------------------- | ------------------------------------------------------------ |
| choice(seq)                        | 從序列的元素中隨機挑選一個元素，比如random.choice（range（10）），從0到9中隨機挑選一個整數。 |
| randrange ([start,\] stop [,step]) | 從指定範圍內，按指定基數遞增的集合中獲取一個隨機數，基數預設值為 1 |
| random()                           | 隨機生成下一個實數，它在[0，1）範圍內。                      |
| seed([x\])                         | 改變隨機數生成器的種子seed。 如果你不瞭解其原理，你不必特別去設定seed，Python會幫你選擇seed。 |
| shuffle(lst)                       | 將序列的所有元素隨機排序                                     |
| uniform(x, y)                      | 隨機生成下一個實數，它在[x，y]範圍內。                       |

### 三角函數

| 函數                                                         | 描述                                                 |
| ------------------------------------------------------------ | ---------------------------------------------------- |
| acos(x)                                                      | 返回x的反餘弦弧度值。                                |
| asin(x)                                                      | 返回x的反正弦弧度值。                                |
| atan(x)                                                      | 返回x的反正切弧度值。                                |
| atan2(y, x)                                                  | 返回給定的 X 及 Y 座標值的反正切值。                 |
| cos(x)                                                       | 返回x的弧度的餘弦值。                                |
| [hypot(x, y)                                                 | 返回歐幾里德範數 sqrt（x*x + y*y）。                 |
| [sin(x)](https://www.runoob.com/python3/python3-func-number-sin.html) | 返回的x弧度的正弦值。                                |
| [tan(x)](https://www.runoob.com/python3/python3-func-number-tan.html) | 返回x弧度的正切值。                                  |
| [degrees(x)](https://www.runoob.com/python3/python3-func-number-degrees.html) | 將弧度轉換為角度，如degrees（math.pi/2） ， 返回90.0 |
| [radians(x)](https://www.runoob.com/python3/python3-func-number-radians.html) | 將角度轉換為弧度                                     |

### 數學常量

| 常量 | 描述                                 |
| ---- | ------------------------------------ |
| pi   | 數學常量 pi（圓周率，一般以π來表示） |
| e    | 數學常量 e，e即自然常數（自然常數）  |

費式數列

```
# 兩個元素的總和確定了下一個數 
a, b = 0, 1
while b < 10:
    print(b)
    a, b = b, a+b
n=b
m=a+b
a=n
b=m
# output:
1
1
2
3
5
8

a, b = 0, 1
while b < 1000:
    print(b, end=',')
    a, b = b, a+b
#output:
1,1,2,3,5,8,13,21,34,55,89,144,233,377,610,987,...
```

# 條件

### 1. if(else、elif)

```
var1 = 100
if var1:
    print ("1 - if 表達式條件為 true")
    print (var1)
 
var2 = 0
if var2:
    print ("2 - if 表達式條件為 true")
    print (var2)
print ("Good bye!")
#output:
1 - if 表達式條件為 true
100
Good bye!

age = int（input（“請輸入你家狗狗的年齡： ” ))  
print("")  
if   age <= 0： 
	print（“你是在逗我吧！ ")  
elif  age == 1: 
	print( 「相當於14歲的人。 ")  
elif  age == 2: 
	print( 相當於22歲的人。 ")  
elif  age > 2: 
	human = 22 + (age -2)*5  
	print （“對應人類年齡： ”， human） 
### 退出提示  
input（“點擊 enter 鍵退出")
#output:
請輸入你家狗狗的年齡: 1

相當於14歲的人。
點擊 enter 鍵退出
```

### 運算符

| 操作符 | 描述                     |
| ------ | ------------------------ |
| `<`    | 小於                     |
| `<=`   | 小於或等於               |
| `>`    | 大於                     |
| `>=`   | 大於或等於               |
| `==`   | 等於，比較兩個值是否相等 |
| `!=`   | 不等於                   |

### 2. match... case

```
mystatus=400
print(http_error(400))

def http_error(status):
match status:
case 400:
return "Bad request"
case 404:
return "Not found"
case 418:
return "I'm a teapot"
case _:
return "Something's wrong with the internet"
#output:
Bad request
#1個 case 也可以設置多個符合條件，條件使用 | 隔開
case 401|403|404:
       return "Not allowed"
```

# 迴圈

### 1. while

```
var = 1  
while  var == 1 : # 表示式永遠為 true 
	num = int（input（“輸入一個數字 ： “）） 
	print （”你輸入的數字是： “， num)  

print  ("Good bye!")
#output:
輸入一個數字  :5
你輸入的數字是:  5
輸入一個數字  :
#可以按ctrl+c中斷

# +else
count = 0
while count<  5：
	print （count， “ 小於 5”）  
	count  =  count + 1 
else：  
	print （count， “ 大於或等於 5")
#output:
0  小於 5
1  小於 5
2  小於 5
3  小於 5
4  小於 5
5  大於或等於 5
```

### 2. for

```
sites = ["Baidu", "Google","Runoob","Taobao"]
for site in sites:
    print(site)
#output:
Baidu
Google
Runoob
Taobao
#列印字串中的每個字元
word = 'runoob'
 
for letter in word:
    print(letter)
#output:
r
u
n
o
o
b

#  1 到 5 的所有數字：
for number in range(1, 6):
    print(number)
#output:
1
2
3
4
5

#+else
for x in range(6):
  print(x)
else:
  print("Finally finished!")
#output:
0
1
2
3
4
5
Finally finished!

sites = ["Baidu", "Google","Runoob","Taobao"]
for site in sites:
    if site == "Runoob":
        print("菜鳥教程!")
        break
    print("迴圈數據 " + site)
else:
    print("沒有迴圈數據！!")
print("完成迴圈!")
#output:
迴圈數據 Baidu
迴圈數據 Google
菜鳥教程!
完成迴圈!
# +range()
>>>for i in range(5):
...     print(i)
...
0
1
2
3
4

>>>for i in range(0, 10, 3) :
    print(i)
 
    
0
3
6
9

>>>for i in range(-10, -100, -30) :
    print(i)
 
    
-10
-40
-70
# +range & len()
>>>a = ['Google', 'Baidu', 'Runoob', 'Taobao', 'QQ']
>>> for i in range(len(a)):
...     print(i, a[i])
... 
0 Google
1 Baidu
2 Runoob
3 Taobao
4 QQ

#+range->list
>>>list(range(5))
[0, 1, 2, 3, 4]
```

### 3. break & continue

```
#+break
n = 5
while n > 0:
    n -= 1
    if n == 2:
        break
    print(n)
print('迴圈结束。')
#output:
4
3
迴圈结束。

for letter in 'Runoob':     # 第一個實例
   if letter == 'b':
      break
   print ('當前字母為:', letter)
  
var = 10                    # 第二個實例
while var > 0:              
   print ('當前變數值為 :', var)
   var = var -1
   if var == 5:
      break
 
print ("Good bye!")
#output:
當前字母為: R
當前字母為: u
當前字母為: n
當前字母為: o
當前字母為: o
當前變數值為 : 10
當前變數值為 : 9
當前變數值為 : 8
當前變數值為 : 7
當前變數值為 : 6
Good bye!

#+continue

n = 5
while n > 0:
    n -= 1
    if n == 2:
        continue
    print(n)
print('迴圈结束。')
#output:
4
3
1
0
迴圈结束。

for letter in 'Runoob':     # 第一個實例
   if letter == 'o':        # 字母為 o 時跳過輸出
      continue
   print ('當前字母:', letter)
 
var = 10                    # 第二個實例
while var > 0:              
   var = var -1
   if var == 5:             # 變數為 5 時跳過輸出
      continue
   print ('當前變數值 :', var)
print ("Good bye!")
#output:
當前字母: R
當前字母: u
當前字母: n
當前字母: b
當前變數值 : 9
當前變數值 : 8
當前變數值 : 7
當前變數值 : 6
當前變數值 : 4
當前變數值 : 3
當前變數值 : 2
當前變數值 : 1
當前變數值 : 0
Good bye!
```

### 4. pass

```
for letter in 'Runoob': 
   if letter == 'o':
      pass
      print ('執行 pass')
   print ('當前字母 :', letter)
 
print ("Good bye!")
#output:
當前字母 : R
當前字母 : u
當前字母 : n
執行 pass
當前字母 : o
執行 pass
當前字母 : o
當前字母 : b
Good bye!
```

# 反覆運算器與生成器

### 1. 反覆運算器

```
>>> list=[1,2,3,4]
>> > it = iter（list） # 建立反覆運算器物件
>>> print （next（it）） # 輸出反覆運算器的下一個元素
1
>>> print (next(it))
2

list=[1,2,3,4 ] 
it = iter（list） # 建立反覆運算器物件  
for  x  in  it: 
	print  ( x, end=" ")
#output:
1 2 3 4

import sys # 引入 sys 模組 
list=[ 1,2,3,4]  
it = iter （list） # 建立反覆運算器物件 
while True：  
	try: 
		print  (next(it))   
	except  StopIteration: 
		sys. exit()
#output:
1
2
3
4

class MyNumbers:
  def __iter__(self):
    self.a = 1
    return self
 
  def __next__(self):
    x = self.a
    self.a += 1
    return x
 
myclass = MyNumbers()
myiter = iter(myclass)
 
print(next(myiter))
print(next(myiter))
print(next(myiter))
print(next(myiter))
print(next(myiter))
#output:
1
2
3
4
5

class MyNumbers:
  def __iter__(self):
    self.a = 1
    return self
 
  def __next__(self):
    if self.a <= 20:
      x = self.a
      self.a += 1
      return x
    else:
      raise StopIteration
 
myclass = MyNumbers()
myiter = iter(myclass)
 
for x in myiter:
  print(x)
#output:
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
```

### 2. 生成器

- 費式數列

```
import sys
 
def fibonacci(n): 
    a, b, counter = 0, 1, 0
    while True:
        if (counter > n): 
            return
        yield a
        a, b = b, a + b
        counter += 1
f = fibonacci(10) # f 是一個反覆運算器，由生成器返回生成
 
while True:
    try:
        print (next(f), end=" ")
    except StopIteration:
        sys.exit()
#output:
0 1 1 2 3 5 8 13 21 34 55
```



# 函數

```
def hello() :
    print("Hello World!")

hello()

def max(a, b):
    if a > b:
        return a
    else:
        return b
 
a = 4
b = 5
print(max(a, b))
#output:
5

def area(width, height):
    return width * height
 
def print_welcome(name):
    print("Welcome", name)
 
print_welcome("Runoob")
w = 4
h = 5
print("width =", w, " height =", h, " area =", area(w, h))
#output:
Welcome Runoob
width = 4  height = 5  area = 20

# 定義函數
def printme( str ):
   # 列印任何傳入的字串
   print (str)
   return
 
# 呼叫函數
printme("我要呼叫使用者自定義函數!")
printme("再次呼叫同一函數")
#output:
我要呼叫使用者自定義函數!
再次呼叫同一函數
```

### 可更改（mutable）與不可更改（immutable）物件

- 不可更改物件

```
def change(a):
    print(id(a))   # 指向的是同一個物件
    a=10
    print(id(a))   # 一個新物件
 
a=1
print(id(a))
change(a)
#output:
4379369136
4379369136
4379369424
```

- 可更改物件

```
# 可寫函數說明
def changeme( mylist ):
   "修改傳入的清單"
   mylist.append([1,2,3,4])
   print ("函數內取值： ", mylist)
   return
 
# 調用changeme函數
mylist = [10,20,30]
changeme( mylist )
print ("函數外取值： ", mylist)
#output:
函數内取值:  [10, 20, 30, [1, 2, 3, 4]]
函數外取值:  [10, 20, 30, [1, 2, 3, 4]]
```

### 參數

1. 必需參數
2. 關鍵字參數
3. 默認參數
4. 不定長參數

- 必需參數

```
#可寫函數說明
def printme( str ):
   "列印任何傳入的字串"
   print (str)
   return
 
# 調用 printme 函數，不加參數會報錯
printme()
#output:
Traceback (most recent call last):
  File "test.py", line 10, in <module>
    printme()
TypeError: printme() missing 1 required positional argument: 'str'
```

- 關鍵字參數

```
#可寫函數說明
def printme( str ):
   "列印任何傳入的字串"
   print (str)
   return
 
# 調用 printme 函數
printme( str = "菜鳥教程")
#output:
菜鳥教程
```

- 默認參數

```
#可寫函數說明
def printinfo( name, age = 35 ):
   "列印任何傳入的字串"
   print ("名字: ", name)
   print ("年齡: ", age)
   return
 
#調用printinfo函數
printinfo( age=50, name="runoob" )
print ("------------------------")
printinfo( name="runoob" )
#output:
名字: runoob
年齡: 50
------------------------
名字: runoob
年齡: 35
```

- 不定長參數

```
#可寫函數說明
def printinfo( arg1, *vartuple ):
   "列印任何傳入的字串"
   print ("輸出:")
   print (arg1)
   print (vartuple)
 
# 調用printinfo函數
printinfo( 70, 60, 50 )
#output:
輸出:
70
(60, 50)

#可寫函數說明
def printinfo( arg1, *vartuple ):
   "列印任何傳入的字串"
   print ("輸出:")
   print (arg1)
   for var in vartuple:
      print (var)
   return
 
# 調用printinfo函數
printinfo( 10 )
printinfo( 70, 60, 50 )
#output:
輸出:
10
輸出:
70
60
50

#可寫函數說明
def printinfo( arg1, **vardict ):
   "列印任何傳入的字串"
   print ("输出: ")
   print (arg1)
   print (vardict)
 
# 調用printinfo函數
printinfo(1, a=2,b=3)
#output:
輸出:
1
{'a': 2, 'b': 3}
# 聲明函數時，參數中星號 * 可以單獨出現
def f(a,b,*,c):
    return a+b+c
>>> def f(a,b,*,c):
...     return a+b+c
>>> f(1,2,c=3) # 如果單獨出現星號 *，則星號 * 後的參數必須用關鍵字傳入
6
```

### 匿名函數(lambda)

```
x = lambda a : a + 10
print(x(5))
#output:
15

# 可寫函數說明
sum = lambda arg1, arg2: arg1 + arg2
 
# 調用sum函數
print ("相加後的值為 : ", sum( 10, 20 ))
print ("相加後的值為 : ", sum( 20, 20 ))
#output:
相加後的值為 : 30
相加後的值為 : 40

def myfunc(n):
  return lambda a : a * n # 給a輸出a*n
 
mydoubler = myfunc(2)
mytripler = myfunc(3)
 
print(mydoubler(11))
print(mytripler(11))
#output:
22
33

# 可寫函數說明
def sum( arg1, arg2 ):
   # 返回2個參數的和.”
   total = arg1 + arg2
   print ("函數内 : ", total)
   return total
 
# 調用sum函數
total = sum( 10, 20 )
print ("函數外 : ", total)
#output:
函數内 : 30
函數外 : 40
```

### 強制位置參數

- 形式參數:是一個佔位元，它沒有數據，只能等到函數被調用時接收傳遞進來的數據，所以稱為形式參數，簡稱形參
- 實際參數:函數被調用時給出的參數包含了實實在在的數據，會被函數內部的代碼使用，所以稱為實際參數，簡稱實參

```
def f(a, b, /, c, d, *, e, f):
    print(a, b, c, d, e, f)
形參 a 和 b 必須使用指定位置參數(10,20)，c 或 d 可以是指定位置參數或關鍵字參數形式，而 e 和 f 要求為關鍵字參數形式(f=60)
f(10, 20, 30, d=40, e=50, f=60)
error ex:
f(10, b=20, c=30, d=40, e=50, f=60)   # b 不能使用關鍵字參數形式
f(10, 20, 30, 40, 50, f=60)           # e 必須使用關鍵字參數形式
```

### 數據結構

| 方法              | 描述                                                         |
| ----------------- | ------------------------------------------------------------ |
| list.append(x)    | 把一個元素添加到列表的結尾，相當於 a[len（a）：] = [x]。     |
| list.extend(L)    | 通過添加指定清單的所有元素來擴充清單，相當於 a[len（a）：] = L。 |
| list.insert(i, x) | 在指定位置插入一個元素。 第一個參數是準備插入到其前面的那個元素的索引，例如 a.insert（0， x） 會插入到整個清單之前，而 a.insert（len（a）， x） 相當於 a.append（x） 。 |
| list.remove(x)    | 刪除清單中值為 x 的第一個元素。 如果沒有這樣的元素，就會返回一個錯誤。 |
| list.pop([i])     | 從清單的指定位置移除元素，並將其返回。 如果沒有指定索引，a.pop（）返回最後一個元素。 元素隨即從清單中被移除。 （方法中 i 兩邊的方括弧表示這個參數是可選的，而不是要求你輸入一對方括弧，你會經常在 Python 庫參考手冊中遇到這樣的標記。 ） |
| list.clear()      | 移除清單中的所有項，等於del a[：]。                          |
| list.index(x)     | 返回清單中第一個值為 x 的元素的索引。 如果沒有匹配的元素就會返回一個錯誤。 |
| list.count(x)     | 返回 x 在清單中出現的次數。                                  |
| list.sort()       | 對清單中的元素進行排序。                                     |
| list.reverse()    | 倒排列表中的元素。                                           |
| list.copy()       | 返回清單的淺複製，等於a[：]。                                |

- ex:

```
>>> a = [66.25, 333, 333, 1, 1234.5]
>>> print（a.count（333）， a.count (66.25), a.count('x'))
2 1 0
>>> a.insert（2， -1）
>>> a.append（333）
>>> a
[ 66.25, 333, -1, 333, 1, 1234.5， 333]
>>> a.index（333）
1
>>> a.remove（333）
>>> a
[66.25, -1, 333, 1, 1234.5 ， 333]
>>> a.reverse（）
>> > a
[333, 1234.5, 1, 333 ， -1， 66.25]
>>> a.sort（ ）
>>> a
[-1， 1， 66.25, 333, 333, 1234.5]
```

- 將清單當做堆疊使用(pop（）)

```
>>> stack = [3， 4， 5]
>>> stack. append（6）
>>> stack. append（7）
>>> stack
[3， 4 ， 5， 6， 7]
>>> stack. pop（）
7
>>> stack
[3， 4， 5， 6]
>>> stack. pop（）
6
>>> stack. pop（）
5
>>> stack
[3，4]
```

- 將清單當作佇列使用

```
>>> from collections import deque
>>> queue = deque（[“Eric”， “John”， “Michael”]）
>>> queue. append（“Terry”） # Terry arrives
>>> queue. append（“Graham”） # Graham arrives
>>> queue. popleft（） # The first to arrive now leaves
'Eric'
>>> queue. popleft（） # The second to arrive now leaves
'John'
>>> queue # Remaining queue in order of arrival
deque(['Michael', 'Terry', ' Graham'])
```

- 清單推導式

```
>>> vec = [2， 4， 6]
>>> [3*x for x in vec]
[6, 12, 18]
>>> [[x, x**2] for x in vec]
[[2, 4] , [4, 16], [6, 36]]

>>> freshfruit = [' banana', ' loganberry ', 'passion fruit ']
>>> [weapon. strip() for weapon in freshfruit]
['banana', 'loganberry', 'passion fruit']

>>> [3*x for x in vec if x > 3]
[12, 18 ]
>>> [3*x for x in vec if x < 2]
[]

>>> vec1 = [2， 4， 6]
>>> vec2 = [ 4， 3， -9]
>>> [x*y for x in vec1 for y in vec2]
[8, 6, -18 , 16, 12, -36, 24, 18, -54 ]
>>> [x+y for x in vec1 for y in vec2]
[6, 5, -7, 8, 7, -5， 10， 9， -3]
>>> [vec1[i]*vec2[i] for i in range(len( vec1))]
[8, 12, -54]

>>> [str(round(355/113, i)) for i in range (1, 6)]
['3.1', '3.14' , '3.142', '3.1416', '3.14159']
```

- 嵌套清單解析

```
>>> matrix = [
...     [1, 2, 3, 4],
...     [5, 6, 7, 8],
...     [9, 10, 11, 12],
... ]
>>> [[row[i] for row in matrix] for i in range(4)]
[[1, 5, 9], [ 2, 6, 10], [3, 7, 11], [4, 8, 12]]

>>> transposed = []
>>> for i in range（4）：
... transposed. append([row[i] for row in matrix])
...
>>> transposed
[[1， 5， 9] , [2, 6, 10], [3 , 7, 11], [4, 8, 12 ]]
```

- del 語句

```
>>> a = [-1, 1, 66.25, 333, 333, 1234.5]
>>> del a[0]
>>> a
[1, 66.25, 333, 333, 1234.5 ]
>>> del a[2：4]
>>> a
[1， 66.25， 1234.5]
>>> del a[：]
>>> a
[]
# del 刪除實體變數
>>> del a
```

### 元組和序列

```
>>> t = 12345, 54321, 'hello!'
>>> t[0]
12345
>>> t
（ 12345, 54321, 'hello!' ）
>>> # Tuples may be nested：
... u = t, (1, 2, 3, 4, 5）
>>> u
（（12345， 54321 , 'hello!' ), (1, 2, 3, 4, 5 ))
```

### 集合

```
>>> basket = {'apple', 'orange', 'apple', 'pear', 'orange' ， 'banana'}
>>> print（basket） # 刪除重複的
{'orange', 'banana', 'pear', 'apple'}
>>> 'orange' in basket # 檢測成員
True
>>> 'crabgrass' in basket
False

>>> # 以下演示了兩個集合的操作
...
>>> a = set（'abracadabra'）
>>> b = set（'alacazam'）
>>> a # a 中唯一的字母
{ 'a', 'r', 'b', 'c', 'd'}
>>> a - b # 在 a 中的字母，但不在 b 中
{'r'， 'd'， 'b' }
>>> a | b # 在 a 或 b 中的字母
{'a'， 'c'， 'r'， 'd'， 'b', 'm', 'z', 'l'}
>>> a & b # 在 a 和 b 中都有的字母
{'a'， 'c'}
>>> a ^ b # 在 a 或 b 中的字母，但不同時在 a 和 b 中
{'r'， 'd'， 'b', 'm', 'z', 'l'}

>>> a = {x for x in 'abracadabra' if x not in 'abc'}
>>> a
{'r'， 'd'}
```

### 字典

```
>>> tel = {'jack'： 4098， 'sape'： 4139}
>>> tel[ 'guido'] = 4127
>>> tel
{'sape'： 4139， 'guido'： 4127， 'jack'： 4098}
>>> tel['jack']
4098
>>> del tel['sape' ]
>>> tel['irv'] = 4127
>> > tel
{'guido': 4127, 'irv': 4127, 'jack': 4098}
>>> list（tel.keys（））
['irv'， 'guido'， 'jack']
>>> sorted(tel.keys())
['guido', ' irv'， 'jack']
>>> 'guido' in tel
True
>>> 'jack' not in tel
False

>>> dict([('sape', 4139), ('guido', 4127), ('jack', 4098)])
{'sape': 4139, 'jack': 4098, 'guido': 4127}
```

### 技巧

```
>>> knights = {'gallahad': 'the pure', 'robin': 'the brave'}
>>> for k, v in knights. items():
... print(k, v)
...
gallahad the pure
robin the brave

>>> for i, v in enumerate(['tic', 'tac', 'toe'] ):
... print(i, v)
...
0 tic
1 tac
2 toe

#zip（）組合
>>> questions = ['name'， 'quest'， 'favorite color']
>>> answers = ['lancelot', 'the holy grail', 'blue']
>>> for q， a in zip（questions， answers）：
... print('What is your {0}? It is {1}.'. format(q, a))
...
What is your name? It is lancelot.
What is your quest? It is the holy grail.
What is your favorite color? It is blue.

# reversed（）
>>> for i in reversed(range(1, 10, 2) ):
... print(i)
...
9
7
5
3
1

# 使用 sorted（）
>>> basket = ['apple', 'orange', 'apple', 'pear', 'orange' ， 'banana']
>>> for f in sorted（ set(basket)):
... print(f)
...
apple
banana
orange
pear
```

# 模組

```
# Filename: support.py
 
def print_func( par ):
    print ("Hello : ", par)
    return

# Filename: test.py
# 匯入模組
import support
 
# 現在可以調用模組裡包含的函數了
support.print_func("Runoob")
$ python3 test.py 
#output:
Hello :  Runoob
```

費式數列

```
def fib(n):    
    a, b = 0, 1
    while b < n:
        print(b, end=' ')
        a, b = b, a+b
    print()
 
def fib2(n): 
    result = []
    a, b = 0, 1
    while b < n:
        result.append(b)
        a, b = b, a+b
    return result
>>> import fibo
>>>fibo.fib(1000)
1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987
>>> fibo.fib2(100)
[1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89]
>>> fibo.__name__
'fibo'
>>> fib = fibo.fib
>>> fib(500)
1 1 2 3 5 8 13 21 34 55 89 144 233 377
```

### from … import...

```
from modname import name1[, name2[, ... nameN]] # 指定模組的某個
from modname import * # 模組的所有
```

### __name__屬性

```
# Filename: using_name.py

if __name__ == '__main__':
   print('程式自身在運行')
else:
   print('我來自另一模組')
$ python using_name.py
#output:
程式自身在運行
$ python
>>> import using_name
我來自另一模組
>>>
```

### dir()函數

- 內置的函數 dir（） 可以找到模組內定義的所有名稱。 以一個字串清單的形式返回

```
>>> a = [1, 2, 3, 4, 5]
>>> import fibo
>>> fib = fibo.fib
>>> dir() # 得到一个当前模块中定义的属性列表
['__builtins__', '__name__', 'a', 'fib', 'fibo', 'sys']
>>> a = 5 # 建立一个新的变量 'a'
>>> dir()
['__builtins__', '__doc__', '__name__', 'a', 'sys']
>>>
>>> del a # 删除变量名a
>>>
>>> dir()
['__builtins__', '__doc__', '__name__', 'sys']
>>>
```

### 標準模組

- 變數 sys.ps1 和 sys.ps2 定義了主提示符和副提示符所對應的字串

```
>>> import sys
>>> sys.ps1
'>>> '
>>> sys.ps2
'... '
>>> sys.ps1 = 'C> '
C> print('Runoob!')
Runoob!
C> 
```

- package(... .py)

# 輸入和輸出

```
>>> s = 'Hello， Runoob'
>>> str（s）
'Hello， Runoob'
>>> repr（s）
“'Hello， Runoob'”
>>> str （1/7）
'0.14285714285714285'
>>> hello = 'hello， runoob\n'# repr（） 函數可以轉義字串中的特殊字元
>>> hellos = repr（hello ）
>>> print（hellos）
'hello， runoob\n'
```

- repr（） 的參數可以是 Python 的任何物件
- 輸出一個平方與立方的表

```
>>> for x in range(1, 11):
... print(repr(x). rjust(2), repr(x*x). rjust(3), end=' ')
... # 注意前一行 'end' 的使用
... print(repr(x*x*x). rjust(4))
...
1 1 1
2 4 8
3 9 27
4 16 64
5 25 125
6 36 216
7 49 343
8 64 512
9 81 729
10 100 1000

>>> for x in range(1, 11):
... print('{0:2d} {1:3d} {2:4d}'. format(x, x*x, x*x*x))
...
1 1 1
2 4 8
3 9 27
4 16 64
5 25 125
6 36 216
7 49 343
8 64 512
9 81 729
10 100 1000
```

- rjust（） ， 可以將字串靠右， 並在左邊填充空格
- 如 ljust（） 和 center（），並不會寫任何東西， 它們僅僅返回新的字串。
- zfill（）， 它會在數位的左邊填充 0

```
>>> '12'. zfill（5）
'00012'
>>> '-3.14'. zfill（7）
'-003.14'
>>> '3.14159265359'. zfill(5)
'3.14159265359'
```

- str.format（）

```
>>> print（'{}網址： “{}！”'. format（'菜鳥教程'， 'www.runoob.com'））
菜鳥教程網址： “www.runoob.com！”
```

- format（）

```
>>> print（'{0} 和 {1}'. format（'Google'， 'Runoob'））
Google 和 Runoob
>>> print（'{1} 和 {0}'. format（'Google'， 'Runoob'））
Runoob 和 Google
>>> print（'網站列表 {0}， {1}， 和 {other}。 '. format('Google', 'Runoob', other='Taobao'))
網站清單 Google， Runoob， 和 Taobao。
```

- **！a** （使用 **ascii（）**）， **！s** （使用 **str（）**） 和 **！r** （使用 **repr（）**） 可以用於在格式化某個值之前對其進行轉化

```
>>> import math
>>> print（'常量 PI 的值近似為： {}。 '. format(math. pi））
常量 PI 的值近似為： 3.141592653589793。
>>> print（『常量 PI 的值近似為： {！r}。 '. format(math. pi））
常量 PI 的值近似為： 3.141592653589793。
```

- 選項 **：** 和格式識別元可以跟著欄位名

```\
>>> table = {'Google': 1, 'Runoob': 2, 'Taobao': 3}
>>> for name， number in table. items():
... print('{0:10} ==> {1:10d}'. format(name, number))
...
Google ==> 1
Runoob ==> 2
Taobao ==> 3
```

- 傳入一個字典， 然後使用方括弧 **[]** 來存取key值

```
>>> table = {'Google': 1, 'Runoob': 2, 'Taobao': 3}
>>> print（'Runoob： {0[Runoob]:d}; Google: {0[Google]:d}; Taobao: {0[Taobao]:d}'. format(table))
Runoob: 2; Google: 1; Taobao: 3
```

- 通過在 table 變數前使用 ***\*** 來實現相同的功能

```
>>> table = {'Google': 1, 'Runoob': 2, 'Taobao': 3}
>>> print（'Runoob： {Runoob：d}; Google: {Google:d}; Taobao: {Taobao:d}'. format(**table))
Runoob: 2; Google: 1; Taobao: 3
```

### 舊式字串格式化

```
>>> import math
>>> print（『常量 PI 的值近似為：%5.3f。 ' % math. pi）
常量 PI 的值近似為：3.142。
```

- str.format（）

```
>>>"{} {}".format("hello", "world")    # 不設置指定位置， 按預設順序
'hello world'
 
>>> "{0} {1}".format("hello", "world")  # 設置指定位置
'hello world'
 
>>> "{1} {0} {1}".format("hello", "world")   # 設置指定位置
'world hello world'
>>> print("{:.2f}".format(3.1415926))
3.14
```

### 讀取鍵盤輸入

```
str = input（“請輸入：”）;
print （“你輸入的內容是： ”， str)
```

### 讀和寫檔

```
open(filename, mode)
```



| 模式 | 描述                                                         |
| ---- | ------------------------------------------------------------ |
| r    | 以唯讀方式打開檔。 檔的指標將會放在文件的開頭。 這是預設模式。 |
| rb   | 以二進位格式打開一個檔用於唯讀。 檔指標將會放在檔的開頭。    |
| r+   | 打開一個檔用於讀寫。 檔指標將會放在檔的開頭。                |
| rb+  | 以二進位格式打開一個檔用於讀寫。 檔指標將會放在檔的開頭。    |
| w    | 打開一個檔只用於寫入。 如果該檔已存在則打開檔，並從開頭開始編輯，即原有內容會被刪除。 如果該檔不存在，創建新檔。 |
| wb   | 以二進位格式打開一個檔只用於寫入。 如果該檔已存在則打開檔，並從開頭開始編輯，即原有內容會被刪除。 如果該檔不存在，創建新檔。 |
| w+   | 打開一個檔用於讀寫。 如果該檔已存在則打開檔，並從開頭開始編輯，即原有內容會被刪除。 如果該檔不存在，創建新檔。 |
| wb+  | 以二進位格式打開一個檔用於讀寫。 如果該檔已存在則打開檔，並從開頭開始編輯，即原有內容會被刪除。 如果該檔不存在，創建新檔。 |
| a    | 打開一個文件用於追加。 如果該檔已存在，檔指標將會放在文件的結尾。 也就是說，新的內容將會被寫入到已有內容之後。 如果該檔案不存在，創建新檔進行寫入。 |
| ab   | 以二進位格式打開一個檔用於追加。 如果該檔已存在，檔指標將會放在文件的結尾。 也就是說，新的內容將會被寫入到已有內容之後。 如果該檔案不存在，創建新檔進行寫入。 |
| a+   | 打開一個檔用於讀寫。 如果該檔已存在，檔指標將會放在文件的結尾。 檔打開時會是追加模式。 如果該檔不存在，創建新檔用於讀寫。 |
| ab+  | 以二進位格式打開一個檔用於追加。 如果該檔已存在，檔指標將會放在文件的結尾。 如果該檔不存在，創建新檔用於讀寫。 |



| 模式       | r    | r+   | w    | w+   | a    | a+   |
| ---------- | ---- | ---- | ---- | ---- | ---- | ---- |
| 讀         | +    | +    |      | +    |      | +    |
| 寫         |      | +    | +    | +    | +    | +    |
| 創建       |      |      | +    | +    | +    | +    |
| 覆蓋       |      |      | +    | +    |      |      |
| 指標在開始 | +    | +    | +    | +    |      |      |
| 指標在結尾 |      |      |      |      | +    | +    |

ex:

```
# 打開一個檔
f = open（“/tmp/foo.txt”， “w” ）

f.write（ “Python 是一個非常好的語言。 \n是的，的確非常好！！ \n“ ）

# 關閉打開的檔案
f.close()
$ cat /tmp/foo.txt
#output:
Python 是一个非常好的語言。
是的，的確非常好!!
```

- f.readline()

```
#！/usr/bin/python3

# 打開一個檔
f = open（“/tmp/foo.txt”， “r” )

str = f.readline()
print( str）

# 關閉打開的檔案
f.close()
#output:
Python 是一個非常好的語言。
```

- f.readlines()

```
# 打開一個檔
f = open（“/tmp/foo.txt”， “r” )

str = f.readlines()
print （str）

# 關閉打開的檔案
f.close()
#output:
['Python 是一个非常好的語言。\n','是的，的確非常好!!\n']
```

其他想法:

```
# 打開一個檔
f = open（“/tmp/foo.txt”， “r” )

for line in f:
print(line, end= ''）

# 關閉打開的檔案
f.close()
#output:
Python 是一个非常好的語言。
是的，的確非常好!!
```

- f.write()

```
#！/usr/bin/python3

# 打開一個檔
f = open（“/tmp/foo.txt”， “w” ）

num = f.write（ “Python 是一個非常好的語言。 \n是的，的確非常好！！ \n“ ）
print（num）
# 關閉打開的檔案
f.close()
#output:
29
```

- 不是字串(f.write())

```
# 打開一個檔
f = open（“/tmp/foo1.txt”， “w ")

value = ('www.runoob.com', 14)
s = str（value）
f.write（s）

# 關閉打開的檔
f.close()
# 打開 foo1.txt
$ cat /tmp/foo1.txt 
('www.runoob.com', 14)
```

### f.tell()

- 傳回檔案物件目前所處的位置， 它是從文件開頭開始算起的位元組數

### f.seek()

- 改變文件指標當前的位置， 可以使用 f.seek（offset， from_what） 函數

from_what 的值， 如果是 0 表示開頭， 如果是 1 表示目前位置， 2 表示文件的結尾，例如：

1. seek（x，0） ： 從起始位置即檔首行首字元開始移動 x 個字元
2. seek（x，1） ： 表示從當前位置往後移動x個字元
3. seek（-x，2）：表示從文件的結尾往前移動x個字元

- from_what 值為預設為0，即文件開頭。

```
>>> f = open（'/tmp/foo.txt'， 'rb+'）
>>> f.write（ b'0123456789abcdef'）
16
>>> f.seek（5 ） # 移至檔案的第六個字節
5
>>> f.read（1）
b'5'
>>> f.seek（-3， 2） # 移動到文件的倒數第三位元組
13
>>> f.read（1）
b 'd'
```

### f.close()

```
>>> f.close（）
>>> f.read（）
Traceback （most recent call last）：
File “<stdin>”， line 1， in ？
ValueError: I/O operation on closed file
#當你處理完一個檔后， 調用 f.close（） 來關閉檔並釋放系統的資源，如果嘗試再調用該檔，則會拋出異常。
```

- 當處理一個檔案物件時， 使用 with 關鍵字是非常好的方式。 在結束後， 它會幫你正確的關閉檔。

```
>>> with open('/tmp/foo.txt', 'r') as f:
... read_data = f.read（）
>>> f.closed
True
```

### pickle 模組



- **file：** 類文件物件，有read（）和readline（）介面。

```
pickle.dump(obj, file, [,protocol])
x = pickle.load(file)

import pickle

# 使用pickle模組將數據物件保存到檔
data1 = { 'a': [1, 2.0, 3, 4+6j],
'b': ('string', u'Unicode string'),
'c' : None}

selfref_list = [1, 2, 3]
selfref_list. append(selfref_list)

output = open('data.pkl', 'wb')

# Pickle dictionary using protocol 0.
pickle. dump(data1, output)

# Pickle the list using the highest protocol available.
pickle. dump(selfref_list, output, -1)

output. close()

import pprint， pickle

#使用pickle模块从文件中重构python对象
pkl_file = open('data.pkl', 'rb')

data1 = pickle. load(pkl_file)
pprint. pprint(data1)

data2 = pickle. load(pkl_file)
pprint. pprint(data2)

pkl_file. close()
```

# File（檔）

參數說明：

1. file： 必需，文件路徑（相對或者絕對路徑）。
2. mode： 可選，文件打開模式
3. buffering： 設置緩衝
4. encoding： 一般使用utf8
5. errors： 報錯級別
6. newline： 區分換行符
7. closefd： 傳入的file參數類型
8. opener： 設定自定義開啟器，開啟器的返回值必須是一個打開的檔描述符。

mode 參數

| 模式 | 描述                                                         |
| ---- | ------------------------------------------------------------ |
| t    | 文字模式 （預設）。                                          |
| x    | 寫模式，新建一個檔，如果該檔已存在則會報錯。                 |
| b    | 二進位模式。                                                 |
| +    | 打開一個檔進行更新（可讀可寫）。                             |
| U    | 通用換行模式（**Python 3 不支援**）。                        |
| r    | 以唯讀方式打開檔。 檔的指標將會放在文件的開頭。 這是預設模式。 |
| rb   | 以二進位格式打開一個檔用於唯讀。 檔指標將會放在檔的開頭。 這是預設模式。 一般用於非文本檔如圖片等。 |
| r+   | 打開一個檔用於讀寫。 檔指標將會放在檔的開頭。                |
| rb+  | 以二進位格式打開一個檔用於讀寫。 檔指標將會放在檔的開頭。 一般用於非文本檔如圖片等。 |
| w    | 打開一個檔只用於寫入。 如果該檔已存在則打開檔，並從開頭開始編輯，即原有內容會被刪除。 如果該檔不存在，創建新檔。 |
| wb   | 以二進位格式打開一個檔只用於寫入。 如果該檔已存在則打開檔，並從開頭開始編輯，即原有內容會被刪除。 如果該檔不存在，創建新檔。 一般用於非文本檔如圖片等。 |
| w+   | 打開一個檔用於讀寫。 如果該檔已存在則打開檔，並從開頭開始編輯，即原有內容會被刪除。 如果該檔不存在，創建新檔。 |
| wb+  | 以二進位格式打開一個檔用於讀寫。 如果該檔已存在則打開檔，並從開頭開始編輯，即原有內容會被刪除。 如果該檔不存在，創建新檔。 一般用於非文本檔如圖片等。 |
| a    | 打開一個文件用於追加。 如果該檔已存在，檔指標將會放在文件的結尾。 也就是說，新的內容將會被寫入到已有內容之後。 如果該檔案不存在，創建新檔進行寫入。 |
| ab   | 以二進位格式打開一個檔用於追加。 如果該檔已存在，檔指標將會放在文件的結尾。 也就是說，新的內容將會被寫入到已有內容之後。 如果該檔案不存在，創建新檔進行寫入。 |
| a+   | 打開一個檔用於讀寫。 如果該檔已存在，檔指標將會放在文件的結尾。 檔打開時會是追加模式。 如果該檔不存在，創建新檔用於讀寫。 |
| ab+  | 以二進位格式打開一個檔用於追加。 如果該檔已存在，檔指標將會放在文件的結尾。 如果該檔不存在，創建新檔用於讀寫。 |

### file 物件

| 方法                         | 描述                                                         |
| ---------------------------- | ------------------------------------------------------------ |
| file.close()                 | 關閉檔案。 關閉後檔不能再進行讀寫操作。                      |
| file.flush()                 | 刷新文件內部緩衝，直接把內部緩衝區的數據立刻寫入檔， 而不是被動的等待輸出緩衝區寫入。 |
| file.fileno()                | 返回一個整型的檔描述符（file descriptor FD 整型）， 可以用在如os模組的read方法等一些底層操作上。 |
| file.isatty()                | 如果文件連接到一個終端設備返回 True，否則返回 False。        |
| file.next()                  | Python 3 中的 File 物件不支援 next（） 方法。返回檔下一行。  |
| file.read([size])            | 從文件讀取指定的位元組數，如果未給定或為負則讀取所有。       |
| file.readline([size])        | 讀取整行，包括 “\n” 字元。                                   |
| file.readlines([sizeint\])   | 讀取所有行並返回清單，若給定sizeint>0，返回總和大約為sizeint位元組的行， 實際讀取值可能比 sizeint 較大， 因為需要填充緩衝區。 |
| file.seek(offset[, whence\]) | 移動檔案讀取指標到指定位置                                   |
| file.tell()                  | 返回檔案當前位置。                                           |
| file.truncate([size\])       | 從檔的首行首字元開始截斷，截斷檔為size 個字元，無size表示從當前位置截斷; 截斷之後後面的所有字元被刪除，其中 windows 系統下的換行代表2個字元大小。 |
| file.write(str)              | 將字串寫入檔，返回的是寫入的字元長度。                       |
| file.writelines(sequence)    | 向檔寫入一個序列字串清單，如果需要換行則要自己加入每行的換行符。 |

# 錯誤和異常

### 語法錯誤

```
>>> while True print('Hello world')
  File "<stdin>", line 1, in ?
    while True print('Hello world')
                   ^
SyntaxError: invalid syntax
```

### 異常

```
>>> 10 * (1/0)             # 0 不能作為除數，觸發異常
Traceback (most recent call last):
  File "<stdin>", line 1, in ?
ZeroDivisionError: division by zero
>>> 4 + spam*3             # spam 未定義，觸發異常
Traceback (most recent call last):
  File "<stdin>", line 1, in ?
NameError: name 'spam' is not defined
>>> '2' + 2               # int 不能與 str 相加，觸發異常
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: can only concatenate str (not "int") to str
```

### 異常處理

- try/except

```

while True:
    try: # 執行代碼
        x = int(input(“請輸入一個數字： ”))
        break
    except ValueError: # 發生異常時執行的代碼
        print(“您輸入的不是數字，請再次嘗試輸入！”)
```

- 一个except子句可以同时处理多个异常

```
except (RuntimeError, TypeError, NameError):
    pass
```

- 你可以使用這種方法列印一個錯誤信息，然後再次把異常拋出

```
import sys

try:
    f = open('myfile.txt')
    s = f.readline()
    i = int(s.strip())
except OSError as err:
    print("OS error: {0}".format(err))
except ValueError:
    print("Could not convert data to an integer.")
except:
    print("Unexpected error:", sys.exc_info()[0])
    raise
```

### +else

- else 子句將在 try 子句沒有發生任何異常的時候執行

```
# try 語句中判斷檔是否可以打開
for arg in sys.argv[1:]:
    try:
        f = open(arg, 'r')
    except IOError:
        print('cannot open', arg)
    else:
        print(arg, 'has', len(f.readlines()), 'lines')
        f.close()
```

- 使用 else 子句比把所有的語句都放在 try 子句裡面要好，這樣可以避免一些意想不到，而 except 又無法捕獲的異常。

### try-finally(try+except+else+finally)

```
try: # 執行代碼
    runoob()
except AssertionError as error: # 發生異常時執行的代碼
    print(error)
else: # 沒有異常時執行的代碼
    try:
        with open('file.log') as file:
            read_data = file.read()
    except FileNotFoundError as fnf_error:
        print(fnf_error)
finally: # 不管有沒異常時執行的代碼
    print('這句話，無論異常是否發生都會執行。 ')
```

### 拋出異常

```
x = 10
if x > 5: # 如果 x 大於 5 就觸發異常
    raise Exception('x 不能大於 5。x 的值為: {}'.format(x))
#output:
Traceback (most recent call last):
  File "test.py", line 3, in <module>
    raise Exception('x 不能大於 5。x 的值為: {}'.format(x))
Exception: x 不能大於 5。x 的值為: 10
```

- raise 唯一的一個參數指定了要被拋出的異常。 
- 那麼一個簡單的 raise 語句就可以再次把它拋出

```
>>> try:
        raise NameError('HiThere')  # 模拟一个异常。
    except NameError:
        print('An exception flew by!')
        raise
   
An exception flew by!
Traceback (most recent call last):
  File "<stdin>", line 2, in ?
NameError: HiThere
```

### 使用者自定義異常

```
>>> class MyError(Exception):
        def __init__(self, value):
            self.value = value
        def __str__(self):
            return repr(self.value)
   
>>> try:
        raise MyError(2*2)
    except MyError as e:
        print('My exception occurred, value:', e.value)
   
My exception occurred, value: 4
>>> raise MyError('oops!')
Traceback (most recent call last):
  File "<stdin>", line 1, in ?
__main__.MyError: 'oops!'
```

### 定義清理行為

```
>>> try:
...     raise KeyboardInterrupt
... finally:
...     print('Goodbye, world!')
...
Goodbye, world!
Traceback (most recent call last):
  File "<stdin>", line 2, in <module>
KeyboardInterrupt
```

### 預定義的清理行為

```
#當執行完畢后，檔會保持打開狀態，並沒有被關閉
for line in open("myfile.txt"):
    print(line, end="")
#在處理過程中出問題了，檔 f 總是會關閉
with open("myfile.txt") as f:
    for line in f:
        print(line, end="")
```

# 物件導向

1. **類（Class）：** 用來描述具有相同的屬性和方法的物件的集合。 它定義了該集合中每個物件所共有的屬性和方法。 對像是類的實例。
2. **方法：**類中定義的函數。
3. **類變數：**類變數在整個實例化的物件中是公用的。 類變數定義在類中且在函數體之外。 類變數通常不作為實例變數使用。
4. **數據成員：**類變數或者實例變數用於處理類及其實例對象的相關的數據。
5. **方法重寫：**如果從父類繼承的方法不能滿足子類的需求，可以對其進行改寫，這個過程叫方法的覆蓋（override），也稱為方法的重寫。
6. **局部變數：**定義在方法中的變數，只作用於當前實例的類。
7. **實例變數：**在類的聲明中，屬性是用變數來表示的，這種變數就稱為實例變數，實例變數就是一個用 self 修飾的變數。
8. **繼承：**即一個派生類（derived class）繼承基類（base class）的字段和方法。 繼承也允許把一個派生類的對象作為一個基類物件對待。
9. **實例化：**創建一個類的實例，類的具體物件。
10. **對象：**通過類定義的數據結構實例。 物件包括兩個數據成員（類變數和實例變數）和方法。

```
#!/usr/bin/python3
 
class MyClass:
    """一個簡單的類實例"""
    i = 12345
    def f(self):
        return 'hello world'
 
# 實例化類
x = MyClass()
 
# 存取類別的屬性和方法
print("MyClass 類的屬性 i 為：", x.i)
print("MyClass 類的方法 f 輸出為：", x.f())
#output:
MyClass 類的屬性 i 為： 12345
MyClass 類的方法 f 輸出為：hello world
```

- __ init ___() (用x = MyClass()可以被調用)

```
class Complex:
    def __init__(self, realpart, imagpart):
        self.r = realpart
        self.i = imagpart
x = Complex(3.0, -4.5)
print(x.r, x.i)   # 输出结果：3.0 -4.5
```

- self:必須有一個額外的第一個參數名稱，叫self
  - 是物件導向重要的組成之一
  - 函數其呼叫第一物件
  - 就是物件本身
    - ex1


```
class Test:
    def prt(self):
        print(self)
        print(self.__class__)
 
t = Test()
t.prt()
#output:
<__main__.Test instance at 0x100771878>
__main__.Test

class Test:
    def prt(runoob):
        print(runoob)
        print(runoob.__class__)
 
t = Test()
t.prt()
#output:
<__main__.Test instance at 0x100771878>
__main__.Test

ex1:
p= ("app",10)
p.name會 = app
p.age 會 = 10
# 用函數包起來
_init_(p,"app",10)
```

### 類的方法(def)

```
#類定義
class people:
    #定義基本屬性
    name = ''
    age = 0
    #定義私有屬性，私有屬性在類外部無法直接進行訪問
    __weight = 0
    #定義構造方法
    def __init__(self,n,a,w):
        self.name = n
        self.age = a
        self.__weight = w
    def speak(self):
        print("%s 說： 我 %d 歲。" %(self.name,self.age))
 
# 實例化類
p = people('runoob',10,30)
p.speak()
#output:
 runoob 說： 我 10 歲。
```

### 多重繼承

```
class people:
    
    name = ''
    age = 0
    #定義私有屬性，私有屬性在類外部無法直接進行訪問
    __weight = 0
    def __init__(self,n,a,w):
        self.name = n
        self.age = a
        self.__weight = w
    def speak(self):
        print("%s 說: 我 %d 歲。" %(self.name,self.age))
 
#單繼承範例
class student(people):
    grade = ''
    def __init__(self,n,a,w,g):
        #用父類構函
        people.__init__(self,n,a,w)
        self.grade = g
    #覆寫父類的方法
    def speak(self):
        print("%s 說: 我 %d 歲了，我在讀 %d 年級"%(self.name,self.age,self.grade))
 
#另一个類，多重繼承之前的準備
class speaker():
    topic = ''
    name = ''
    def __init__(self,n,t):
        self.name = n
        self.topic = t
    def speak(self):
        print("我叫 %s，我是一个演說家，我演講的主題是 %s"%(self.name,self.topic))
 
#多重繼承
class sample(speaker,student):
    a =''
    def __init__(self,n,a,w,g,t):
        student.__init__(self,n,a,w,g)
        speaker.__init__(self,n,t)
 
test = sample("Tim",25,80,4,"Python")
test.speak()   #方法相同，默認用的是在括號中参數位置排前父類的方法
#output:
我叫 Tim，我是一个演說家，我演講的主題是 python
```

### 方法覆寫(Override)

```
#!/usr/bin/python3
 
class Parent:        # 定義父類
   def myMethod(self):
      print ('調用父類方法')
 
class Child(Parent): # 定義子類
   def myMethod(self):
      print ('調用子類方法')
 
c = Child()          # 子類實例
c.myMethod()         # 子類調用覆寫方法
super(Child,c).myMethod() #用子類對象調用父類已被覆蓋的方法
#output:
調用子類方法
調用父類方法
```

### 類屬性與方法

- _private_attrs:該屬性為私有，不能在類的外部被使用或直接訪問。在類內部的方法中使用時 self. _private_attrs。

```
class JustCounter:
    __secretCount = 0  # 私有變量
    publicCount = 0    # 公開變量
 
    def count(self):
        self.__secretCount += 1
        self.publicCount += 1
        print (self.__secretCount)
 
counter = JustCounter()
counter.count()
counter.count()
print (counter.publicCount)
print (counter.__secretCount)  # 報錯，實例不能訪問私有變量
#output:
Traceback (most recent call last):
  File "test.py", line 16, in <module>
    print (counter.__secretCount)  # 报错，实例不能访问私有变量
AttributeError: 'JustCounter' object has no attribute '__secretCount'
```

類的專有方法：

```
__init__ : 構造函數，在生成對象時調用
__del__ : 析構函數，釋放對象時使用
__repr__ : 打印，轉換
__setitem__ : 按照索引賦值
__getitem__: 按照索引獲取值
__len__: 獲得長度
__cmp__: 比較運算
__call__: 函數調用
__add__: 加
__sub__: 減
__mul__: 乘
__truediv__: 除
__mod__: 求餘
__pow__: 次方
```

### 運算子多載

```
class Vector:
   def __init__(self, a, b):
      self.a = a
      self.b = b
 
   def __str__(self):
      return 'Vector (%d, %d)' % (self.a, self.b)
   
   def __add__(self,other):
      return Vector(self.a + other.a, self.b + other.b)
 
v1 = Vector(2,10)
v2 = Vector(5,-2)
print (v1 + v2)
#output:
Vector(7,8)
```

# 命名空間和作用域

```
# var1 是全局名稱
var1 = 5
def some_func():
 
    # var2 是局部名稱
    var2 = 6
    def some_inner_func():
 
        # var3 是內嵌的局部名稱
        var3 = 7
```

### 全局变量和局部变量

```
#!/usr/bin/python3
 
total = 0 # 這是一個全局變量
# 可寫函數說明
def sum( arg1, arg2 ):
    #返回2個參數的和."
    total = arg1 + arg2 # total在這裡是局部變量.
    print ("函數內是局部變量 : ", total)
    return total
 
#調用sum函數
sum( 10, 20 )
print ("函數外是全局變量 : ", total)
#output:
函數內是局部變量 :  30
函數外是全局變量 :  0
```

### global 和 nonlocal关键字

- global

```
num = 1
def fun1():
    global num  # 需要使用 global 關鍵字聲明
    print(num) 
    num = 123
    print(num)
fun1()
print(num)
#output:
1
123
123
```

- nonlocal

```
def outer():
    num = 10
    def inner():
        nonlocal num   # nonlocal關鍵字聲明
        num = 100
        print(num)
    inner()
    print(num)
outer()
#output:
100
100
```

- 因為 test 函數中的 a 使用的是局部，未定義，無法修改

```
a = 10
def test():
    a = a + 1
    print(a)
test()

way1:
a = 10
def test(a):
    a = a + 1
    print(a)
test(a)
way2:
a = 10
def test():
    global a
    a = a + 1
    print(a)
test()
```

# 標準函式庫(Standard Library)

```
>>> import os
>>> os.getcwd()      # 返回當前的工作目錄
'C:\\Python34'
>>> os.chdir('/server/accesslogs')   # 修改當前的工作目錄
>>> os.system('mkdir today')   # 執行系統命令 mkdir 
0
>>> dir(os)
<returns a list of all module functions>
>>> help(os)
<returns an extensive manual page created from the module's docstrings>
```

## 文件萬用字元

```
>>> import glob
>>> glob.glob('*.py')
['primes.py', 'random.py', 'quote.py']
```

### 命令行參數

```
>>> import sys
>>> print(sys.argv)
['demo.py', 'one', 'two', 'three']
```

### 錯誤輸出重導向和程序終止

```\
>>> sys.stderr.write('Warning, log file not found starting a new one\n')
Warning, log file not found starting a new one
```

### 字符串正則匹配

```
>>> import re
>>> re.findall(r'\bf[a-z]*', 'which foot or hand fell fastest')
['foot', 'fell', 'fastest']
>>> re.sub(r'(\b[a-z]+) \1', r'\1', 'cat in the the hat')
'cat in the hat'
```

### 數學

```
>>> import math
>>> math.cos(math.pi / 4)
0.70710678118654757
>>> math.log(1024, 2)
10.0
>>> import random
>>> random.choice(['apple', 'pear', 'banana'])
'apple'
>>> random.random()    # random float
0.17970987693706186
>>> random.randrange(6)    # random integer chosen from range(6)
4
>>> random.sample(range(100), 10)   # 1-100選10數字
[30, 83, 16, 4, 8, 81, 41, 50, 18, 33]
```

### 上網

```
>>> from urllib.request import urlopen
>>> for line in urlopen('http://tycho.usno.navy.mil/cgi-bin/timer.pl'):
...     line = line.decode('utf-8')  # Decoding the binary data to text.
...     if 'EST' in line or 'EDT' in line:  # look for Eastern Time
...         print(line)

<BR>Nov. 25, 09:43:32 PM EST

>>> import smtplib
>>> server = smtplib.SMTP('localhost')
>>> server.sendmail('soothsayer@example.org', 'jcaesar@example.org',
... """To: jcaesar@example.org
... From: soothsayer@example.org
...
... Beware the Ides of March.
... """)
>>> server.quit()
```

### 日期和時間

```
>>> # dates are easily constructed and formatted
>>> from datetime import date
>>> now = date.today()
>>> now
datetime.date(2003, 12, 2)
>>> now.strftime("%m-%d-%y. %d %b %Y is a %A on the %d day of %B.")
'12-02-03. 02 Dec 2003 is a Tuesday on the 02 day of December.'

>>> # dates support calendar arithmetic
>>> birthday = date(1964, 7, 31)
>>> age = now - birthday
>>> age.days
14368
```

### 資料壓縮

```
>>> import zlib
>>> s = b'witch which has which witches wrist watch'
>>> len(s)
41
>>> t = zlib.compress(s)
>>> len(t)
37
>>> zlib.decompress(t)
b'witch which has which witches wrist watch'
>>> zlib.crc32(s)
226805979
```

### 性能評估

```
>>> from timeit import Timer
>>> Timer('t=a; a=b; b=t', 'a=1; b=2').timeit()
0.57535828626024577
>>> Timer('a,b = b,a', 'a=1; b=2').timeit()
0.54962537085770791
```

### 測試模組

ex1:

```
def average(values):
    """Computes the arithmetic mean of a list of numbers.

    >>> print(average([20, 30, 70]))
    40.0
    """
    return sum(values) / len(values)

import doctest
doctest.testmod()   # 自動驗證嵌入測試
```

ex2:

```
import unittest

class TestStatisticalFunctions(unittest.TestCase):

    def test_average(self):
        self.assertEqual(average([20, 30, 70]), 40.0)
        self.assertEqual(round(average([1, 5, 7]), 1), 4.3)
        self.assertRaises(ZeroDivisionError, average, [])
        self.assertRaises(TypeError, average, 20, 30, 70)

unittest.main() # Calling from the command line invokes all tests
```




