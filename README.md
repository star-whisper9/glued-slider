<a href="https://github.com/stars/star-whisper9/lists/fancy-junk" target="_blank"><img src="./Logo-Compressed.png" alt="Logo" width="200" style="display:block; margin-left:auto; margin-right:auto;"/></a>

# 黏黏滑条

![Fancy Junk](https://img.shields.io/badge/Project-Fancy%20Junk-ff69b4) [![License](https://img.shields.io/badge/license-WTFPL-blue)](LICENSE) ![Node >=22](https://img.shields.io/badge/node-%3E%3D22-brightgreen) ![Vue 3](https://img.shields.io/badge/vue-3-brightgreen) ![AI Generated](https://img.shields.io/badge/AI-Generated-red)

> "This project is part of the **Fancy Junk** series: Over-engineered solutions for non-existent problems."

~~我的朋友，它的存在就是为了恶心所有人！~~

这是一个带“磁力吸附”效果的滑条组件，使用 Vue3 实现。当滑块接近某个特定点位时，会有磁吸的手感，自动被吸附并减弱你在当前周围的输入反应，在吸力点停留更稳固，**但是你依然可以输入其他值，不是硬性吸附**。可以去 [这里](https://star-whisper9.github.io/glued-slider) 查看部署在 Pages 上的在线演示，和此项目是完全一致的。

_其实本来它应该作为赤石科技的一部分发布，但单纯一个滑条好像也没什么好发的，就放在这里了。_

## 实现算法详解

我们的阻尼与吸附并不是简单的 `snap-to-tick` 硬性吸附，而是一套更顺滑的数学公式映射，以确保用户能够选择到磁力范围内的其他点，而不是像常规的刻度滑块那样硬性吸附。

### 互不重叠的吸附区

在生成组件或者动态更新需要吸附的点 (`pointCount`) 时，将按照如下流程生成区域：

- 将整个滑轨长度均分为 N 个等距区间；
- 每个中心点在其对应区间内随机产生，保证点自然散布且有序；
- 对于每一个点，根据其与其他相邻点的距离或者边界距离，计算出**最大可允许半径**，限制任何两点的吸附感互相叠加。

### 核心吸附算法（3次方映射抗拒）

用户的鼠标/触点滑动对应一个**原始输入值 (Raw)**。
根据这个 Raw 值来输出**实际展现值 (Display)**：

1. 检查 `Raw` 落在哪个点的 `Radius` 圆内。如果不落在任意吸附区，直接原样输出 `Raw` 给界面。
2. 当 `Raw` 掉入吸附范围，计算出它距离中心的标准化距离 (`normalizedDist = distance / Radius`, 范围是 `[-1, 1]`)。
3. 对这个范围做 **3次方计算**:
   `Display = Center + Radius * pow(normalizedDist, 3)`
   由于 $y = x^3$ 在 $x=0$ 附近的极平缓特性，用户手指处于中心周边很大范围内的细微晃动都会被“吞噬”掉，使得滑块仿佛纹丝不动；而当用户果断划向外部，超出半径时接管普通的位移计算，脱离平滑粘手。

## 快速开发

此项目采用 Vue 3 + TypeScript + Vite 构建。

```sh
# 0. 克隆项目
# 1. 安装依赖
npm install

# 2. 启动开发服务器
npm run dev

# 3. 生产环境打包
npm run build
```

你可以直接在 `src/App.vue` 中体验并调试，它展示了开了包含背景高亮与红线的 `debug` 模式，以及正常平滑使用的 `normal` 模式。
