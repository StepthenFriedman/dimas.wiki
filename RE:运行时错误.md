# 什么是RE

runtime error, 也叫 segmentation fault, 意味着你的程序进行了:

空指针解引用/数组越界访问/调用禁用函数/..

其中,空指针解引用和数组越界最为常见,可以通过一些工具在线下找出问题,比如dmalloc.

注意,CSUOJ可以使用register,不过大概快不了多少.