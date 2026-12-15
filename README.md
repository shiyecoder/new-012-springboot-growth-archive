# 基于SpringBoot+Vue的幼儿园家园共育与成长档案系统

**项目编号** `NEW-012`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-012，基于SpringBoot+Vue的幼儿园家园共育与成长档案系统」。具体材料以回复为准。

## 项目简介

以幼儿为单位建立成长档案：每日记录饮食、睡眠、情绪与活动照片，家长可查看并互动；按五大领域记录发展观察，学期末自动汇总成成长报告。

幼儿园每天在群里发几十张照片，家长翻不完也不知道自家孩子今天吃了多少、睡了多久。学期末要交成长档案，老师只能凭记忆补写，家园沟通停留在「今天很乖」这种空话上。

#### 适用角色

- **家长**　查看每日动态、请假、查看成长报告、与老师沟通。
- **班级教师**　发布每日记录、填写观察、处理请假、生成报告。
- **园长**　查看各班数据、审核报告、管理教师与班级。

#### 核心功能

**每日动态**

- **批量记录**　一次为全班填共性内容，个别差异单独补。
- **照片上传**　按幼儿归档，自动打标签。
- **家长互动**　点赞与留言，教师可回复。

**成长档案**

- 把日常观察沉淀为可交付的成果。
- **观察记录**　按五大领域录入，支持快捷标签。
- **发展曲线**　按领域展示学期内变化。
- **报告生成**　自动汇总观察与照片，教师补充评语。

**园务管理**

- **班级管理**　班级、教师、幼儿的归属维护。
- **考勤统计**　出勤率、请假类型分布。
- **报告审核**　审核通过才可推送给家长。

#### 业务流程与规则

**核心业务流程**

教师每日填写幼儿的饮食、睡眠、情绪与活动照片。家长在小程序查看自家孩子动态并点赞或留言。教师按五大领域不定期记录发展观察（如语言、社交）。家长线上请假，教师确认后计入考勤。学期末系统汇总观察记录与照片，生成成长报告。园长审核后推送给家长，家长可下载留存。

**关键业务规则**

- **每日记录须在当天 20**　00 前提交，逾期标记。
- 成长报告经园长审核通过后才对家长可见。
- 照片仅本班家长与教师可见，跨班不可访问。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **幼儿档案**　相关记录包括姓名、性别、出生日期、班级、监护人、联系电话、过敏与忌口。
- **每日记录**　相关记录包括幼儿、日期、进食情况、午睡时长与质量、情绪、活动参与、照片 ID 列表。
- **发展观察**　相关记录包括幼儿、健康、语言、社会、科学、艺术、观察日期、观察记录、需支持、发展中、达标、突出、记录人。
- **请假单**　相关记录包括幼儿、病假、事假、开始、结束、原因、待确认、已同意、已拒绝。
- **成长报告**　相关记录包括幼儿、学期、综合评语、五大领域评级 JSON、精选照片、草稿、已发布。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用幼儿档案、每日记录、发展观察定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-012/10.jpg)

### 功能要点

- 每日动态

- 成长档案

- 园务管理

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-012」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
