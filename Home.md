zmall-be后端接口wiki文档，每个接口主要格式如下

# 接口名称

**接口请求的URL 接口请求方式(POST, DELETE, PUT, GET)**
>request
```
请求参数
```
>response

success
```
// status为0表示接口请求操作成功
{
  "status": 0,
  "msg" : "succeess msg"
  "data": "response body data"
}
```
fail
```
// status为1表示接口请求操作失败，只有status信息与msg信息
{
  "status": 1,
  "msg": "error msg"
}
```