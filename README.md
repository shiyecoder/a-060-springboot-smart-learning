# 基于SpringBoot+Vue的人工智能通识课在线学习平台

**项目编号** `A-060`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-060，基于SpringBoot+Vue的人工智能通识课在线学习平台」。具体材料以回复为准。

## 项目简介

本项目是一个基于 SpringBoot + Vue 技术栈、融合 AIGC 能力的《人工智能通识课》在线学习平台。平台面向三类角色：学生（用户端）、教师（教师端）、管理员（管理端），提供课程学习、在线测试、智能推荐、AI 学情分析、在线答疑等核心功能。

后端由 QuestionController、WrongQuestionController 承载，对应前端页面 1 个。

#### 适用角色

- **学生（用户）**　平台的主要使用者，进行课程学习、在线测试、论坛交流等。
- **教师**　负责课程内容管理、发布测试、成绩管理、在线答疑等。
- **管理员**　负责平台整体运营管理，包括用户管理、数据统计等。

#### 核心功能

用户可通过注册账号并登录系统。

**课程学习**

浏览课程列表，查看课程详细信息。基于用户行为进行智能课程推荐（AIGC 相关）。

方便用户回顾和巩固薄弱知识点。

其他用户可以对帖子进行评论。

**AI 分析**

基于 AI 分析用户学习数据。提供个性化学习建议（AIGC 相关）。

**测试管理**

支持自动组卷（系统根据规则自动生成试卷）。支持手动组卷（教师手动选题组卷）。

**成绩管理**

客观题自动判分（系统自动批改客观题）。查看和管理所有学生的成绩。

管理员通过账号密码登录后台管理系统。

查看和修改管理员个人信息。

管理平台学生用户（查看、启用、禁用等）。

管理平台教师账号（查看、审核、启用、禁用等）。

管理平台所有课程（审核、上下架等）。

管理课程评论（查看、删除违规评论等）。

管理学习论坛帖子和评论（查看、删除违规内容等）。

以 ECharts 图表进行可视化展示。

- **状态驱动**　11 个字段使用枚举值表达业务状态（如 user.gender、user.status、teacher.status），状态流转在服务层集中处理，前端只做展示。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　课程标题 / 封面图片 / 课程简介 / 课程详情 / 分类ID / 教师ID / 难度等级：初级/中级/高级 / 课程价格。

- **展示列**　公告标题 / 公告内容 / 管理员ID / 状态 0隐藏 1显示 / 创建时间 / 更新时间。

- **展示列**　用户名 / 密码 / 昵称 / 头像 / 邮箱 / 手机号 / 性别 0未知 1男 2女 / 状态 0禁用 1启用。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 user、teacher、admin）建立索引，23 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

- **其他**　弹幕系统、文件上传下载。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-060/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 功能要点

- 用户端（学生端）

- 教师端

- 管理端（管理员端）

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-060」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
