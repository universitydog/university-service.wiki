# 接口说明
接口主要提供[CRUD]操作 提供爬虫, APP客户端, 网站的查询 修改 删除 保存操作/目前提供 保存文章,查询博主列表文章,简单搜索博主列表文章等.
# 1.保存文章
##请求参数
|参数名称|参数命名|参数类型|是否可空|备注|
|------|-------|-------|---|---|
|文章标题|title|string|否||
|文章发布时间|titleDate|string|否|
|类型|type|int|是|
|导入时间|inputDate|string|否|
|文章URL|url|string|否|
|文章标签|tags|string|否|
|博主ID|id|int|否||
##例子
    {
    "code": 1, 
    "msg": "success",
    "data":"{
            "title": "hibernate core",
            "titleDate": "2015-12-12 00:00:00",
            "type": 1,
            "inputDate": "2015-01-12 00:00:00",
            "url": "http://www.csdn.net/xinyao/contolr",
            "tags": "hibernate, android",
            "bloggerId": 1
            }" 
    }
##接口地址
xxx/article
##测试地址
http://xxxxx
##返回结果
###成功
    {
    "code": 1, 
    "msg": "保存成功",
    "data":"true" 
    }
###失败
    {
    "code": -1, 
    "msg": "保存失败"
    }
# 2.查询博主列表文章
##请求参数
|参数名称|参数命名|参数类型|是否可空|备注|
|------|-------|-------|---|---|
|当前页码|page|int|否|>=1|
|一页显示数量	|size|	int	|否	|
|博主Id	|bloggerId|	int	|否	|
##接口地址
xxx/article/12?page=1&size=11
##测试地址
http://xxxxx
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
            "type": 1, 
            "createtime": "2015-01-21 00:00:00"
        }, 
        {
            "id": 2, 
            "tags": "hibernate, spring, android", 
            "title": "hibernate", 
            "titleDate": "2015-02-12 00:00:00", 
            "inputDate": "2015-01-21 00:00:00", 
            "url": "http://blog.csdn.net/chensheng913/article/details/35611", 
            "type": 0, 
            "createtime": "2015-01-21 00:00:00"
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
###成功
|参数名称|参数命名|参数类型|是否可空|备注|
|------|-------|-------|---|---|
|当前页码|page|int|否||
|总共页数|total|int|否||
|本页大小|size|int|否||
|data|data|list|否|数据key，list中的实体名称为article|
|博客id|blogid|int|可为0|csdn博客id或者其它平台id，此为主键。blogger.blogid|
|博主名字|realname|string|否|博主的真实名字，blogger.realname|
|昵称|nickname|string|否|博主昵称，blogger.nickname|
|个人介绍|introduce|string|否|博主的自我介绍|
|积分|ponits|int|可为0|csdn积分，或者其它积分。后期如果有其它平台数据，此列可为0|
|排名|rank|int|可为0|csdn排名|
|被关注数|love|int|可为0|app端用户点击关注的数量，用于首页推荐数据的筛选|
|创建时间|createtime|long|否||
|头像|imgurl|int|否|头像url地址|


