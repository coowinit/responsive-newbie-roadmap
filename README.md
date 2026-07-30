# 新手入门响应式导航页

一个使用原生 **HTML + CSS** 实现的响应式“新手入门”导航页面。页面采用“步骤时间轴 + 功能卡片”的信息架构，适合开发者平台、产品帮助中心、企业培训门户、功能导航页、业务办理流程页等场景。

## 项目特点

- 纯 HTML + CSS，无框架、无依赖、无构建工具
- 电脑端、平板端和手机端响应式适配
- 使用 CSS Grid 实现卡片布局
- 使用 CSS Counter 自动生成左侧步骤编号
- 步骤数字水平、垂直居中
- 使用 CSS 绘制时间轴、圆点和箭头
- 卡片本身为普通链接，可直接跳转
- 无 JavaScript 选中状态、Toast 提示等冗余交互
- 支持鼠标悬停、键盘焦点和减少动态效果设置
- 背景装饰由 CSS 绘制，无需额外图片资源

## 技术栈

- HTML5
- CSS3
- CSS Grid
- CSS Counter
- CSS Media Queries

当前版本不依赖 JavaScript、Vue、React、Bootstrap、jQuery 或任何第三方组件库。

## 页面结构

页面默认包含四个阶段：

1. 了解基本流程
2. 体验开放能力
3. 挖掘特色能力
4. 智能助手与工具入口

每个阶段可以放置多个功能卡片，卡片可链接到文档、教程、工具或其他业务页面。

## 响应式设计

### 电脑端

- 第一阶段使用两列卡片布局
- 功能区使用四列卡片布局
- 左侧展示完整步骤时间轴
- 内容区域设置最大宽度，避免超宽屏下过度拉伸

### 平板端

- 四列卡片自动调整为两列
- 缩小卡片间距
- 保持较好的阅读密度

### 手机端

- 卡片统一使用两列布局
- 标题和正文尺寸自动缩小
- 描述文字限制显示行数
- 隐藏桌面端时间轴连接线
- 背景装饰重新定位

主要断点：

```css
@media (max-width: 1050px) {
  /* 平板与较小桌面屏幕 */
}

@media (max-width: 640px) {
  /* 手机端 */
}

@media (max-width: 360px) {
  /* 小尺寸手机 */
}
```

## CSS Grid 卡片布局

卡片区域使用 CSS Grid：

```css
.card-grid-4 {
  grid-template-columns: repeat(4, minmax(0, 1fr));
}
```

这种方式可以让卡片自动等宽，方便切换列数，并避免长文本撑破布局。

## CSS 自动编号

左侧步骤数字通过 CSS Counter 自动生成，不需要在 HTML 中手动填写：

```css
.roadmap {
  counter-reset: roadmap-step;
}

.roadmap-section {
  counter-increment: roadmap-step;
}

.section-marker::before {
  content: counter(roadmap-step);
}
```

新增、删除或调整 `.roadmap-section` 的顺序后，编号会自动重新排列。

HTML 中只需保留：

```html
<div class="section-marker" aria-hidden="true"></div>
```

## 数字居中

步骤数字使用 Grid 居中：

```css
.section-marker::before {
  display: grid;
  place-items: center;
}
```

这样可以确保数字在圆形区域内水平、垂直居中。

## CSS 时间轴与箭头

桌面端左侧时间轴由 CSS 绘制，包括圆形编号、竖向连接线、起始圆点和末端箭头，不依赖图片资源。

最后一个阶段不会生成连接线和箭头：

```css
.roadmap-section:not(:last-child) .section-marker::after {
  /* 时间轴连接线 */
}
```

## 卡片链接

每张卡片使用 `<a>` 标签：

```html
<a class="feature-card" href="/docs/server-api">
  <div class="card-title-row">
    <h3>服务端 API</h3>
    <span class="tag tag-green">教程</span>
  </div>
  <p>卡片说明文字。</p>
</a>
```

只需修改 `href` 即可接入真实页面。

外部链接建议写成：

```html
<a
  class="feature-card"
  href="https://example.com"
  target="_blank"
  rel="noopener noreferrer"
>
```

当前版本已移除：

- 卡片选中状态
- Toast 提示
- 点击后的 JavaScript 逻辑
- `script.js`

## 标签系统

页面内置三种标签样式：

