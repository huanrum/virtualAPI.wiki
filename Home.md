使用它，主要是配置自己的config.json文件。
它的内容是一个键值对### [url]和### [返回数据]，url里面可以带参数 login/:user,返回数据里面也是可以带参数的，使用同样的结构 :user.
`{
"/ana/:user": {
            "returnCode": "0",
            "data": {
                "pageNumber": ":pageNumber",
                "list:1-12": {
                    "id": "[+]",
                    "name": "[()6-10]",
                    "date": "[1960-2012]-[01-12]-[01-30]",
                    "user":":user",
                    "ip":"192.168.1.[1-255]"
                }
            }
        }
}`

