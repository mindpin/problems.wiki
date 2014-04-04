现在需要一个web服务，以 mongoDB 作为数据存储后端。此服务具有以下特性：

1 用户使用该服务需通过 mindpin 账号登录此服务（HTTP后台验证方式，实现方法可询问 @fushang318）<br/>
2 每个用户登录后，将获得一个 secret 字串（写在页面上）。32位的16进制字符串<br/>
3 用户可以进行以下两种 HTTP 请求：<br/>

```
POST 请求
url: /write
params:
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  scope: scope名称，可以为空，为空（'' 或 nil）时也对应一个特殊scope。
  key: key名称
  value: 值
  callback(可选): jsonp回调函数名，当该参数存在时返回"callbackFunc(responseData....)"
处理方法：
  服务端根据secret找到对应用户，在该用户的数据中，对应的 scope 下面，将value写入指定的key。如果key本身已存在，则覆盖数据。
  （每个scope就相当于一个大hash）

GET 请求
url: /read
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  scope: scope名称，可以为空，为空（'' 或 nil）时也对应一个特殊scope。
  key: key名称
  callback(可选): jsonp回调函数名，当该参数存在时返回"callbackFunc(responseData....)"
处理方法：
  服务端根据secret找到对应用户，在该用户的数据中，对应的 scope 下面，取出指定的key的value
```

key，value 都是字符串。key的取值只允许[A-Za-z0-9]字符，value不限制。

当调用jsonp api时，需要把请求放到script标签里，如

```html
<script src="http://host/read?key=key1&value=value1&callback=a_func"></script>
```

且当前javascript环境里应该存在a_func名称的函数