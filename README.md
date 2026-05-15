# Fofu AR Place

用于展示 3DGS / Splat 模型的网页 AR 项目。

页面可以在浏览器中预览模型，在支持 WebXR 的 Android Chrome 中进入 XR 模式

## 技术栈

- HTML / CSS / JavaScript
- Three.js
- WebXR
- Spark JS
- animate.css

## 模型
替换模型:

```js
const splatURL = "apple.ply";
```

## 局域网调试

需要 HTTPS 环境，在局域网内调试，需要在Chrome视为安全来源：

打开：

```text
chrome://flags/#unsafely-treat-insecure-origin-as-secure
```

找到：

```text
Insecure origins treated as secure
```

设置为 `Enabled`，然后填url：

```text
http://192.168.1.23:8080
```

