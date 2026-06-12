# `.card-grid` 响应式网格卡片容器

一个**无需媒体查询**即可自适应列数的网格容器。核心只有一行：

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem;
}
```

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `card-grid.css` | 容器与卡片的全部样式 |
| `demo.html` | 可直接用浏览器打开的演示页 |
| `README.md` | 本文档 |

直接用浏览器打开 `demo.html` 即可预览（无需任何构建步骤）。

---

## 响应式布局原理

把这行声明拆开来看：

```css
grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
```

### 1. `repeat(...)`

重复列定义的简写。这里不写死“几列”，而是把“每一列应该长什么样”交给 `auto-fill` 和 `minmax()` 去计算。

### 2. `auto-fill`

让浏览器**在容器宽度允许的范围内尽可能多地创建列**。容器越宽，列越多；容器越窄，列越少——这就是“断点”效果的来源，但完全是自动的。

> 对比 `auto-fit`：`auto-fill` 会保留放不下内容的“空轨道”，使现有卡片维持最小宽度；`auto-fit` 则会把空轨道折叠，让卡片拉伸填满整行。需要卡片不被过度拉伸时选 `auto-fill`。

### 3. `minmax(280px, 1fr)`

定义每一列的弹性范围：

- **最小值 `280px`**：每张卡片至少 280px 宽。当容器无法再容纳一个 280px 的列时，列数自动减一，多出的卡片换到下一行。
- **最大值 `1fr`**：当前行所有列**平均分配剩余空间**，因此卡片会一起被拉宽以填满整行，不留尴尬的右侧空白。

### 4. 综合效果

| 容器宽度 | 自动列数（示意） |
| --- | --- |
| ≥ 1200px | 4 列 |
| ~900px | 3 列 |
| ~600px | 2 列 |
| < 580px | 1 列 |

整个过程**不需要写一个 `@media` 查询**，列数随容器宽度连续变化。

### 5. `gap`

`gap: 1.5rem` 一次性设置行间距与列间距，比给每张卡片加 `margin` 更可靠（不会产生外边距塌陷，也不会在边缘多出间距）。

---

## HTML 结构示例

容器内的每张卡片遵循「标题 → 描述 → 按钮」的结构：

```html
<!-- 网格容器 -->
<div class="card-grid">

  <!-- 单张卡片 -->
  <article class="card">
    <h3 class="card__title">卡片标题</h3>
    <p class="card__description">
      这里是卡片的描述文字，可长可短。
    </p>
    <button class="card__button" type="button">操作按钮</button>
  </article>

  <!-- 复制更多 .card 即可，布局自动重排 -->

</div>
```

### 关于「等高」与「按钮底部对齐」

每张 `.card` 自身是一个纵向 flex 容器：

```css
.card {
  display: flex;
  flex-direction: column;
}

.card__description {
  flex: 1 1 auto; /* 描述区吃掉多余空间 */
}
```

- 同一行内，Grid 默认让所有卡片**等高**（拉伸到最高那张的高度）。
- 卡片内部用 `flex: 1 1 auto` 让描述区撑开，于是无论描述长短，**所有按钮都贴在卡片底部对齐**。

---

## 自定义

| 想修改的内容 | 改哪里 |
| --- | --- |
| 卡片最小宽度 | `minmax(280px, …)` 中的 `280px` |
| 卡片间距 | `.card-grid` 的 `gap` |
| 卡片不被拉伸、改为靠左排 | 将 `auto-fill` 换成 `auto-fit` 体会区别，或保持 `auto-fill` |
| 主题色 / 圆角 | `.card`、`.card__button` 相关属性 |
