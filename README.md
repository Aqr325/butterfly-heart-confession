# 蝴蝶爱心 · 跨年表白动画

一个纯前端（Canvas 2D，零依赖）程序化渲染的 **3D 蝴蝶爱心演出**，以及配套的跨年表白页。全程无需任何图片/视频素材——星轨、水面倒影、水晶质感、冰晶蝴蝶、光丝珠串、光帘尘埃均由代码逐帧绘制。

## 文件说明

| 文件 | 大小 | 说明 |
|---|---|---|
| `3D蝴蝶爱心.html` | 72KB | **主交付**。纯代码版 3D 蝴蝶爱心，含心跳脉动、开场双股蝶流、水晶棱面、冰晶蝴蝶、底部放射光丝+发光珠串、光帘与纵深尘埃、水面波纹倒影。带交互：点击推涟漪+光丝脉冲+心形弹跳、长按扭转星轨。`?t=10` 可定格某一帧；`CONFIG.text` 可改文案。 |
| `3D蝴蝶爱心-1比1.html` | 11MB | 像素级 1:1 复刻版。原片重编码后 base64 内联成单文件，与原视频逐帧 PSNR 38–40dB。`?t=3/10/20` 定格。 |
| `跨年告白.html` | 32KB | 跨年 23:50 表白页：星空 + 倒计时 + 漂浮信封，到点解锁告白卡（含趣味交互：偷看调侃、拒绝按钮会跑）。到点时调用 `window.Heart1to1.replay()` 播放爱心。 |
| `粒子爱心.html` | 12KB | 早期 2D 光流版（探索阶段的中间产物，非最终形态，保留参考）。 |

## 在线预览（GitHub Pages）

- 导航入口：https://aqr325.github.io/butterfly-heart-confession/
- 主交付（纯代码版）：https://aqr325.github.io/butterfly-heart-confession/3d-butterfly-heart.html
- 像素级 1:1 版：https://aqr325.github.io/butterfly-heart-confession/3d-butterfly-heart-1to1.html
- 跨年表白页：https://aqr325.github.io/butterfly-heart-confession/year-end-confession.html

## 使用方法

- 直接双击任意 `.html` 在浏览器打开即可（零依赖、无网络请求）。
- 主交付支持交互：
  - **点击心形** → 推开空间涟漪（扩散至全屏）+ 光丝能量脉冲 + 心形弹跳
  - **长按（≥0.26s）** → 星轨横向透视扭转，松手回弹
- 定格调试：`3D蝴蝶爱心.html?t=10`（t 为秒）。

## 技术要点

- 心形参数方程 `x=16sin³t, y=-(13cos t−5cos2t−2cos3t−cos4t)`
- 3D 椭圆星轨用 RX/RY/tilt/roll 参数化，前后半环按 z 分片遮挡 + 顶部空间渐隐
- 心跳双峰 lub-dub（约 1.06s 周期），心体/轮廓/蝶群同步缩放
- 弧长重参数化 `outlineAt(s)`（720 点累计弧长表 + 二分反查）消除凹口聚集
- 确定性伪随机 `prand(n)` 保证光斑位置固定、独立闪烁
- 水面倒影：58 片错位切片 + 430 条横向碎波 + 130 条贴水线碎光带

## License

MIT
