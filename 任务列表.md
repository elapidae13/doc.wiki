## 发送文字

这是一个 `两步任务`。

第一步:xxxx

第二步:xxx

#### 任务名称

send_text_message

#### 任务参数

Key | Type | Description | Example Value
-- | --  | -- | --
wxid | String | 目标用户或群组 wxid  | 1234@chatroom
content | String | 文字内容 | 你好
at_target | String | 向群发消息时，要 @ 的用户，以逗号分隔 | wxid_111,wxid_222

#### 两步任务的第一次回执

Key | Type | Description | Example Value
-- | --  | -- | --
field_msgId | long | 这条消息在微信本地数据库中的 id | 1193212

#### 两步任务的第二次回执

Key | Type | Description | Example Value
-- | --  | -- | --
field_msgId | long | 第一步回执中返回的，这条消息在微信本地数据库中的 id | 1193212
field_msgSvrId | long | 这条消息在微信服务器上的 id | 3398712

## 修改好友备注

#### 任务名称

update_user_remark

#### 任务参数

Key | Type | Description | Example Value
-- | --  | -- | --
wxid | String | 目标用户 wxid | 1234@chatroom
remark_name | String | 文字内容 | 小王

#### 任务回执

null
