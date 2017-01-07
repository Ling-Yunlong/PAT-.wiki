# 常用的Python函数
##Python split()
### 描述：
Python split()通过指定分隔符对字符串进行切片，如果参数num 有指定值，则仅分隔 num 个子字符串。
###函数语法： 
`str.split(str="", num=string.count(str)).` 
### 参数：
str -- 分隔符，默认为空格。num -- 分割次数。
### 返回值：
分割后的字符串列表。
### 实例：
`#!/usr/bin/python`

`str = "Line1-abcdef \nLine2-abc \nLine4-abcd";`

`print str.split( );`

`print str.split(' ', 1 );`
### 结果：
`['Line1-abcdef', 'Line2-abc', 'Line4-abcd']`

`['Line1-abcdef', '\nLine2-abc \nLine4-abcd']`


## Python strip()
###描述： 
Python strip() 方法用于移除字符串头尾指定的字符（默认为空格）。
### 函数语法：
`str.strip([chars]);`
### 参数：
chars -- 移除字符串头尾指定的字符。
### 返回值：
移除字符串头尾指定的字符生成的新字符串。
### 实例：
`#!/usr/bin/python`

`str = "0000000this is string example....wow!!!0000000";`

`print str.strip( '0' );`
### 结果：
`this is string example....wow!!!`

