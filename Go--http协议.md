## octet-stream
header 头 Content-Type 字段的一个值，代表未知类型，当服务器无法识别该类型时返回
浏览器从header头中解析出该请求后，就会自动下载，而不会尝试调用程序打开

    w http.ResponseWriter
 
    w.Header().Add("Content-Type", "application/octet-stream")

