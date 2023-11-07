# 什么是RE

runtime error, 也叫 segmentation fault, 意味着你的程序进行了:

空指针解引用/数组越界访问/调用禁用函数/分配的内存忘记free..

其中,空指针解引用,数组越界和scanf忘加&最为常见.

注意,CSUOJ可以使用register,不过大概快不了多少.