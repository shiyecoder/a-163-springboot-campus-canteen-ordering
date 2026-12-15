# 基于SpringBoot+Vue的校园食堂点餐系统设计与实现

**项目编号** `A-163`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-163，基于SpringBoot+Vue的校园食堂点餐系统设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个基于Spring Boot + Vue3的校园食堂点餐系统，采用前后端分离架构。系统面向三类用户：学生、食堂商户和管理员，实现菜品展示、在线点餐、订单管理、评价反馈等核心功能。

为管理员提供订单、用户、Canteen、购物车、分类、菜品等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 核心功能

**公共模块**

- **登录功能**　三种角色统一登录入口，根据角色自动跳转对应界面。
- **注册功能**　学生自主注册，商户由管理员分配。
- **个人信息管理**　修改头像（图片上传）、修改密码、编辑个人资料。

**学生端功能模块**

- **食堂浏览**　查看所有食堂列表，含食堂图片、名称、位置、营业时间。
- **菜品浏览**　按食堂/窗口/分类筛选菜品，支持搜索、查看详情（图片、价格、描述、评分）。
- **在线点餐**　选择菜品加入购物车，提交订单，备注信息。
- **订单管理**　查看全部/待处理/已完成/已取消订单，支持取消订单。
- **评价功能**　对已完成订单进行文字评价和星级评分（1-5星）。
- **通知公告**　接收食堂发布的最新通知和公告。
- **个人中心**　个人信息编辑、头像上传、密码修改。

**食堂商户端功能模块**

- **菜品管理**　菜品的增删改查，上传菜品图片，设置上下架状态。
- **分类管理**　管理自己的菜品分类。
- **订单管理**　查看所有订单并按状态筛选，接单/完成/拒绝操作。
- **销售统计**　查看订单量、销售额统计数据。
- **评价查看**　查看学生对本店菜品的评价。
- **商户信息**　编辑商户信息、店铺图片上传。

**管理员端功能模块**

- **用户管理**　学生用户列表/查询/禁用启用。
- **商户管理**　商户账号创建/编辑/禁用，分配所属食堂。
- **食堂管理**　食堂信息增删改查，食堂图片管理。
- **窗口管理**　食堂窗口信息维护。
- **菜品分类管理**　全局菜品分类维护。
- **菜品管理**　查看所有菜品，审核管理。
- **订单管理**　查看所有订单，监控异常订单。
- **评价管理**　查看所有评价，处理投诉。
- **公告管理**　发布/编辑/删除系统公告。

所有列表接口支持分页查询。

**UI要求**

- **配色方案**　深蓝(#1B2A4A) + 白(#FFFFFF) + 浅灰(#F5F7FA) + 强调色(#2D8CF0)。
- 登录注册页面精心设计，不要看起来像AI生成。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　订单编号 / 取餐码 / 下单用户ID / 食堂ID / 商户ID / 订单总金额 / 状态: 0待接单 1已接单 2制作中 3待取餐 4已完成 5已取消 / 备注。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![订单状态流转图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-163/10.jpg)

图片来自项目原始截图、项目文档中的界面图。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
