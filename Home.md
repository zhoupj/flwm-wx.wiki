### return
```
{"succ": false, "data": null, "total": 1, "page_size": 0, "code": "3001", "err_desc": "错误"}
{"succ": true, "data":["a","b","c"], "total": 1, "page_size": 0, "code": "3001", "err_desc": "错误"}
```
### 我的

#### 首次授权注册 /user/register 
* input:code,name 
* 返回对象
#### 每次登录/user/login （相等于查询用户信息接口，sessionId 之后再优化）
* input:code
#### 退出 /user/quit
* input:user_id (登录后返回的内容中的id)
#### /user/member_activity 会员活动
* input:无
```
{"succ": true, "data": "[{\"id\":1,\"act_code\":\"week_v\",\"act_name\":\"\\u5468VIP\",\"act_desc\":\"\\u9650\\u65f6\\u4e94\\u6298\",\"act_state\":1,\"amount\":1090},{\"id\":2,\"act_code\":\"month_v\",\"act_name\":\"\\u6708\\u5ea6VIP\",\"act_desc\":\"\\u9650\\u65f6\\u4e94\\u6298\",\"act_state\":1,\"amount\":3900},{\"id\":3,\"act_code\":\"season_v\",\"act_name\":\"\\u5b63\\u5ea6VIP\",\"act_desc\":\"\\u9650\\u65f6\\u4e94\\u6298\",\"act_state\":1,\"amount\":12900},{\"id\":4,\"act_code\":\"year_v\",\"act_name\":\"\\u5e74\\u5ea6VIP\",\"act_desc\":\"\\u9650\\u65f6\\u4e94\\u6298\",\"act_state\":1,\"amount\":42900}]", "total": 1, "page_size": 0, "code": "1000", "err_desc": ""}
```
#### 购买会员 /user/buy_member
*input:user_id,act_id
#### 提建议/user/suggest
*input:user_id,txt

### 首页
#### /index/atclist 文章列表 （下拉刷新，不用知道总数）
*input:pn,sz 页号(从0开始)，分页大小
#### /index/atcdetail 详情 
*input：id (上面返回的id)

### 查找页


