# webview-video-fullscreen

> Mini Program web-view video fullscreen API compatibility test demo.

在线预览：https://aric-material.github.io/webview-video-fullscreen/

将本页部署到小程序业务域名后，分别在 iOS 与 Android 真机的 `web-view` 中打开，逐项点击全屏 API 按钮并复制日志，用于定位视频全屏兼容问题。

## 测试内容

| 模块 | 说明 |
| --- | --- |
| 1. 环境识别 | UA、`miniProgram`、`__wxjs_environment`、`wx.miniProgram`、标准与 webkit 全屏能力、视口与屏幕尺寸 |
| 2. 视频播放器 | 播放/暂停、切换 `controls`、切换 `playsinline`、换源（腾讯云示例 / MDN flower.mp4）、CSS 伪全屏 |
| 3. 全屏 API | 容器 `requestFullscreen`、video `requestFullscreen`、容器 `webkitRequestFullscreen`、video `webkitEnterFullscreen`、优先级链式调用、退出全屏 |
| 4. 跳转原生页 | 通过 `wx.miniProgram.navigateTo` 跳转原生 video 页，附带 `src` 与 `t` 参数 |
| 5. 实时日志 | 记录调用结果、Promise 状态、异常、全屏与播放事件，支持一键复制 |

所有全屏调用均在真实点击的同步调用栈内触发（无 `setTimeout` / `Promise` 前置），满足 iOS 对全屏调用时序的要求。

## 本地运行

```bash
npm run build   # src -> dist
npx serve dist  # 或任意静态服务器；小程序 web-view 需 HTTPS 业务域名
```
