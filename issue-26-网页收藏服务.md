该服务提供HTTP接口用于收藏网页：

```
收藏网址：
POST 请求 
url: /collect_url
params:
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  url: 要收藏的网页地址，规范和短网址服务的规范相同。
  title: 网页标题，必填
  desc: 网页描述，可以为空
  image_url: 网页代表图片url，可以为空
  tags: tags 字符串，以英文逗号分隔
处理方法：
  服务端根据 secret 找到对应用户，在该用户的数据中，创建 url 收藏记录，并且使用 [[issue-23-tags存储服务]] 来保存tag.

response: 
{
  url: 原始url
  short_url: 短网址，调用短网址服务生成
  title: ..
  desc: ..
  image_url: ..
  tags: ['..', '..', '..'] # 字符串数组
  user_id:'xxx',
  user_name:'xxx'
}
```

同时，此服务需要提供一个 web 界面，用户可以登录后通过这个web界面来查看自己收藏的网页。


补充说明
=======
```
scope 的名字是 web_page_collector

url_info
  url: 要收藏的网页地址，规范和短网址服务的规范相同。
  title: 网页标题，必填
  desc: 网页描述，可以为空
  image_url: 网页代表图片url，可以为空
  short_url: 调用 short_url 服务的 http api 得到

key_tag
  key: url_info_id
  tags: 给 url 打的 tag
```

--------------------

20140421 修改
=======

- 需要一个根据 secret 查用户信息的API，且要求能 ajax 跨域访问。

```
url: http://4ye.mindpin.com/api/user_info
method: get
params:
  secret
response: 
  {
    id: 1004,
    name: "fushang318",
    login: "fushang318@gmail.com",
    email: "fushang318@gmail.com",
    secret: "xxxxdsfsadfsdfdsfsdfsdf",
    avatar: "http://4ye.mindpin.com/static_files/uploads/user/avatar/1004/normal_TX9hprsP.jpg"
}
```
- 需要一个 api 检查网址是否收集过：

```
检查网址是否已收藏：
POST 请求 
url: /check_url
params:
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  url: 要检查的网页地址，规范和短网址服务的规范相同。
处理方法：
  服务端根据 secret 找到对应用户，在该用户的数据中，检查传入的 url 是否收藏过.

response: 

# 如果该用户收藏过此网址：
{
  collected: true
  data: {
    url: 原始url
    short_url: 短网址，调用短网址服务生成
    title: ..
    desc: ..
    image_url: ..
    tags: ['..', '..', '..'] # 字符串数组
    user_id:'xxx',
    user_name:'xxx'
    site_url: .. # collect.4ye.me 上对应 show 页面的 url。
  }
}

# 如果用户没有收藏过此网址
{
  collected: false
  data: {
    url: 原始url
    short_url: 短网址，调用短网址服务生成
  }
}
```

- 当收集失败时，返回的错误信息需要封装成以下形式：
```
状态码：400 （BAD REQUEST）
{
  status: 'error'
  info: '...' # 出错原因，一句话描述
}
```

- 给原先的 API 增加修改特性。
```
url: /collect_url

参数中增加 
update，默认为 false

当 update: true 时。

如果网址已收集，则用新信息替换旧信息。
```
