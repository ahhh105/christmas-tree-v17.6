# Christmas Tree v17.6 🎄

一棵可以“转”的粒子圣诞树。纯 Canvas 2D 手写，没有任何依赖、没有任何构建步骤，一个 `index.html` 打开就能看。

**在线预览**：https://ahhh105.github.io/christmas-tree-v17.6/

![预览](preview.png)

## 效果

- 约 4000 个粒子按圆锥螺旋分布，构成有体积感的树身
- 三道螺旋灯串 + 随机彩灯 + 藏在树叶里的暖色碎光，各自独立呼吸闪烁
- 树顶五角星带柔光与旋转光芒
- 背景星空、飘雪、树底光晕与薄雾
- 鼠标拖动旋转、滚轮缩放，手机双指缩放，松手后自动缓慢自转
- 适配 Retina 屏，按屏幕尺寸自动调整构图

## 本地打开

```bash
git clone <this repo>
cd christmas-tree-v17.6
open index.html      # macOS
# 或直接双击 index.html
```

## 部署到 GitHub Pages

1. 仓库 **Settings → Pages**
2. Source 选 `Deploy from a branch`，Branch 选 `main` / `root`
3. 等 1 分钟左右，访问 `https://<username>.github.io/<repo>/`

## 自定义

在 `index.html` 的 `<script>` 里改这几个常量即可：

| 常量 | 作用 |
| --- | --- |
| `N_LEAF` | 树叶粒子数量（越大越浓密，也越吃性能） |
| `N_LAMP` | 彩灯数量 |
| `BASE_R` / `TREE_TOP` | 树的胖瘦与高度 |
| `LEAF_COLORS` | 树叶色阶（由暗到亮） |
| `LAMP_COLORS` | 彩灯颜色 |

底部文案直接改 HTML 里的 `.caption` 部分。

## License

MIT
