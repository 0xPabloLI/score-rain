# 积分雨 · Score Rain

一个单文件 HTML5 小游戏：接住落下来的积分，躲开红色的 bug。鼠标 / 触摸 / 方向键都能控制，手机竖屏直接玩。

在线试玩：https://0xpabloli.github.io/score-rain/ ｜ 国内镜像：https://score-rain.netlify.app/

## 玩法
- 蓝色积分 +10，金色积分 +50
- 红色 bug 扣一条命，三条命用完结束
- 青色时钟触发 4 秒慢动作
- 连续接住不失误会累积连击，每 5 连击倍率 +0.5，最高 ×5

## 实现
纯 Canvas 2D，无第三方依赖，单文件 `index.html`（约 400 行）。
DPR 自适应，60fps，最高分存 localStorage。

## 本地运行
直接用浏览器打开 `index.html`，或起个静态服务：

```bash
python3 -m http.server 8000
```

## TRAE 参与的部分
主体代码由我自己完成，以下三块功能由 TRAE（SOLO Agent / DeepSeek-V4.1-Flash，完全访问模式）在项目里直接修改 `index.html` 实现：

1. **暂停 / 继续**（commit `a69ec67`）：右上角按钮或按 P，暂停时半透明遮罩，恢复时重置时间基准并把暂停时长补回慢动作倒计时。
2. **最高分记录**（commit `a38201d`）：localStorage 存历史最高分，开始页与结算页展示，破纪录显示「新纪录」。
3. **分享成绩**（commit `a38201d`）：结算页按钮，优先 `navigator.share`，不支持时写剪贴板并提示「已复制成绩」。
