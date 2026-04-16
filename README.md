# 玄幻光影调整分析工具 (God Rays & Tyndall Effect Analyzer)

一款纯前端实现的轻量级 AI 绘图光影调整、丁达尔效应覆盖，以及「神级爆款图光源雷达拆解」的 Web 端工具。

## 🌟 核心功能

1. **光影雷达分析 (Light Radar Scanner)**
   - 拖入任何一张你觉得光影绝美的参考图。
   - 工具会通过极速 Downsampling 算法，追踪全图最高能量像素核。
   - 自动在左上角生成正交俯视雷达，直接“解密”大神图片的主光源入射角度与绝对坐标。

2. **多层矩阵丁达尔光效 (Volumetric God Rays)**
   - 找到大神的坐标后，直接在你的原图上复制同等入射角的梯形降维散射光束。
   - 支持动态调节：光束强度、宽度、条数和偏转角度（X/Y轴偏移）。
   - 采用纯 `globalCompositeOperation: 'screen'` (滤色) 物理级光学融合。

3. **减淡画笔 (Dodge Brush Enhancer)**
   - 纯原生像素加法运算（基于 `Float32Array` 无损色彩保留）。
   - 不改变原图色相结构的情况下，瞬间暴力提亮暗部、点燃角色侧脸或剑光。

## 🚀 部署与使用

### 🌐 在线直达体验 (Live Demo)
👉 **立即体验：[https://efabc5a0.main-8o1.pages.dev](https://efabc5a0.main-8o1.pages.dev)**

### 方式一：直接运行 (本地零门槛)
本项目为纯粹的静态单页面应用，不需要复杂的服务端环境：
1. 直接使用浏览器打开 `index.html` 即可。

### 方式二：Cloudflare Pages 部署 (在线发布)
1. 安装 Wrangler CLI：`npm install -g wrangler`
2. 登录账号：`wrangler login`
3. 部署本项目目录：`wrangler pages deploy ./`

## 🛠 技术栈
- 纯 HTML5 + CSS3 + 纯 Vanilla JavaScript
- 核心算法主要基于原生 **Canvas API** (用于绘制渐变光束、高斯迷雾模糊与像素矩阵分析)。
- *无任何第三方臃肿库以供最快速的加载。*

## 📝 许可协议 / License
本项目采用 [MIT License] 进行开源。您可以自由下载、修改并用于自己的 AI 创作流中。但如果您觉得它拯救了您的废片或者帮助了您的漫剧工作流，欢迎在社区中提及本工具。
