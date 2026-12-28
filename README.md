# 蝴蝶爱心 · 跨年表白动画

一个纯前端（Canvas 2D，零依赖）程序化渲染的 **3D 蝴蝶爱心演出**，以及配套的跨年表白页。全程无需任何图片/视频素材——星轨、水面倒影、水晶质感、冰晶蝴蝶、光丝珠串、光帘尘埃均由代码逐帧绘制，带完整点击/长按交互。

## 在线预览（GitHub Pages）

仓库根路径即主交付动画，打开即可播放：

- **主交付（纯代码版）**：<https://aqr325.github.io/butterfly-heart-confession/>
- **表白页（reactbits.dev 组件组合）**：<https://aqr325.github.io/butterfly-heart-confession/year-end-confession.html>
- **跨年告白网页（全新 · 倒计时+告白同屏）**：<https://aqr325.github.io/butterfly-heart-confession/new-year-confession.html>
- **粒子爱心（早期版）**：<https://aqr325.github.io/butterfly-heart-confession/particle-heart.html>

> 部署：GitHub Pages 从 `main` 分支 `/docs` 目录发布。`docs/index.html` 即主交付动画本体（根路径直达），另有英文名副本与其余两个作品页。

## 文件说明

| 本地文件 | 线上路径（`docs/`） | 大小 | 说明 |
|---|---|---|---|
| `3D蝴蝶爱心.html` | `index.html`（根路径直达） | 72KB | **主交付**。纯代码版 3D 蝴蝶爱心：心跳脉动、开场双股蝶流、水晶棱面、冰晶蝴蝶、底部放射光丝+发光珠串、光帘与纵深尘埃、水面波纹倒影。带交互：点击推涟漪+光丝脉冲+心形弹跳、长按扭转星轨。`?t=10` 可定格某一帧；`CONFIG.text` 可改文案。 |
| `告白页-ReactBits.html` | `year-end-confession.html` | 30KB | **表白页**（reactbits.dev 组件组合版）：Soft Aurora 极光背景 + 星尘粒子 + 粒子文字「我爱你」（粉紫渐变）+ 脉动心形 + 数字滚动 + 闪光文字，共 8 个组件；点击心形溶解转场进入 3D 蝴蝶爱心动画，`?autoenter=1` 可直达动画。移动光标扰动粒子、点击迸发火花。 |
| `跨年告白网页.html` | `new-year-confession.html` | 216KB | **跨年告白网页（黑金烫金信封五幕剧）**：①封好的**黑金烫金信封**（黑底+烫金外框角饰+「FOR YOU」烫金徽记+金色火漆心形+金箔光尘）→ 轻点火漆拆封 → ②**拾光**（三张烫金回忆卡：初见/并肩/心动）→ ③信笺展开（跨年倒计时到 12/31 23:50 + 心跳心形 + 粒子文字「我爱你」+ 告白文案「你愿不愿意，做我的 2027？」+ 回答按钮）→ ④回应（我愿意→满屏烟花庆祝 / 让我再想想）→ ⑤**2027 约定卡**（三条烫金约定 + 可输入并「刻上去」专属心愿 + 重放烟火；可返回作答或重新拆开）。完整设计打磨：统一金色动效令牌、字级层级、小字对比、光学居中、键盘焦点环、减少动态效果适配、移动端触控热区与单行日期。reactbits 组件组合，防卡顿（sprite 预渲染/色表查表/点击火花事件驱动）+ 防黑屏（渐变底+载入占位+错误捕获条+noscript），实测 60fps。 |
| `粒子爱心.html` | `particle-heart.html` | 12KB | 早期 2D 光流版（探索阶段的中间产物，非最终形态，保留参考）。 |

> 本地 `docs/` 目录为 Pages 发布副本；根目录同名文件为本地开发源。改动源文件后同步到 `docs/` 再推送即可更新线上。

## 交互（主交付）

- **点击心形** → 推开空间涟漪（扩散至全屏）+ 光丝能量脉冲 + 心形弹跳
- **长按（≥0.26s）** → 星轨横向透视扭转，松手回弹
- 定格调试：`3D蝴蝶爱心.html?t=10`（t 为秒）；`CONFIG.text` 可换文案

## 技术要点

- 心形参数方程 `x=16sin³t, y=-(13cos t−5cos2t−2cos3t−cos4t)`
- 3D 椭圆星轨用 RX/RY/tilt/roll 参数化，前后半环按 z 分片遮挡 + 顶部空间渐隐
- 心跳双峰 lub-dub（约 1.06s 周期），心体/轮廓/蝶群同步缩放
- 弧长重参数化 `outlineAt(s)`（720 点累计弧长表 + 二分反查）消除凹口聚集
- 确定性伪随机 `prand(n)` 保证光斑位置固定、独立闪烁
- 水面倒影：58 片错位切片 + 430 条横向碎波 + 130 条贴水线碎光带
- 两环星轨粒子级循序出场（粒子逐个点亮 + 轨迹弧连续生长，无跳变）

## 更新发布

```bash
# 改动源文件后，同步到发布目录并推送（Pages 约 1 分钟内自动重建）
cp "3D蝴蝶爱心.html" docs/index.html
cp "跨年告白网页.html" docs/new-year-confession.html
git add -A && git commit -m "update: ..." && git push origin main
```

## License

MIT
