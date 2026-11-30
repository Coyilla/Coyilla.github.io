---
share: true
title: Deepagents-in-action task4笔记
date: 2026-11-30T18:20:19+08:00
draft: false
category: tech
tags:
  - DeepAgents
  - 学习笔记
slug: 2026_11_deepagents_in_action_task4
---
# 课程资源
**课程链接：**
https://datawhalechina.github.io/deepagents-in-action/chapters/ch04-task-planning/
这章的主要内容是任务规划与分解，让agent插接复杂任务。
**b站视频：**
https://www.bilibili.com/video/BV1mkdwBoEDf/?vd_source=d56107846eb42ec63f2c0661c9818246
**配套实验：**
https://github.com/datawhalechina/deepagents-in-action/blob/main/notebooks/ch04/01-task-planning.ipynb

# 课程笔记
如何启用任务规划
在create_deep_agent时，在middleware传入中间件```TodoListMiddleware()```。`TodoListMiddleware` 会同时注入 `write_todos` 工具、`todos` 状态和规划提示词。

`write_todos` 工具：创建和管理任务清单。

任务的数据结构：
```
{
    "content": "搜索 LangGraph 官方文档，整理核心架构和 API 设计",  # 任务内容
    "status": "pending"  # 状态
}
```
三种状态: pending，in_progress，completed

LangChain 中间件![file-20261126185454249.png](../../../assets/file-20261126185454249.png)
# 代码实战：让 Agent 规划并执行研究任务
本地代码：
https://github.com/Coyilla/deepagents-in-action-course/blob/master/ep04_todolist.ipynb
代码执行结果：
![file-20261126194118946.png](../../../assets/file-20261126194118946.png)
smith上的(内容很多，就不一一截图了)
![file-20261126195151288.png](../../../assets/file-20261126195151288.png)

# 课程实验
课程实验部分教程：
https://github.com/datawhalechina/deepagents-in-action/blob/main/notebooks/ch04/01-task-planning.ipynb
这部分就要跟着完整的实验教程来了，在ubuntu中下载课程代码：
```
git clone https://github.com/datawhalechina/deepagents-in-action.git
```
所有的notebook部分在deepagents-in-action/notebooks下，本次实验时进行ch04的实验。
要先根据notebooks/README.md来配置环境。

记得配置好内核：notebooks/.venv/bin/python
记得配置好.env，可以参考.env.example来配置

## 1.先准备规划能力
这部分代码核心目的是验证：给 Agent 挂载 `TodoListMiddleware`（待办清单中间件）后，是否成功为其注入了“任务规划”所需的底层工具和状态存储结构。
（1）构建对照组 plain_agent（未启用规划）
（2）构建实验组 planning_agent（启用规划）
（3）函数has_todo_support的作用是:
检查工具注册表里有没有注册名为 `"write_todos"` 的工具；查看 Agent 最终输出的状态 Schema（数据结构定义）里，有没有声明 `"todos"` 这个字段。

## 2.一个完整任务
这个实验是这样的：
让 AI 去调研三个框架（Deep Agents、Claude Agent SDK、Codex SDK），写一份比较报告。
然后加个变化：先只让它比两项，等它交完初稿，你再加一项新要求。看它会不会发现"我原来那份不够了"，然后补查、改清单、重新交。

而这一节就是把题目和规则摆好：
- 三个框架、三个维度的资料（离线时用预置的假数据）
- 三个工具：搜索、交报告、检查报告
- 两轮的要求（第一轮两项，第二轮加第三项）

## 3.第一轮
AI 列清单、搜索、交初稿。
AI 先写个任务清单（比如"查 Deep Agents 的定位"……"提交初稿"），然后搜三个框架，交一份只含两项的报告。
![file-20261130172214364.png](../../../assets/file-20261130172214364.png)
## 4.第二轮
加要求，AI 发现缺项、补查、重交。
这里把规则从"两项"改成"三项"。然后 AI：
1. 先调 `review_report` 检查旧稿 → 发现"缺 integration"
2. 改清单（把旧的标完成，加三个"补查接入方式"的新项）
3. 重新搜索
4. 交三维修订版
![file-20261130172242817.png](../../../assets/file-20261130172242817.png)

## smith上
![file-20261130180855450.png](../../../assets/file-20261130180855450.png)