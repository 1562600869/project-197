# `.card-grid` 响应式网格卡片布局 — CSS 使用文档

## 1. 核心 CSS

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
}
```

仅这一条规则就能实现完整的响应式多列卡片布局，**无需任何媒体查询**。

---

## 2. 逐段原理解析

### 2.1 `display: grid`

将容器切换为 CSS Grid 布局，其直接子元素自动成为网格项目（grid items）。

### 2.2 `repeat(auto-fill, ...)`

| 关键字     | 行为                                                                 |
| ---------- | -------------------------------------------------------------------- |
| `auto-fill` | 浏览器根据容器可用宽度，**尽可能多地**创建列。即使末尾列没有内容，也会保留空列位置以维持对齐。 |
| `auto-fit`  | 与 `auto-fill` 类似，但会将空列宽度折叠为 0，使现有卡片**拉伸填满整行**。 |

> 如果希望卡片自动拉伸占满一行，把 `auto-fill` 换成 `auto-fit` 即可。

### 2.3 `minmax(280px, 1fr)`

- **最小值 `280px`**：每列不会窄于 280px。当容器宽度不足以放下更多列时，卡片会换行而非被压缩。
- **最大值 `1fr`**：在所有列满足最小宽度后，剩余空间按 `1fr` 等分给各列，使卡片均匀拉伸。

**断点行为示例**（假设 `gap: 24px`，`padding: 0`）：

| 容器宽度        | 列数 | 每列实际宽度          |
| --------------- | ---- | --------------------- |
| < 280px         | 1    | 100%                  |
| 280–583px       | 1    | 容器宽度              |
| 584–887px       | 2    | ≈ 292–431px           |
| 888–1191px      | 3    | ≈ 296–387px           |
| 1192–1495px     | 4    | ≈ 298–361px           |

### 2.4 `gap: 24px`

统一设置行列间距。相比给每个卡片加 `margin`，`gap` 不会产生多余的外边距，也无需处理首尾元素。

---

## 3. 卡片 HTML 结构

```html
<div class="card-grid">

  <div class="card">
    <!-- 可选：封面图 -->
    <img class="card__image" src="cover.jpg" alt="封面" />

    <div class="card__body">
      <h3 class="card__title">卡片标题</h3>
      <p class="card__desc">这里是卡片的描述文本，简要介绍卡片内容。</p>
      <button class="card__btn">操作按钮</button>
    </div>
  </div>

  <!-- 复制更多 .card 即可 -->

</div>
```

**结构说明**：

- `.card` — 单张卡片容器，使用 `flex-direction: column` 使内容纵向排列。
- `.card__image` — 可选的封面图，`object-fit: cover` 保证裁切不变形。
- `.card__body` — 内容区，`flex: 1` 让描述文本自动撑满剩余空间。
- `.card__title` — 卡片标题。
- `.card__desc` — 描述文本，`flex: 1` 保证按钮始终贴在卡片底部。
- `.card__btn` — 操作按钮。

---

## 4. 卡片 CSS 参考

```css
.card {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.card__image {
  width: 100%;
  height: 180px;
  object-fit: cover;
}

.card__body {
  padding: 20px;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.card__title {
  font-size: 1.2rem;
  font-weight: 600;
  margin: 0 0 8px;
}

.card__desc {
  font-size: 0.9rem;
  line-height: 1.6;
  margin: 0 0 16px;
  flex: 1; /* 关键：让按钮贴底 */
}

.card__btn {
  padding: 8px 20px;
  color: #fff;
  background: #4361ee;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
```

---

## 5. 常见变体

### 5.1 使用 `auto-fit` 让卡片拉伸填满

```css
.card-grid {
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
}
```

当只剩 1–2 张卡片时，它们会自动拉宽占满整行。

### 5.2 限制最大列数

```css
.card-grid {
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  max-width: 1200px;
  margin: 0 auto;
}
```

### 5.3 添加媒体查询微调

```css
/* 超小屏幕：强制单列 */
@media (max-width: 360px) {
  .card-grid {
    grid-template-columns: 1fr;
  }
}
```

---

## 6. 文件说明

| 文件              | 说明                                   |
| ----------------- | -------------------------------------- |
| `card-grid.html`  | 完整可运行的 HTML Demo 页面            |
| `card-grid.css`   | 对应的样式表                           |
| `card-grid.md`    | 本文档                                 |

直接在浏览器中打开 `card-grid.html` 即可查看效果，缩放窗口可观察响应式列数变化。
