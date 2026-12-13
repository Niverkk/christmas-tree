# christmas-tree · v17.6

一个零依赖、单文件的圣诞树动画页面：纯 `Canvas 2D` 绘制，不引用任何 CDN、字体或外部资源，双击 `index.html` 即可离线运行，也可以直接托管在 GitHub Pages。

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 页面本体，HTML + CSS + JS 全部内联，约 23 KB |
| `.nojekyll` | 告诉 GitHub Pages 跳过 Jekyll 处理，避免 `_` 开头的路径被忽略 |
| `README.md` | 本文件 |

## 效果与交互

- 由 7 条螺旋线、2100 个发光点构成的锥形树体，随视角做透视投影并按深度排序，形成体积感
- 树顶五角星带呼吸光晕，46 颗彩色灯球沿树面分布并独立闪烁
- 背景为深空渐变 + 虚化光斑（bokeh），地面有一圈暖色反光
- 鼠标移动可带动树体轻微倾斜；单点击点亮 / 熄灭彩灯，双击在指针处炸开光点；底部会持续飘雪

## 部署到 GitHub Pages（网页操作版）

1. 新建公开仓库，例如 `christmas-tree`
2. 把 `index.html`、`.nojekyll`、`README.md` 上传到仓库根目录（`main` 分支）
3. `Settings → Pages → Build and deployment`，`Source` 选 **Deploy from a branch**，分支 `main`、目录 `/ (root)`，保存
4. 等 1～2 分钟，访问 `https://<你的用户名>.github.io/christmas-tree/`

## 部署到 GitHub Pages（命令行版）

```bash
git init
git add .
git commit -m "christmas tree v17.6"
git branch -M main
git remote add origin git@github.com:<你的用户名>/christmas-tree.git
git push -u origin main
```

推送后在仓库 `Settings → Pages` 里选择 `main` 分支的 `/ (root)` 即可。

## 说明

免费账号的 GitHub Pages 需要仓库为公开（public），页面随之公开可访问；不想公开就别用 Pages，直接把 `index.html` 发给对方本地打开。

配色、转速、点密度都集中在 `index.html` 的 `<script>` 顶部：`GREENS` / `ORNAMENTS` 控制色板，`STRANDS` / `PER_STRAND` 控制树体密度。
