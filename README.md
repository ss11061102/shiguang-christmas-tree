# 圣诞快乐 · 手势粒子树

一棵可以隔空手势互动的 3D 粒子圣诞树，纯静态网页，部署在 GitHub Pages 上即可访问。

访问地址：https://iris-change.github.io/shiguang-christmas-tree/

## 功能

- 4800 颗星芒粒子构成圣诞树，可切换圣诞树 / 星光云 / 圣诞花环 / 爱心四种形态
- 摄像头手势：右手 1/2/3/4 指切换形态，左手捏合翻看照片球，双掌拉开或合十展开、收回
- 不开摄像头也能用鼠标拖动旋转、滚轮缩放、点击照片球查看
- 支持 21 颗以内的照片球，照片在浏览器本地读取，不上传服务器

## 目录结构

```
index.html            页面入口（已适配 GitHub Pages 子路径）
christmas.css         样式
app.bundle.js         主程序
hand-worker.bundle.js 手势识别 Worker
custom-config.json    标题、主题、照片等配置
vendor/               three.js 与 MediaPipe 依赖
public/models/        手势识别模型
```

## 改标题和主题

编辑 `custom-config.json`：

```json
{
  "headline": "送给幂幂的圣诞礼物",
  "theme": "ice",
  "lighting": { "photoCount": 7 },
  "photos": []
}
```

- `theme` 可选 `classic`、`ice`、`rose`、`champagne`
- `photos` 里每一项是 `{ "src": "photos/xxx.jpg", "title": "照片标题" }`，把图片放进 `photos/` 目录即可

注意：`src` 请使用**相对路径**（`photos/xxx.jpg`），不要以 `/` 开头，否则在项目页路径下会 404。

## 本地预览

```bash
python -m http.server 8000
# 然后打开 http://127.0.0.1:8000/
```

摄像头只在 HTTPS 或 localhost 下可用，直接双击 `index.html` 无法开启手势。

## 隐私说明

- 照片仅在本机浏览器解码展示，不上传任何服务器
- 摄像头画面在本地 WebAssembly 中处理，不录制、不外发
- 页面不采集 Cookie、设备指纹，仅在 localStorage 保存光效偏好

## 说明

页面代码为原项目打包产物，视觉与文案已按个人需求做过调整。
