# 发送消息接口
>维护人员：**Peter**  
>创建时间：2019-04-01

## 接口简介
请求QQ辅助脚本-发送消息任务数据 

## 接口任务列表
| 消息 | 联系人 | 看点 | 动态 |
| :---: |:---:|:---:|:---:|
| 发送消息 | 添加好友 | 刷看点 |相册更新|
| 回复消息 | 加群 ||发说说|
|  | 通过好友 ||好友动态|
| | 留痕 ||小秘密|
||||附近动态|
||||兴趣部落|

### 请求地址
/api

### 请求类型
Htpt GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| app | string | 是 | app名称 | qq | - |
| task | string | 否 | 任务 | send_msg | - |


### 返回正确JSON示例
```javascript
{
   "send_msg": {
      "status": true,
      "send_type": 1,
      "send_to": [
         "关键词1",
         "关键词2"
      ],
      "msg": {
         "msg_type": 1,
         "text": [
            "消息1",
            "消息2"
         ],
         "image": [
            "img1",
            "img2",
            "img3"
         ],
         "video": [
            "video1",
            "video2",
            "video3"
         ],
         "tuya": [
            "涂鸦1",
            "涂鸦2"
         ]
      },
      "num": 10,
      "sleep_time": 10
   },
}
```

### 备注说明
如无task参数, 则获取qq所有单项任务参数
也通过设置task参数获取多项任务
例如 /api?app=qq&task=send_msg,reply_msg
```javascript
{
   "send_msg": {
      "status": true,
      "send_type": 1,
      "send_to": [
         "修身",
         "qqBaby"
      ],
      "msg": {
         "msg_type": 1,
         "text": [
            "消息1",
            "消息2"
         ],
         "image": [
            "img1",
            "img2",
            "img3"
         ],
         "video": [
            "video1",
            "video2",
            "video3"
         ],
         "tuya": [
            "涂鸦1",
            "涂鸦2"
         ]
      },
      "num": 10,
      "sleep_time": 10
   },
   "reply_msg": {
      "status": true,
      "msg": {
         "msg_type": 1,
         "text": [
            "消息1",
            "消息2"
         ],
         "image": [
            "img1",
            "img2",
            "img3"
         ],
         "video": [
            "video1",
            "video2",
            "video3"
         ]
      },
      "num": 10,
      "sleep_time": 10,
      "ai": {
         "username": "user",
         "password": "password",
         "token": "token"
      }
   },
}
```

### 修改日志

