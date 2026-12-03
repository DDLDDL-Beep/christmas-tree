# a cong zhizuo · 圣诞树 + 礼物盒

一颗由 5 万个粒子组成的旋转圣诞树，树下有 6 个礼物盒，点开每个盒子会弹出一张照片。

纯静态页面，无依赖、无构建步骤：`index.html` 直接用浏览器打开即可。

## 目录

```
index.html        页面本体（HTML + CSS + JS 全在里面）
photos/1-6.svg    礼物盒里的照片（占位图）
.nojekyll         让 GitHub Pages 原样发布（不走 Jekyll）
```

## 换照片

打开 `index.html`，找到 `GIFT_PHOTOS` 这一段：

```js
const GIFT_PHOTOS = [
  { src: "photos/1.svg", title: "Merry Christmas", note: "12 · 24" },
  // ...
];
```

把 `src` 改成你自己的图片（放到 `photos/` 里，jpg / png 都行），`title` 和 `note`
是照片下方的手写标题和日期。图片加载失败时会自动换成渐变占位图。

## 部署到 GitHub Pages

1. 新建一个仓库（public）。
2. 把本文件夹里的所有文件上传到仓库根目录（`index.html` 必须在根目录）。
3. 仓库 **Settings → Pages** → Source 选 **Deploy from a branch** → 分支 `main`、目录 `/ (root)` → Save。
4. 等 1 分钟左右，访问 `https://<你的用户名>.github.io/<仓库名>/`。
