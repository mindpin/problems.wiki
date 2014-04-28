该服务用于保存前端组件取得的选区信息数据

部署url：range-data.4ye.me

```
保存选区：
POST 请求 
url: /write_range
params:
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  url: 选区所在的网页地址，规范和短网址服务的规范相同。
  range_data: 选区数据，一个字符串
处理方法：
  服务端根据 secret 找到对应用户，在该用户的数据中，找到对应的url数据（此url数据不存在则创建），并给该url添加一个选区数据。模型层面上，一个用户对应多个url，一个url对应多个选区。

response: 
{
  user_id:'xxx',
  user_name:'xxx'
  url: 传入的 url
  range_data: 传入的 range_data
  ranges: [ 此url上当前所有的选区数据，包括刚传入的这条，按创建时间排列，后创建的在前
    {
      data: ...
      created_at: 'xxxx-xx-xx xx:xx:xx' 数据创建时间，东八区
    }
    ...
  ]
}
```


```
读取选区：
GET
url: /read_ranges
params:
  secret: 对应用户的secret，服务端根据此串找到对应用户。
  url: 选区所在的网页地址，规范和短网址服务的规范相同。

处理方法：
  服务端根据 secret 找到对应用户，在该用户的数据中，找到对应的url数据，返回该url上的所有选区数据。
  如果url不存在则返回空数组。

response: 
{
  user_id:'xxx',
  user_name:'xxx'
  url: 传入的 url
  ranges: [ 此url上当前所有的选区数据，包括刚传入的这条，按创建时间排列，后创建的在前
    {
      data: ...
      created_at: 'xxxx-xx-xx xx:xx:xx' 数据创建时间，东八区
    }
    ...
  ]
}

```

工程代码已提交至https://github.com/mindpin/range-data