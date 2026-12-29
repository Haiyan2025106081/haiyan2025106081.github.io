# 交接说明（Handoff）

## 当前状态
- 线上：https://haiyan2025106081.github.io/assignment5/ （main 分支自动部署）
- 最终交付包：桌面 assignment5-final/（25 文件 = index.html + 12 PDF + 11 图 + 字体）
- 最新提交：41c2c82（灯箱点击修复）+ 本次文档补充

## 已知问题与修复记录
1. ~~灯箱全屏透明层挡点击~~ → 已修（pointer-events:none + [hidden] 保险）
2. ~~面板默认空~~ → 已修（1.4s 自动展开 No.01）
3. ~~中文文件名线上 404~~ → 已修（英文短名）

## 接手须知
- 底图 hero-main.png 只读，重绘需走 prompt 重新生成流程
- 花位坐标在 index.html 内 .flower 的 style="--cx:..%;--cy:..%"，与底图花的位置一一对应
- 动效总开关：?static 参数 / prefers-reduced-motion
- 推送环境注意：本机 SteamTools 代理会 MITM TLS，git push 需 `-c http.sslBackend=openssl -c http.sslCAInfo=<SteamTools CA pem>`
- 验收命令：curl -s -o /dev/null -w "%{http_code}" https://haiyan2025106081.github.io/assignment5/docs/professional/hongxing.pdf

## 后续可做（非必须）
- index01/02/03.html 二级页面（老师结构示例，当前以面板切换等价实现）
- hero-loop.mp4 底图微动效（HTML 内已预留 video 方案注释）
