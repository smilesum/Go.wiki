## 顺序
   1. defer按照FILO的顺序执行也就是保存在栈中。
   2. 先执行return,return将值保存在临时变量中(匿名返回)，或者有名返回值中
   3. 执行defer。
   4. 函数携带返回值退出。

## 测试
```go
func t() (i int){
	i = 1
	defer func() {
		i++
	}()
	return 9
}

func main() {
	fmt.Println(t())
}
输出: 10
```

> 参考: https://studygolang.com/articles/4809