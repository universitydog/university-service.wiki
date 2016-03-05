#接口说明
本接口主要提供博主信息查询、博主列表查询、博主个人博客列表查询等。

#1.博主列表查询
##请求参数
|参数名称|参数命名|参数类型|是否可空|备注|
|------|-------|-------|---|---|
|当前页码|page|int|否|>=1|
|一页显示数量	|size|	int	|否	||

##接口地址
xxx/blogger/list

##测试地址
http://xxxxx

##返回结果
###有数据 
    {"code": 1, 
    "msg": "success", 
    "data": [
        {
            "name": "张三", 
            "nickname": "风之翼", 
            "introduce": "我是最好的", 
            "ponits": 10020, 
            "rank": 66, 
            "blogid": "u2329849", 
            "love": 78, 
            "createtime": 1435547653558, 
            "imgurl": "http://xxxx"
        }, 
        {
            "name": "李四", 
            "nickname": "狂风", 
            "introduce": "你们这群菜逼", 
            "ponits": 234, 
            "rank": 6666, 
            "blogid": "u2334229849", 
            "love": 743, 
            "createtime": 1435547653558, 
            "imgurl": "http://xxxx"
        }
    ], 
    "total": 3, 
    "page": 1, 
    "size": 20}
###失败
{"code":0,"msg":"暂无数据"}

##结果集说明
|参数名称|参数命名|参数类型|是否可空|备注|
|------|-------|-------|---|---|
|当前页码|page|int|否||
|总共页数|total|int|否||
|本页大小|size|int|否||
|data|data|list|否|数据key，list中的实体名称为blogger|
|博客id|blogid|int|可为0|csdn博客id或者其它平台id，此为主键。blogger.blogid|
|博主名字|realname|string|否|博主的真实名字，blogger.realname|
|昵称|nickname|string|否|博主昵称，blogger.nickname|
|个人介绍|introduce|string|否|博主的自我介绍|
|积分|ponits|int|可为0|csdn积分，或者其它积分。后期如果有其它平台数据，此列可为0|
|排名|rank|int|可为0|csdn排名|
|被关注数|love|int|可为0|app端用户点击关注的数量，用于首页推荐数据的筛选|
|创建时间|createtime|long|否||
|头像|imgurl|int|否|头像url地址|

#2.博客列表查询
根据某一博主id以及其它条件查询博客列表
##请求参数
|参数名称|参数命名|参数类型|是否可空|备注|
|------|-------|-------|---|---|
|当前页码|page|int|否|>=1|
|一页显示数量	|size|	int	|否	||
|关键字|keyword|string|可|输入关键字，可以过滤不需要的列表内容。为空即查询所有。|
