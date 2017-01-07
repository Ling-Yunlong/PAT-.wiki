# 常用的Python函数
##Python split()
### Python split()通过指定分隔符对字符串进行切片，如果参数num 有指定值，则仅分隔 num 个子字符串。
`str.split(str="", num=string.count(str)).` 
### str -- 分隔符，默认为空格。num -- 分割次数。
### 返回分割后的字符串列表。
### 实例
`#!/usr/bin/python`

`str = "Line1-abcdef \nLine2-abc \nLine4-abcd";`

`print str.split( );`

`print str.split(' ', 1 );`
### 结果
`['Line1-abcdef', 'Line2-abc', 'Line4-abcd']`

`['Line1-abcdef', '\nLine2-abc \nLine4-abcd']`

