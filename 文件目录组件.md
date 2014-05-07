## 分为三部分逻辑
个人网盘<br/>
公共网盘<br/>
收到的共享文件<br/>

### 个人网盘

模型
```ruby
class MediaResource
  include Mongoid::Document
  include Mongoid::Timestamps

  # 关联的文件条目
  field :file_entity_id, :type => Integer

  # 名称
  field :name, :type => String

  # 是否是目录
  field :is_dir, :type => Boolean, :default => false

  # 父级 MediaResource
  field :dir_id, :type => Integer, :default => 0

  # 拥有者
  field :creator_id, :type => Integer

  # 最后被操作时间
  field :fileops_time, :type => DateTime

  # 是否已经被删除
  field :is_removed, :type => Boolean, :default => false

  # 子级 MediaResource 的数量
  field :files_count, :type => Integer, :default => 0

  # 所属分类
  field :category_id, :type => Integer

  # 所属 scope
  field :scope,       :type => String
end

```

类方法
```ruby
# 创建文件夹
MediaResource.create_folder(scope, user, '/a/b/c')
# 创建文件
MediaResource.put(scope, user, '/a/b/c/太极图.jpg', jpg_file)
# 获取指定目录的 media_resource
MediaResource.get(scope, user, '/a/b/c')
# 获取指定目录下的 media_resource 数组
MediaResource.gets(scope, user, '/a/b/')
# 替换 media_resource
MediaResource.replace(scope, user, '/a/b/c', file)
# 查询修改时间新于某个时间的 media_resouce 信息
#{
#  :entries  => [
#    {
#      :bytes    => 0,
#      :path     => '/a/b',
#      :is_dir   => true,
#      :contents => [
#        {
#          :bytes    => xxx,
#          :path     => '/a/b/xxx.jpg',
#          :is_dir   => false,
#        }
#      ]
#    },
#    ..........
#  ],
#  :cursor   => new_cursor,
#  :has_more => true|false
#}
MediaResource.delta(scope, user, Time.now, limit = 100)
# 获取某个用户的某个scope下的根路径下的 media_resource
MediaResource.of_creator(user).of_scope(scope).root_res

```

实例方法
```ruby
# 删除（is_removed 字段标记为true,假删除）
media_resource.remove
# 是否是文件夹
media_resource.is_dir? 
# 父级media_resource
media_resource.dir
# 子media_resources
media_resource.media_resources
# 路径
media_resource.path
# 如果是视频，可以获取视频时间
# xx:xx:xx 的格式
media_resource.video_time_str
```