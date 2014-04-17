经过思路整理觉得关于 user secret 的逻辑如下比较合理

www.mindpin.com 的修改
================
1 www.mindpin.com 验证API返回的用户信息应该包括 secret

2 www.mindpin.com 提供根据secret返回用户信息的API
```
  url 
    /api/user_info
  method 
    get
  params
    secret
  response
    {
      user_id: user.uid,
      secret:  user.secret,
      name:    user.name,
      email:   user.email,
      avatar:  user.avatar
    }
```

kv_service 的修改
=================
1 修改 kv_service 的验证逻辑，验证成功后把用户信息同步到这个工程的user 表

2 根据 secret 操作和读取数据的API中，如果找不到secret相关用户，就调用 www.mindpin.com/api/user_info 同步用户信息到本工程后在进行后续操作

web-url-collector 的修改
====================
同 kv_service 的修改
