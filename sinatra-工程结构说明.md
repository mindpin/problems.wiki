## config/mongoid.yml
```
production:
  sessions:
    default:
      database: example-production
      hosts:
        - 192.168.1.7:27017

development:
  sessions:
    default:
      database: example-development
      hosts:
        - 192.168.1.7:27017
test:
  sessions:
    default:
      database: example-test
      hosts:
        - 192.168.1.7:27017

```

## config/env.rb 
文件中声明整个项目 require 了哪些文件 和 哪些gem

## lib/app.rb 
工程的 controller 文件

## templates/***.haml 
工程的视图文件

## assets/javascripts/**.coffee 
把coffee script 文件放在这里就可以直接被页面引用了

## assets/javascripts/**.js 
把 js 文件放在这里就可以直接被页面引用了

## assets/stylesheets/**.scss
把 scss 文件放在这里就可以直接被页面引用了

## assets/stylesheets/**.css
把 css 文件放在这里就可以直接被页面引用了

## lib/models/**.rb 
1 把模型文件放到这里

2 在 config/env.rb 中声明 
```
  require File.expand_path("../../lib/models/xxx",__FILE__)
```
然后就可以使用模型类了

## lib/helpers/**.rb 
1 把helper文件放到这里（文件中声明一个 module）

2 在 config/env.rb 中声明 
```
  require File.expand_path("../../lib/models/xxx",__FILE__)
```

3 在 lib/app.rb 中的 class xxApp 中声明
```
  helpers XXXHelper
```
4 这样 helper 中的方法就可以在 app.rb 的 action 中和 haml 中使用了
