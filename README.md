# GitGalaxy

把 Git 提交日期变成可旋转的三维星系。每颗星代表一天，大小表示提交次数。使用 Canvas 和透视投影，本地解析。

## 使用

直接打开 index.html。在任意 Git 仓库运行 `git log --format=%as`，将日期粘贴到侧栏。拖动旋转，悬停查看日期。默认展示模拟数据。

## 测试

使用 Node.js 18+ 运行 `node test.cjs`，检查核心计算逻辑。
