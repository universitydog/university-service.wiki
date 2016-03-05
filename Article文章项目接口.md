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
    "msg": "success",
    "data":"true" 
    }
###失败
    {
    "code": 0, 
    "msg": "error",
    "data":"false" 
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



