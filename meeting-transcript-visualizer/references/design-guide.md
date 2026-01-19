# 杂志风格HTML设计规范

## 设计理念

**核心风格**：莫兰迪色彩 + 冷淡风 + 杂志分块

- **莫兰迪色彩**：低饱和度、灰调混合的高级配色
- **冷淡风**：大量留白、简洁排版、精致细节
- **杂志分块**：不对称布局、多栏混合、视觉层次

## 配色系统

### 基础色板

```css
:root {
    /* 背景色 */
    --morandi-cream: #F5F3EF;      /* 主背景 */
    --morandi-warm-gray: #E8E4DE;  /* 次背景 */
    --morandi-stone: #D4CFC6;      /* 边框/分割线 */
    
    /* 中性色 */
    --morandi-taupe: #B8B0A4;      /* 装饰元素 */
    --morandi-charcoal: #5A5652;   /* 次要文字 */
    --morandi-deep: #3D3A37;       /* 深色背景 */
    
    /* 文字色 */
    --morandi-text: #4A4744;       /* 正文 */
    --morandi-text-light: #7A7672; /* 辅助文字 */
    
    /* 主题色（为不同嘉宾/章节分配） */
    --morandi-dusty-rose: #C9B8B3;
    --morandi-dusty-blue: #A8B4BC;
    --morandi-sage: #B5BFB0;
    --morandi-lavender: #B8B3C3;
    --morandi-terracotta: #C4A99A;
}
```

### 配色使用规则

1. **嘉宾区分**：每位嘉宾使用不同的主题色
2. **深浅对比**：相邻区块使用深/浅背景交替
3. **重点强调**：使用主题色作为装饰元素（圆点、边框、图标背景）
4. **渐变使用**：引用块使用主题色渐变背景

## 字体系统

### 字体组合

```css
:root {
    --font-display: 'Playfair Display', 'Noto Serif SC', serif;  /* 大标题 */
    --font-body: 'Source Han Sans SC', -apple-system, sans-serif; /* 正文 */
    --font-serif: 'Noto Serif SC', serif;                         /* 小标题、引用 */
}
```

### 字体规则

- **大标题**：使用 display 字体，字重 400-500
- **小标题**：使用 serif 字体，字重 500
- **正文**：使用 body 字体，字重 300-400
- **标签/说明**：body 字体，letter-spacing 加大

### 字号规范

```css
/* 标题层级 */
.hero-title { font-size: clamp(3rem, 6vw, 5rem); }
.section-title { font-size: clamp(2rem, 4vw, 3rem); }
.block-title { font-size: clamp(1.5rem, 3vw, 2.2rem); }
.card-title { font-size: 1.2rem; }

/* 正文层级 */
.body-text { font-size: 0.95rem; line-height: 1.9; }
.small-text { font-size: 0.85rem; }
.label-text { font-size: 0.7rem; letter-spacing: 0.3em; }
```

## 布局系统

### 杂志分块模式

#### 1. 封面布局
```
┌─────────────────┬─────────────────┐
│                 │                 │
│    深色背景      │    浅色背景      │
│    大标题        │    目录导航      │
│    副标题        │    嘉宾预览      │
│                 │                 │
└─────────────────┴─────────────────┘
```

#### 2. 嘉宾Hero布局
```
┌───────────┬─────────────────────┐
│           │                     │
│  主题色    │    浅色背景          │
│  大字名称   │    核心引用          │
│  身份介绍   │    背景说明          │
│           │                     │
└───────────┴─────────────────────┘
```

#### 3. 双栏对比布局
```
┌─────────────────┬─────────────────┐
│                 │                 │
│    深色背景      │    浅色背景      │
│    观点A        │    观点B         │
│                 │                 │
└─────────────────┴─────────────────┘
```

#### 4. 三栏卡片布局
```
┌───────────┬───────────┬───────────┐
│           │           │           │
│  卡片1     │  卡片2     │  卡片3     │
│           │           │           │
└───────────┴───────────┴───────────┘
```

#### 5. 瀑布流布局
```
┌───────────┬───────────┬───────────┐
│           │           │           │
│  高卡片    │  短卡片    │  短卡片    │
│           ├───────────┤           │
│           │           │  短卡片    │
│           │  宽卡片    │           │
└───────────┴───────────┴───────────┘
```

