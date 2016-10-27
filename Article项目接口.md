# 接口说明
接口主要提供[CRUD]操作 提供爬虫, APP客户端, 网站的查询 修改 删除 保存操作/目前提供 保存文章,查询博主列表文章,简单搜索博主列表文章等.
# 1.保存文章
##请求参数
|参数名称|参数命名|参数类型|是否可空|备注|
|------|-------|-------|---|---|
|文章标题|title|string|否||
|文章发布时间|titleDate|string|否|
|类型|typeId|int|是|
|导入时间|inputDate|string|否|
|文章URL|url|string|否|
|文章标签|tags|string|否|
|作者ID|authorId|string|否||
##例子
    {
          "title": "hibernate core",
          "titleDate": "2015-12-12 00:00:00",
          "typeId": 1,
          "inputDate": "2015-01-12 00:00:00",
          "url": "http://www.csdn.net/xinyao/contolr",
          "tags": "hibernate, android",
          "authorId": "dsfsdf4444"
    }
##接口地址
http://15959lq147.51mypc.cn/article
##测试地址
http://15959lq147.51mypc.cn/article
##返回结果
###成功
    {
    "code": 1, 
    "msg": "success"
    }
###失败
    {
    "code": -1, 
    "msg": "操作失败"
    }
# 2.查询博主文章列表
##请求参数
|参数名称|参数命名|参数类型|是否可空|备注|
|------|-------|-------|---|---|
|当前页码|page|int|否|>=1|
|一页显示数量	|size|	int	|否	|
|作者Id	|authorId|	string	|否	|
##接口地址
http://15959lq147.51mypc.cn/v1/article?authorId=Fank&page=1&size=11
##测试地址
http://15959lq147.51mypc.cn/****
##返回结果
###有数据
    {"code": 1, 
    "msg": "success", 
    "data": [
        {
            "id": 1, 
            "tags": "hibernate, spring, android", 
            "title": "hibernate", 
            "titleDate": "2015-12-12 00:00:00", 
            "inputDate": "2015-01-21 00:00:00", 
            "url": "http://blog.csdn.net/chensheng913/article/details/35611", 
            "typeId": 1,
            "authorId": "df32444"
        }, 
        {
            "id": 2, 
            "tags": "hibernate, spring, android", 
            "title": "hibernate", 
            "titleDate": "2015-02-12 00:00:00", 
            "inputDate": "2015-01-21 00:00:00", 
            "url": "http://blog.csdn.net/chensheng913/article/details/35611", 
            "typeId": 0,
            "authorId": "dsf34444"
        }
    ], 
    "total": 3, 
    "page": 1, 
    "size": 20
    }
###失败
    {
    "code":0,
    "msg":"暂无数据"
    }
##结果集说明
###有数据
|参数名称|参数命名|参数类型|是否可空|备注|
|------|-------|-------|---|---|
|状态码|code|int|否||
|消息|msg|string|否||
|总共页数|total|int|否||
|当前页码|page|int|否|>=1|
|本页大小|size|int|否||
|data|data|list|否|data下是一个list集合|
|文章ID|id|int|可为null|data.文章ID 此为主键。article.id|
|标签|tags|string|否|data.标签|
|文章标题|title|string|否|data.文章标题|
|文章发布时间|titleDate|string|否|data.文章发布时间|
|导入时间|inputDate|string|否|data.导入时间|
|url|url|string|否|data.url|
|类型|typeId|int|否|data.类型|
|作者ID|authorId|string|否|外键|data.作者ID|

# 3.搜索博主列表文章
描述：搜索功能根据某些字段查询对应的博主列表文章
##请求参数
|参数名称|参数命名|参数类型|是否可空|备注|
|------|-------|-------|---|---|
|搜索|sea|string|否||
|当前页码|page|int|否|>=1|
|一页显示数量|size|int|否|
|作者ID|authorId|string|否|

##请求类型
POST

##请求JSON
```
{
  "sea":"小明",
  "authorId":"xiaoming",
  "page":"1",
  "size":"20"
}
```

##接口地址
http://15959lq147.51mypc.cn/v1/article/search
##测试地址
http://15959lq147.51mypc.cn/***
##返回结果
###有数据
    {"code": 1, 
    "msg": "success", 
    "data": [
        {
            "id": 1, 
            "tags": "hibernate, spring, android", 
            "title": "hibernate", 
            "titleDate": "2015-12-12 00:00:00", 
            "inputDate": "2015-01-21 00:00:00", 
            "url": "http://blog.csdn.net/chensheng913/article/details/35611", 
            "typeId": 1,
            "authorId": "3dsf434"
        }, 
        {
            "id": 2, 
            "tags": "hibernate, spring, android", 
            "title": "hibernate", 
            "titleDate": "2015-02-12 00:00:00", 
            "inputDate": "2015-01-21 00:00:00", 
            "url": "http://blog.csdn.net/chensheng913/article/details/35611", 
            "typeId": 0,
            "authorId": "dfg43455"
        }
    ], 
    "total": 3, 
    "page": 1, 
    "size": 20
    }
###无数据
    {
    "code": 0, 
    "msg": "没有数据"
    }
###失败
    {
    "code": -1, 
    "msg": "操作失败"
    }
##结果集说明
###有数据
|参数名称|参数命名|参数类型|是否可空|备注|
|------|-------|-------|---|---|
|状态码|code|int|否||
|消息|msg|string|否||
|总共页数|total|int|否||
|当前页码|page|int|否|>=1|
|本页大小|size|int|否||
|data|data|list|否|data下是一个list集合|
|文章ID|id|int|可为null|data.文章ID 此为主键。article.id|
|标签|tags|string|否|data.标签|
|文章标题|title|string|否|data.文章标题|
|文章发布时间|titleDate|string|否|data.文章发布时间|
|导入时间|inputDate|string|否|data.导入时间|
|url|url|string|否|data.url|
|类型|typeId|int|否|data.类型|
|作者ID|authorId|string|否|外键|data.作者ID|