Welcome to the duobang wiki!
# Duobang

田径与体能闯关学习网站，像 Duolingo 一样一关一关完成；支持自定义训练菜单、PB 记录、金币与计划分享。

## 当前目标
- 先做好核心学习闭环：选项目 → 当前关卡 → 图文/外链视频 → 打勾/计时 → 完成解锁 → 金币/PB
- 手机、平板、桌面响应式一起做
- 完成里程碑后 `git push`，由 Netlify 自动部署

## 关键设计
- 开场：满屏橙色 `#FF6A00`，`duobang` 下方直接选语言
- 主题：白底黑字 / 黑底白字，按钮统一橙色
- 吉祥物：Sang Kancil（Kanci / 小K），主标志为极简木瓜
- 默认项目：体能、100m；可自行添加田径项目

## 开发规范
- 每完成一个小功能立即 commit + push
- 更新根目录 `HANDOFF.md`
- 中断恢复先读 `DUOBANG_SPEC.md` 和 `HANDOFF.md`

## 本地/测试
- 主文件：`index.html`
- 手机测试需通过 Netlify / GitHub Pages 的 HTTPS 网址
- 震动、传感器、摄像头功能需要 HTTPS 与用户授权

## 文档
- `DUOBANG_SPEC.md`：完整需求与里程碑
- `HANDOFF.md`：当前进度与交接
