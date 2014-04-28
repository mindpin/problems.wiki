此文档作为解决方案来源于：[issue#23](https://github.com/mindpin/problems/issues/23)

现在需要一个web服务，以 mongoDB 作为数据存储后端。此服务具有以下特性：

1 用户使用该服务需通过 mindpin 账号登录此服务（HTTP后台验证方式，实现方法可询问 @fushang318）<br/>
2 每个用户登录后，将获得一个 secret 字串（写在页面上）。32位的16进制字符串<br/>
3 用户可以进行以下几种 HTTP 请求：<br/>

```
POST 请求
url: /write_tags
params:
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  scope: scope名称，可以为空，为空（'' 或 nil）时也对应一个特殊scope。
  key: key名称
  tags: tags 字符串，以英文逗号分隔
  callback(可选): jsonp回调函数名，当该参数存在时返回"callbackFunc(responseData....)"
处理方法：
  服务端根据 secret 找到对应用户，在该用户的数据中，对应的 scope 下面，将指定的key 标记上指定的 tags。如果key本身已经被标记过，则覆盖数据。
  （每个 scope 就相当于一个大 hash）

response: 
{
  key:'xxx', 
  tags:['xxx', 'xxx', ...],
  scope:'xxx',
  user_id:'xxx',
  user_name:'xxx'
}
```

```
GET 请求
url: /read_tags
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  scope: scope名称，可以为空，为空（'' 或 nil）时也对应一个特殊scope。
  key: key名称
  callback(可选): jsonp回调函数名，当该参数存在时返回"callbackFunc(responseData....)"
处理方法：
  服务端根据 secret 找到对应用户，在该用户的数据中，对应的 scope 下面，取出指定的 key 的 tags

response: 
{
  key:'xxx', 
  tags:['xxx', 'xxx', ...],
  scope:'xxx',
  user_id:'xxx',
  user_name:'xxx'
}
```

```
GET 请求
url: /find_by_tags
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  scope: scope名称，可以为空，为空（'' 或 nil）时也对应一个特殊scope。
  tags: tags 字符串，以英文逗号分隔
  callback(可选): jsonp回调函数名，当该参数存在时返回"callbackFunc(responseData....)"
处理方法：
  服务端根据 secret 找到对应用户，在该用户的数据中，对应的 scope 下面，以传入的多个 tags 进行搜索，同时具有传入的 tag 的 key 会被取出。

response: 
{
  input_tags: ['xxx', 'xxx', 'xxx', ...]
  scope: 'xxx'
  keys: [
    {
      key:'xxx', 
      tags:['xxx', 'xxx', ...],
      scope:'xxx',
      user_id:'xxx',
      user_name:'xxx'
    }
  ]
}
```

key，tags 都是字符串。key的取值只允许[A-Za-z0-9]字符，tag不限制但是不能是英文逗号。

当调用jsonp api时，需要把请求放到script标签里，如

```html
<script src="http://host/read?key=key1&value=value1&callback=a_func"></script>
```

且当前javascript环境里应该存在a_func名称的函数


--------------------------
2014 04 28 新增


GET请求，传入一个 scope 和一组 key，返回每个 key 对应的 tags
```
GET 请求
url: /read_tags_of_keys
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  scope: scope名称，可以为空，为空（'' 或 nil）时也对应一个特殊scope。
  keys: 用半角逗号分割的多个key组成的字符串
处理方法：
  服务端根据 secret 找到对应用户，在该用户的数据中，对应的 scope 下面，取出指定的 key 的 tags

response: 
{
  scope: 'xxx'
  keys: [
    {
      key:'xxx', 
      tags:['xxx', 'xxx', ...],
      scope:'xxx',
      user_id:'xxx',
      user_name:'xxx'
    },
    ....
  ]
}
```

GET请求，传入 secret, scope 和 count ，返回 secret 对应 user 使用最多的 tags （返回个数为 count 个）。
```
GET 请求
url: /read_hot_tags
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  scope: scope名称，可以为空，为空（'' 或 nil）时也对应一个特殊scope。
  count: 返回的 tag 的个数
处理方法：
  服务端根据 secret 找到对应用户，在该用户的数据中，对应的 scope 下面，按tag使用次数排序，最多的在前面，取出前count个tag信息
response: 


{
  scope: 'xxx'
  tags: [
    {
      tag: 'xxx',
      use_count: 'x'  // 该 tag 在该 scope 下被该用户使用的次数
      last_use_at: 'xxxx-xx-xx xx:xx:xx' // 最后一次使用时间
    },
    ...
  ],
  user_id:'xxx',
  user_name:'xxx'
}
```


GET请求，传入 secret, scope 和 count ，返回 secret 对应 user 最近使用的 tags （返回个数为 count 个）。
```
GET 请求
url: /read_recent_tags
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  scope: scope名称，可以为空，为空（'' 或 nil）时也对应一个特殊scope。
  count: 返回的 tag 的个数
处理方法：
  服务端根据 secret 找到对应用户，在该用户的数据中，对应的 scope 下面，按tag最近使用时间排序，最近的在前面，取出前count个tag信息
response: 
{
  scope: 'xxx'
  tags: [
    {
      tag: 'xxx',
      use_count: 'x'  // 该 tag 在该 scope 下被该用户使用的次数
      last_use_at: 'xxxx-xx-xx xx:xx:xx' // 最后一次使用时间
    },
    ...
  ],
  user_id:'xxx',
  user_name:'xxx'
}
```