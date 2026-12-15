# 高校勤工助学岗位与考勤管理系统

**项目编号** `021`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 021，高校勤工助学岗位与考勤管理系统」。具体材料以回复为准。

## 项目简介

系统面向高校学生资助部门，实现用工部门申报岗位、经费审批、学生申请、面试录用、排班考勤、工时复核、补贴核算和学期评价。系统只管理补贴台账，不直接向学生转账。

#### 适用角色

- **学生**　维护简历、申请岗位、查看排班、签到签退和核对工时。
- **用工部门老师**　申报岗位、筛选学生、排班、复核考勤和填写评价。
- **资助中心管理员**　审批岗位与录用、配置标准、复核补贴和统计。
- **财务审核员**　核对补贴批次、登记线下发放状态和退回异常。

#### 核心功能

- **学期与补贴标准**　管理学期、每小时标准、学生月度工时上限和特殊岗位系数。
- **岗位审批**　资助中心审核必要性、预算、安全风险和人数，通过后发布。
- **学生申请**　学生按时间、学院、岗位类型筛选，提交简历、申请理由和可用时段。
- **排班管理**　按周维护班次、地点、计划工时，后端校验学生课程/已有班次冲突的模拟时段。
- **考勤管理**　页面验证码模拟签到签退，记录迟到、早退、缺勤、请假和补卡。
- **补贴核算**　按工时、标准和系数生成批次，财务审核后登记已发放/失败。
- **学期评价**　用工老师从出勤、责任、技能和协作评分，学生提交岗位反馈。

关联区域展示勤工助学岗位与岗位申请与考勤的上下游关系。点击关联编号在新页签或抽屉打开详情。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统在资格符合的前提下，综合困难认定等级、课程冲突、技能匹配、已获工时和历史履约情况给出录用参考分，所有得分项对审核老师可见。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **录用审核台**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **排班考勤页**　单独呈现“兼顾困难度与能力的公平匹配”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **岗位**　草稿→待审核→招聘中→已满额→已结束。
- **申请**　待筛选→待面试→已录用/已驳回，学生可在录用前撤回。
- 学生月有效工时不得超过上限，超出部分需资助中心特别审批。

- **主流程**　岗位发布→学生申请→资格审核→录用→排班考勤→薪酬核算。

#### 系统设计

**技术与基础要求**

学生证明、岗位附件和异常考勤证据使用上传组件。学生端适配手机，工时和补贴金额由后端统一计算。

#### 可演示的业务场景

**统计、数据表与验收**

统计岗位类型、用工部门、申请/录用率、学生工时、考勤异常、补贴金额和满意度。验收覆盖岗位预算、录用人数、排班冲突、补卡、工时申诉、补贴核算、发放失败和角色权限。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/021/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 021」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
