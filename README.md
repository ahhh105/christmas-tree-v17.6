# Christmas Tree v18.0 🎄

一棵可以“转”、可以“用手势放大”、还能挂照片的粒子圣诞树。纯 Canvas 2D 手写，照片全部内嵌，**只有一个 `index.html`**（约 400 KB），拷走就能用。

**在线预览**：https://ahhh105.github.io/christmas-tree-v17.6/

![预览](preview.png)

## 有什么

- 约 4000 个粒子按圆锥螺旋分布，构成有体积感的树身；三道螺旋灯串、随机彩灯、树叶间的暖色碎光各自呼吸闪烁
- 树顶五角星带柔光与旋转光芒，背景星空、飘雪、树底光晕与薄雾
- **树上挂照片**：相册里的照片会以圆形相框挂在树上，随树一起旋转
- **相册**：点「相册」看全部照片，点任意一张看大图
- **加照片**：点「加照片」或直接把图片拖进页面，会同时进相册并挂到树上（最多同时挂 10 张）
- **手势控制**（需要摄像头）

## 手势怎么用

点底部「手势控制」，允许摄像头，然后把手举到镜头前：

| 手势 | 效果 |
| --- | --- |
| 拇指和食指捏合 / 松开 | 缩小 / 放大圣诞树 |
| 双手同时入镜，拉开 / 靠近 | 放大 / 缩小（更稳） |
| 张开五指 | 打开或关闭相册 |
| 握拳 | 视角复位 |

右下角有摄像头预览和实时反馈，看到骨骼线就说明识别正常。
画面只在本地浏览器里处理，**不会上传到任何服务器**。

## 本地打开

```bash
git clone https://github.com/ahhh105/christmas-tree-v17.6.git
cd christmas-tree-v17.6
python3 -m http.server 8000     # 摄像头需要 https 或 localhost
# 浏览器打开 http://localhost:8000
```

> 直接双击 `index.html`（`file://`）时，浏览器一般不允许调用摄像头，手势功能会不可用，鼠标操作不受影响。

## 部署到 GitHub Pages

仓库 **Settings → Pages**，Source 选 `Deploy from a branch`，Branch 选 `main` / `root`，等一分钟即可。

## 自定义

`index.html` 的 `<script>` 里：

| 常量 | 作用 |
| --- | --- |
| `N_LEAF` | 树叶粒子数量（越大越浓密，也更吃性能） |
| `N_LAMP` / `N_GARLAND` | 彩灯 / 灯串数量 |
| `BASE_R` / `TREE_TOP` | 树的胖瘦与高度 |
| `LEAF_COLORS` / `LAMP_COLORS` | 树叶色阶 / 彩灯颜色 |
| `photos` | 相册初始照片（已内嵌为 data URI，换图可直接替换 `src`） |
| `MAX_ORNAMENTS` | 树上最多挂几张照片 |

底部文案改 HTML 里的 `.caption`；手势灵敏度可调 `analyzeHand` 里的阈值和 `0.86 / pinch` 那行映射。

## 依赖

- 手势识别用 [MediaPipe Hands](https://github.com/google-ai-edge/mediapipe)（Apache-2.0），从 jsDelivr 按需加载，首次开启需要下载约 10 MB 模型；不开启手势就完全不加载。
- 其余全部手写，无第三方运行时。

## License

MIT