#### 6. 全宽引用块
```
┌─────────────────────────────────────┐
│                                     │
│         渐变背景 + 大字号引用         │
│              — 来源                  │
│                                     │
└─────────────────────────────────────┘
```

#### 7. 数据统计条
```
┌────────┬────────┬────────┬────────┐
│  数据1  │  数据2  │  数据3  │  数据4  │
│  51%   │  98%   │  30人   │  2026  │
│  标签   │  标签   │  标签   │  标签   │
└────────┴────────┴────────┴────────┘
```

## 组件样式

### 引用块

```css
.quote-highlight {
    padding: 6rem 4rem;
    background: linear-gradient(135deg, var(--主题色1) 0%, var(--主题色2) 100%);
    text-align: center;
}

.quote-text {
    font-family: var(--font-display);
    font-size: clamp(1.5rem, 4vw, 2.5rem);
    font-style: italic;
    color: white;
    max-width: 900px;
    margin: 0 auto;
}
```

### 卡片

```css
.card {
    background: white;
    border: 1px solid var(--morandi-stone);
    border-radius: 4px;
    padding: 2rem;
    transition: all 0.4s ease;
}

.card:hover {
    background: white;
    box-shadow: 0 20px 60px rgba(90, 86, 82, 0.15);
    transform: translateY(-4px);
}
```

### 标签

```css
.tag {
    display: inline-block;
    padding: 4px 12px;
    background: var(--主题色);
    color: white;
    font-size: 0.7rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
}
```

### 工具标签

```css
.tool-tag {
    padding: 4px 10px;
    background: var(--morandi-cream);
    border: 1px solid var(--morandi-stone);
    border-radius: 20px;
    font-size: 0.75rem;
    color: var(--morandi-charcoal);
}
```

### 步骤指示器

```css
.step-num {
    width: 18px;
    height: 18px;
    border-radius: 50%;
    background: var(--主题色);
    color: white;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.7rem;
}
```

## 动画效果

### 滚动渐入

```css
.fade-up {
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 0.8s ease, transform 0.8s ease;
}

.fade-up.visible {
    opacity: 1;
    transform: translateY(0);
}
```

### JavaScript实现

```javascript
const fadeElements = document.querySelectorAll('.fade-up');

const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.classList.add('visible');
        }
    });
}, { threshold: 0.1 });

fadeElements.forEach(el => observer.observe(el));
```

### Hover效果

```css
.card:hover {
    transform: translateY(-4px);
    box-shadow: 0 20px 60px rgba(90, 86, 82, 0.15);
}

.toc-item:hover {
    padding-left: 1rem;
    background: rgba(255,255,255,0.5);
}
```

## 响应式设计

### 断点

```css
/* 平板及以下 */
@media (max-width: 1024px) {
    /* 多栏变单栏 */
    .dual-column,
    .triple-cards,
    .trends-grid {
        grid-template-columns: 1fr;
    }
}

/* 手机 */
@media (max-width: 768px) {
    /* 减少内边距 */
    .section {
        padding: 2rem;
    }
    
    /* 字号适配 */
    .hero-title {
        font-size: 2.5rem;
    }
}
```

### 适配规则

1. **栏数降级**：3栏 → 2栏 → 1栏
2. **内边距减少**：4rem → 2rem
3. **字号缩小**：使用 clamp() 自适应
4. **隐藏复杂元素**：如竖排文字

## 杂志元素

### Section标签

```html
<span class="section-tag">SPEAKER 01</span>
```

```css
.section-tag {
    font-family: var(--font-display);
    font-size: 0.7rem;
    letter-spacing: 0.4em;
    color: rgba(255,255,255,0.6);
    text-transform: uppercase;
}
```

### 目录导航

```html
<div class="toc-item">
    <span class="toc-number">01</span>
    <div class="toc-content">
        <h3>章节标题</h3>
        <p>副标题说明</p>
    </div>
</div>
```

### 分隔线

```html
<div class="divider"></div>
```

```css
.divider {
    width: 60px;
    height: 2px;
    background: var(--morandi-taupe);
    margin: 4rem auto;
}
```

## 避免的设计模式

1. **不要使用**：
   - 纯白背景 + 紫色渐变（过于常见的AI风格）
   - Inter、Roboto、Arial等通用字体
   - 均匀分布的配色（应有主次）
   - Cookie-cutter的卡片排列

2. **应该追求**：
   - 不对称的视觉平衡
   - 有层次的信息密度
   - 意料之外的布局组合
   - 细节处的精致感
