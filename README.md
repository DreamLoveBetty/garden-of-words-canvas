# 言叶之庭 · 纯 HTML5 Canvas 2D 流式分片矢量复刻

在线访问：<https://dreamlovebetty.github.io/garden-of-words-canvas/>

## 技术特点

- **纯 Canvas 2D 绘制**：零外部图片/字体/贴图、零 `putImageData` 像素回填，右栏画面完全由 `960×624` 自适应 `VC02/VK01` 矢量闭合路径、区域 `LinearGradient` 渐变、正交矩形 `fillRect` 快速路径、程序化雨滴/光晕/飘雪特效与 `fillText` 字幕实时绘制。
- **固定时间步同步对比**：左栏为原版参考视频（[ref.mp4](./ref.mp4)，`8.48 MB` HTTP Range 流式播放），右栏固定 `30fps` 步进与左侧严格对齐，下方实时展示当前帧调色板与 Canvas 2D 指令执行流终端。
- **按镜头流式分片（方案 B）**：全片 468 个矢量关键帧按 `S01–S12` 拆分为 13 个 `deflate-raw` 二进制分片（最大单文件 `16.01 MB`，`S01` 首屏仅 `3.04 MB`），兼容 GitHub Pages / Cloudflare Pages 等静态平台。
