# OpenClaw 飞书插件 (feishu-openclaw-plugin)
开箱即用的飞书全能力插件，包含飞书IM、日历、任务、多维表格、云文档等所有常用功能，配套8个专属技能，无需额外开发即可直接使用。

## 功能清单
### ✅ 已支持工具
| 分类 | 工具列表 | 功能说明 |
|------|----------|----------|
| **IM消息** | `feishu_im_user_message` | 发送/回复私聊/群聊消息 |
| | `feishu_im_user_get_messages` | 获取群聊/单聊历史消息 |
| | `feishu_im_user_get_thread_messages` | 获取话题内消息 |
| | `feishu_im_user_search_messages` | 跨会话搜索消息 |
| | `feishu_im_user_fetch_resource` | 下载消息中的图片/文件 |
| | `feishu_im_message_reaction` | 给消息添加表情回复 |
| | `feishu_im_message_recall` | 撤回消息 |
| | `feishu_im_bot_upload` | 上传图片/文件到飞书 |
| **日历日程** | `feishu_calendar_calendar` | 日历管理 |
| | `feishu_calendar_event` | 日程创建/查询/修改/删除/回复 |
| | `feishu_calendar_event_attendee` | 参会人管理 |
| | `feishu_calendar_freebusy` | 批量查询用户忙闲状态 |
| **任务管理** | `feishu_task_task` | 任务创建/查询/修改 |
| | `feishu_task_tasklist` | 任务清单管理 |
| | `feishu_task_comment` | 任务评论管理 |
| | `feishu_task_subtask` | 子任务管理 |
| **多维表格** | `feishu_bitable_app` | 多维表格应用管理 |
| | `feishu_bitable_app_table` | 数据表管理 |
| | `feishu_bitable_app_table_field` | 字段（列）管理 |
| | `feishu_bitable_app_table_record` | 记录（行）管理 |
| | `feishu_bitable_app_table_view` | 视图管理 |
| **云文档** | `feishu_create_doc` | 创建飞书云文档 |
| | `feishu_fetch_doc` | 读取云文档内容 |
| | `feishu_update_doc` | 更新云文档内容 |
| **用户管理** | `feishu_get_user` | 获取用户信息 |
| | `feishu_search_user` | 搜索员工信息 |
| | `feishu_chat` | 搜索/查询群信息 |
| | `feishu_chat_members` | 获取群成员列表 |
| **授权管理** | `feishu_oauth` | 用户授权管理 |
| | `feishu_oauth_batch_auth` | 一键授权所有权限 |

### ✅ 已激活专属技能
| 技能名称 | 触发场景 |
|----------|----------|
| `feishu-bitable` | 创建/管理多维表格、记录/字段操作 |
| `feishu-calendar` | 日历/日程/会议管理、忙闲查询 |
| `feishu-channel-rules` | 飞书消息输出格式规范 |
| `feishu-create-doc` | 创建飞书云文档/知识库文档 |
| `feishu-fetch-doc` | 读取飞书云文档内容 |
| `feishu-im-read` | 获取聊天记录、搜索消息、下载附件 |
| `feishu-task` | 任务/待办/清单管理 |
| `feishu-update-doc` | 编辑/更新云文档内容 |

## 快速开始
### 1. 安装插件
插件已默认预安装在 `~/.openclaw/extensions/feishu-openclaw-plugin/` 目录，无需额外安装。

### 2. 配置应用
#### 步骤1：飞书开放平台创建应用
1. 打开 [飞书开放平台](https://open.feishu.cn/) 登录，创建「企业自建应用」
2. 复制应用的 `App ID` 和 `App Secret`
3. 权限管理中申请所需权限（推荐直接申请以下权限，或后续使用「一键授权」功能）：
   - `im:message` `im:chat` `im:resource`
   - `calendar:calendar` `calendar:event`
   - `task:task` `task:tasklist`
   - `bitable:app` `bitable:table` `bitable:record`
   - `drive:file` `wiki:space`

#### 步骤2：插件配置
1. 复制配置模板：
```bash
cp ~/.openclaw/config/feishu-openclaw-plugin/config.example.json ~/.openclaw/config/feishu-openclaw-plugin/config.json
```
2. 编辑配置文件 `~/.openclaw/config/feishu-openclaw-plugin/config.json`，填写：
```json
{
  "app_id": "cli_xxxxxxxxx", // 飞书自建应用App ID
  "app_secret": "xxxxxxxxx", // 飞书自建应用App Secret
  "encrypt_key": "", // 事件订阅加密密钥（可选）
  "verification_token": "", // 事件订阅验证令牌（可选）
  "api_host": "https://open.feishu.cn",
  "enable_skills": true,
  "auto_oauth": true
}
```

#### 步骤3：配置事件订阅（可选，用于接收飞书消息）
1. 飞书开放平台「事件订阅」页面，填写回调地址：
```
https://<你的OpenClaw网关地址>/extensions/feishu-openclaw-plugin/webhook
```
2. 开启需要接收的事件（如消息接收、日程变更等）

### 3. 重启网关生效
```bash
openclaw gateway restart
```

### 4. 一键授权
配置完成后，在与助手的对话中发送「授权所有权限」，即可一键完成所有飞书权限授权，无需逐个申请。

## 使用示例
### 🔹 发送消息
> "给张三发消息：下午3点开会"

### 🔹 创建日程
> "明天下午2点和李四开需求评审会，时长1小时"

### 🔹 创建多维表格
> "创建一个客户管理多维表格，包含客户名称、联系方式、跟进状态、跟进时间字段"

### 🔹 创建任务
> "创建任务：完成飞书插件文档，明天截止，负责人是我"

### 🔹 搜索消息
> "搜索上周群里提到的项目方案相关消息"

## 常见问题
### Q: 提示授权失败？
A: 运行 `撤销授权` 命令，重新发起授权流程即可。

### Q: 无法发送消息？
A: 检查应用是否已经发布，且已申请对应的消息发送权限。

### Q: 下载文件失败？
A: 检查是否已申请 `im:resource` 权限，且文件大小不超过100MB。

## 许可证
MIT
