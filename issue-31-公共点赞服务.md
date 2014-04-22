#### 版本库
https://github.com/mindpin/cloud-like

#### 开发说明

现在需要一个web服务，以 mongoDB 作为数据存储后端。此服务具有以下特性：

1 用户使用该服务需通过 mindpin 账号登录此服务（HTTP后台验证方式，实现方法可询问 @fushang318）<br/>
2 每个用户登录后，将获得一个 secret 字串（写在页面上）。32位的16进制字符串<br/>
3 用户可以进行以下几种 HTTP 请求：<br/>

```
POST 请求
url: /api/like
params:
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  scope: scope名称，可以为空，为空（'' 或 nil）时也对应一个特殊scope。
  key: key名称(key的取值只允许[A-Za-z0-9]字符)
处理方法：
  服务端根据 secret 找到对应用户，在该用户的数据中，对应的 scope 下面，将指定的key 标记为like。如果key本身已经被标记过，则覆盖数据。

response: 
{
  key:'xxx', 
  scope:'xxx',
  user_id:'xxx',
  user_name:'xxx'
}
```

```
POST 请求
url: /api/unlike
params:
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  scope: scope名称，可以为空，为空（'' 或 nil）时也对应一个特殊scope。
  key: key名称(key的取值只允许[A-Za-z0-9]字符)
处理方法：
  服务端根据 secret 找到对应用户，在该用户的数据中，对应的 scope 下面，将指定的key 取消like标记。如果key没有被标记过就什么都不用做

response: 
{
  key:'xxx', 
  scope:'xxx',
  user_id:'xxx',
  user_name:'xxx'
}
```

```
GET 请求
url: /api/like_count
  scope: scope名称，可以为空，为空（'' 或 nil）时也对应一个特殊scope。
  key: key名称(key的取值只允许[A-Za-z0-9]字符)
处理方法：
  查询对应的 scope 下面，对应的 key 被标记的次数

response: 
{
  scope:'xxx',
  key:'xxx', 
  count:xxx
}
```

