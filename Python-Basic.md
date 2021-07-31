https://blog.csdn.net/weixin_42232219/article/details/88801946

# sum()
1. 一行代码实现1--100之和
* `>>> range(1,4)`
* `[1, 2, 3]`
* `>>> sum(range(1, 101))`
* `5050`

# global
函数内部global声明 修改全局变量

a = 5

def fun():
    global a
    a = 2
    print(a)

fun()
print(a)