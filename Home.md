### return
```
{"succ": false, "data": null, "total": 1, "page_size": 0, "code": "3001", "err_desc": "错误"}
{"succ": true, "data":["a","b","c"], "total": 1, "page_size": 0, "code": "3001", "err_desc": "错误"}
```
### 我的

#### 每次登录/login
* input:code,name 
#### 退出 /quit
*  (后台退出到前台)
#### /user/activity 会员活动
* input:无
```
{"succ": true, "data": "[{\"id\":1,\"act_code\":\"week_v\",\"act_name\":\"\\u5468VIP\",\"act_desc\":\"\\u9650\\u65f6\\u4e94\\u6298\",\"act_state\":1,\"amount\":1090},{\"id\":2,\"act_code\":\"month_v\",\"act_name\":\"\\u6708\\u5ea6VIP\",\"act_desc\":\"\\u9650\\u65f6\\u4e94\\u6298\",\"act_state\":1,\"amount\":3900},{\"id\":3,\"act_code\":\"season_v\",\"act_name\":\"\\u5b63\\u5ea6VIP\",\"act_desc\":\"\\u9650\\u65f6\\u4e94\\u6298\",\"act_state\":1,\"amount\":12900},{\"id\":4,\"act_code\":\"year_v\",\"act_name\":\"\\u5e74\\u5ea6VIP\",\"act_desc\":\"\\u9650\\u65f6\\u4e94\\u6298\",\"act_state\":1,\"amount\":42900}]", "total": 1, "page_size": 0, "code": "1000", "err_desc": ""}
```
#### 购买会员 /user/buy_member
*input:actId
#### 提建议/user/suggest
*input:txt (最长200)

### 首页
#### /art/list 文章列表 （下拉刷新，不用知道总数）
*input:pn,sz 页号(从0开始)，分页大小
#### /art/detail 详情 
*input：id (上面返回的id)

### 查找页

## 搜索
#### /search/search
input:
```
 //data
    tradeDate; 交易日期
    totals;总市值
    rps250;股价强度排名
    fluof250d;一年波动
    difftohigh250;差值比例
    pettm;市盈率
    turn;换手率
    hkHoldingAmount;港资持仓金额
    fundHolding;基金持仓
    ssr2;净利润排名
```
