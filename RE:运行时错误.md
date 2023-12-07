# 什么是RE

runtime error,也叫 segmentation fault,意味着你的程序进行了:

空指针解引用/数组越界访问/调用禁用函数

其中,空指针解引用和数组越界最为常见.

如果你使用了malloc/calloc/realloc而没有free,CSUOJ不会判错,但是如果free多了,会触发RE.

所以在CSUOJ,能不用heap就不用heap,能不free就不free.

如果一定要用,建议使用valgrind -s, g++ -fsanitize=address 命令或gdb之类的工具多次诊断内存是否泄漏,数组是否越界.

注意,CSUOJ可以使用register,不过大概快不了多少.