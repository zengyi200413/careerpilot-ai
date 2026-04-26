# CareerPilot AI

CareerPilot AI 是一个面向求职场景的 AI 协同平台，支持岗位 JD 录入、简历文件上传、自动提取简历文本、匹配分析、项目经历改写、模拟面试题生成、人工审核与结果导出。

## 为什么这个项目适合投递

- 场景真实：围绕“看 JD、改简历、写项目、准备面试”这条真实求职链路设计
- AI Native：不是单纯聊天框，而是完整的工作流产品
- 结果可控：所有 AI 输出都支持人工审核、补充备注和导出
- 对个人求职有直接帮助：既能当作品展示，也能真的辅助投递

## 核心能力

- 岗位中心：录入目标岗位、公司、城市、岗位关键词和核心要求
- 简历录入：支持上传 PDF / DOC / DOCX / TXT，并保存候选人画像
- 自动解析：上传 PDF 后自动抽取简历正文，作为后续分析输入
- 匹配分析：生成匹配度、优势亮点、差距提醒、项目改写建议和模拟面试题
- 审核台：对 AI 输出做人工修订，保证结果可用、可控
- 导出记录：沉淀匹配报告、项目亮点稿和面试题包

## 技术栈

- Frontend: Vue 3 + Vite + Vue Router + Element Plus
- Backend: Node.js + Express
- Database: MySQL
- Upload / Parse: Multer + pdf-parse

## 项目结构

```text
careerpilot-ai/
|-- client/
|-- server/
|-- database.sql
`-- README.md
```

## 适合简历上的写法

独立设计并实现 CareerPilot AI 求职材料协同平台，围绕岗位 JD 解析、简历匹配分析、项目亮点重写与模拟面试题生成构建完整工作流，采用 Vue 3 + Node.js + MySQL 搭建前后端系统，并加入 PDF 简历自动解析、人工审核与导出机制，提升投递材料的针对性和可控性。

## 本地运行

1. 创建数据库并执行 [database.sql](E:\work\careerpilot-ai\database.sql)
2. 在 [server](E:\work\careerpilot-ai\server) 执行 `npm install && npm run start`
3. 在 [client](E:\work\careerpilot-ai\client) 执行 `npm install && npm run dev`
4. 访问 `http://127.0.0.1:5190/#/dashboard`
