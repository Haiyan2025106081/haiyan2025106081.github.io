# 技能清单（Skills）— 本项目实际用到的能力

## 交互开发
- 原生 JS 状态切换（setSection 单函数管理三入口等价联动）
- CSS 层叠上下文与 pointer-events 命中管理（灯箱 bug 定位与修复）
- CSS 变量驱动布局（--cx/--cy 花位标注）+ clamp() 响应式排版
- mask-image 羽化面板边缘、mix-blend-mode:screen 流光叠层

## 动效实现
- Canvas 2D：区域光场、光蝶（极焦双翼）、点击晕染粒子
- 背景位移动画：树干/发丝/长河多层视差流动
- 动效降级：prefers-reduced-motion + ?static 静态模式

## AI 工作流
- AI 文生图：底图多轮迭代 prompt（主体比例、色调统一、构图减法）
- Agent 驱动开发：WorkBuddy 承担方案、编码、调试、验收全流程
- 自动化测试：playwright 模拟真实点击做交互验收（elementFromPoint 命中测试）

## 工程与部署
- Git / GitHub Pages 子目录部署、远程树与提交号校验
- curl 全量 200 验收；TLS 故障（本地代理 MITM）证书级排查
- 资产管理：中文文件名 → 英文短名的 URL 稳定性处理