```html
<span class="tag tag-blue">介绍</span>
<span class="tag tag-green">教程</span>
<span class="tag tag-orange">工具</span>
```

默认含义：

- 蓝色：介绍、指南
- 绿色：教程
- 橙色：工具

## 移动端文字处理

标题使用单行省略：

```css
.card-title-row h3 {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

描述文字最多显示三行：

```css
.feature-card p {
  display: -webkit-box;
  overflow: hidden;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
}
```

这样可以防止某张卡片因文字过长而破坏整体布局。

## 交互与可访问性

卡片支持鼠标悬停和键盘焦点：

```css
.feature-card:hover,
.feature-card:focus-visible {
  transform: translateY(-4px);
}
```

同时支持系统“减少动态效果”设置：

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    transition: none !important;
  }
}
```

## 文件结构

```text
responsive-newbie-page-auto-number/
├── index.html
├── styles.css
└── README.md
```

| 文件 | 说明 |
|---|---|
| `index.html` | 页面结构、阶段标题和卡片内容 |
| `styles.css` | 页面样式、响应式布局、自动编号和时间轴 |
| `README.md` | 项目说明文档 |

## 使用方法

### 直接打开

下载项目后，直接用浏览器打开 `index.html`。

### 使用本地静态服务器

如果已安装 Python，可在项目目录运行：

```bash
python -m http.server 8000
```

然后访问：

```text
http://localhost:8000
```

## 新增卡片

在对应的 `.card-grid` 内复制一张卡片：

```html
<a class="feature-card" href="/docs/new-feature">
  <div class="card-title-row">
    <h3>新功能</h3>
    <span class="tag tag-green">教程</span>
  </div>
  <p>这里填写新功能的说明文字。</p>
</a>
```

CSS Grid 会自动处理卡片排列。

## 新增阶段

在 `.roadmap` 内新增：

```html
<article class="roadmap-section">
  <div class="section-marker" aria-hidden="true"></div>

  <div class="section-body">
    <h2>新的阶段标题</h2>

    <div class="card-grid card-grid-2">
      <a class="feature-card" href="/docs/example">
        <div class="card-title-row">
          <h3>示例卡片</h3>
          <span class="tag tag-blue">介绍</span>
        </div>
        <p>这里填写卡片说明。</p>
      </a>
    </div>
  </div>
</article>
```

不需要填写步骤数字，CSS 会自动编号。

## 调整卡片列数

两列布局：

```html
<div class="card-grid card-grid-2">
```

四列布局：

```html
<div class="card-grid card-grid-4">
```

如需三列，可新增：

```css
.card-grid-3 {
  grid-template-columns: repeat(3, minmax(0, 1fr));
}
```

## 自定义主题颜色

主要颜色可集中定义在 `:root`：

```css
:root {
  --bg: #f5f7fc;
  --panel: rgba(255, 255, 255, 0.96);
  --text: #101828;
  --muted: #53627a;
  --line: #d8e4ff;
  --line-strong: #bed2ff;
}
```

修改这些变量即可快速调整页面背景、卡片背景、文字和时间轴颜色。

## 适用场景

- 开发者平台新手引导
- 产品功能导航页
- 用户入门中心
- 在线课程与学习路线
- 企业内部培训门户
- 软件安装和配置向导
- 业务办理流程页
- 帮助中心与客户服务
- 项目实施和交付门户
- 营销活动参与指南
- 产品方案选择页

该页面最适合“内容可以按阶段组织，并且每个阶段包含多个入口”的业务。

## 不太适合的场景

- 实时新闻信息流
- 大量数据表格
- 复杂分析仪表盘
- 电商商品瀑布流
- 长篇文章阅读页
- 实时聊天界面

## 浏览器兼容性

推荐使用现代浏览器：

- Chrome
- Edge
- Firefox
- Safari

项目使用 CSS Grid、CSS Counter、`clamp()`、`focus-visible`、`place-items` 和 `prefers-reduced-motion` 等现代 CSS 特性，不支持旧版 Internet Explorer。

## 后续扩展方向

- 使用 JSON 数据生成卡片
- 接入后台管理系统或 CMS
- 增加多语言支持
- 增加深色模式
- 增加搜索和筛选
- 接入 API 或数据库
- 增加当前步骤和完成状态
- 增加访问统计

## 许可证

可根据实际项目需要选择 MIT License、Apache License 2.0，或声明为私有项目。
