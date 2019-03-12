## 实现文件自动下载
* header 头 Content-Type 字段的一个值，代表二进制文件
* 浏览器从header头中解析出该值后，就会自动下载，而不会尝试调用程序打开
* Content-Disposition:attachment代表附件，filename告诉浏览器将下载的文件命名为
```go
    w http.ResponseWriter
    w.Header().Add("Content-Type", "application/octet-stream")
    w.Header().Add("Content-Disposition", "attachment;filename="+fileName)   
```

## 发送get请求
```go
url := "https://github.com/smilesum/Go/wiki/Go-HTTP/_edit"
rsp, _ :=http.Get(url)
defer rsp.Body.Close()

body, _ := ioutil.ReadAll(rsp.Body)
```

