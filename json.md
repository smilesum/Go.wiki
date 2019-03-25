## go打印json串
```go
json_str := ioutil.ReadFile("./data.json")
var out bytes.Buffer
json.Indent(&out, josn_str, "", "\t") 
//第三个参数是每行的前缀，第四个参数是每个元素之间的分割符，每个元素默认会换行，所以用跳到下一个tab位
out.WriteTo(os.Stdout)
```