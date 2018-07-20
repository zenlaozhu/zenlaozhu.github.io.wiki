---
title: gitlab gerrit jenkins对比  
data: 2018-07-20 17:40:00  
tags: gitlab gerrit jenkins  
---

## CodeReview 对比
gerrit: 配置自动测试流程Verified +1 之后多人code review +2
gitlab: 提交Merge请求时候指定一个assinee来执行code review  


|对比项| gitlab  | gerrit | 优胜 |
| --------: |:------------- |:-------------| -----:|
|流程| 流程弹性, 只能指定一人审核 | 流程强制, 未经过verified不能人工审核, 减少人力浪费, 可以多人审核通过后才算过审 | gerrit|
|配置| 配置简单 | 配置繁琐 | gitlab|
|操作提醒| 在merge时候发送邮件, 因为此时jenkins还在执行ci, 所以过早 | 按流程走, 很苏畅 |gerrit|
|界面| 界面优, 配色优, 使用时候舒服 | 上世纪界面 |gitlab|

## 结论
 - 选择**gitlab + jenkins**做code review
 - 这是看脸的世界, gerrit界面让人怀疑时代穿越
 - gitlab 在执行pipeline时候提前通知了assignee, 这点很不友好


 ## TODO
  - gitlab 配置runner ci, 最后发现配置test container 测试 server container 时候不知道怎么相互通信
  - jenkins如何对比上次测试的数据

 

