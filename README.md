# 2026 七月新番 —— 动漫新番宣传展示网站

一个使用 **纯 HTML + CSS + JavaScript** 编写的静态单页网站，主题是 2026 年 7 月开播的四部新番动画：

- 《正相反的你和我 第二季》
- 《碧蓝之海 第三季》
- 《再见菈菈》
- 《超超超超超喜欢你的100个女朋友 第三季》

网站主文件是 `DMkL.html`，页面切换、样式、交互脚本全部写在这一个文件里，不依赖任何框架、库或后端服务；根目录同时提供内容相同的 `index.html`，作为 GitHub Pages 的默认首页入口。

GitHub 仓库：<https://github.com/xu-daylight/myweb>

在线预览：<https://xu-daylight.github.io/myweb/>

---

## 一、目录结构

```text
.
├── index.html         # GitHub Pages 默认首页（与 DMkL.html 内容相同）
├── DMkL.html          # 网站主文件（HTML 结构 + CSS 样式 + JavaScript 脚本）
├── README.md          # 项目说明文档（本文件）
├── .nojekyll          # 告诉 GitHub Pages 按纯静态资源发布
├── img/               # 动漫海报、剧照、横幅素材（共 10 张 fan*.jpg / banner.jpg）
│   ├── banner.jpg
│   ├── fan1.jpg / fan1.1.jpg / fan1.2.jpg
│   ├── fan2.jpg / fan2.1.jpg
│   ├── fan3.jpg / fan3.1.jpg
│   └── fan4.jpg / fan4.1.jpg
└── img2/              # 角色头像素材（共 8 张）
    ├── 铃木实优.jpg    ├── 谷悠介.jpg
    ├── 北原伊织.jpg    ├── 今村耕平.jpg
    ├── 古手川千纱.jpg  ├── 菈菈.jpg
    ├── 爱城恋太郎.jpg  └── 花园羽香里.jpg
```

---

## 二、网站板块与功能

网站采用“单页多板块”的结构：所有板块都写在同一个 HTML 中，通过 `class="page"` 隐藏、`class="show"` 显示，点击导航栏时用 JavaScript 切换，不需要刷新页面。

| 序号 | 板块 | 页面 id | 内容与功能 | 主要实现技术 |
| --- | --- | --- | --- | --- |
| 1 | 导航栏 | `<nav>` | 首页、剧情简介、角色介绍、图片鉴赏、留言、登录 6 个入口；当前板块高亮 | Flex 居中布局、`onclick` 事件、`active` 类名切换 |
| 2 | 首页 | `home` | 4 部新番的卡片列表（海报 + 标题 + 简介），下方附带图片鉴赏九宫格 | 卡片盒子模型、圆角边框、Grid 网格、`object-fit` |
| 3 | 剧情简介 | `intro` | 顶部横幅图 + 4 部作品的剧情文字介绍 | Banner 大图、标题左侧装饰条、段落排版 |
| 4 | 角色介绍 | `role` | 4 部作品共 8 位角色，左图右文的横向列表 | Flex 横向布局、圆形/圆角头像裁剪 |
| 5 | 图片鉴赏 | `gallery` | 海报、剧照、角色图共 12 张图片的三列网格展示 | Grid 布局、`aspect-ratio: 1/1`、`object-fit: cover` |
| 6 | 留言 | `msg` | 多行留言输入框 + “提交留言”按钮（静态演示） | `textarea` 表单样式、按钮样式 |
| 7 | 登录 | `login` | 邮箱账号、密码输入框、登录按钮、“立即注册”提示文字（静态演示） | 表单输入框样式、`margin: 0 auto` 水平居中 |
| 8 | 页脚 | `<footer>` | 每个板块底部的站点名称 “2026七月新番” | 固定配色、文字居中、内边距 |

各板块细节如下：

1. **导航栏**：位于页面最顶部，横向排列 6 个导航链接。通过 `nav a.active` 样式把当前选中的链接变成“白底粉字”，其余链接为“粉底白字”。
2. **首页（动漫列表）**：使用 `.anime-card` 卡片列表，每张卡片包含 `h3` 标题、`img` 海报和 `p` 简介；首页下方还直接嵌入了图片鉴赏网格。
3. **剧情简介**：页面顶部是 `.banner` 横幅大图，正文用 `h2` 标题 + `p` 段落介绍四部新番，段落之间用 `<br>` 留出间距。
4. **角色介绍（图文列表）**：每个角色是一个 `.role-item`，左侧 120×120 的头像，右侧是角色名和角色简介；通过 Flex 实现左右排列。
5. **图片鉴赏（列表/画廊）**：`.img-grid` 将 12 张图片按 3 列排布，每张图片被裁剪成 1:1 正方形。
6. **留言板块**：一个高度 180px 的 `textarea` 和一个粉色提交按钮，目前只是界面展示，未连接后端或本地存储。
7. **登录板块**：一个宽 420px 的登录框，包含邮箱输入框、密码输入框（`type="password"`）和登录按钮；下方“还没有账号？立即注册”目前只是提示文字，没有单独的注册页面和校验逻辑。
8. **页脚**：每个板块各自带一个 `<footer>`，粉色背景、白色居中文字。

> 说明：网站没有真正意义上的“自动轮播图”。`剧情简介`、`角色介绍`、`图片鉴赏` 三个板块顶部使用的是静态横幅图（`.banner`，引用 `img/banner.jpg`），首页则是卡片列表 + 图片网格。

### 页面切换逻辑

```js
function switchPage(id){
    document.querySelectorAll('.page').forEach(p => p.classList.remove('show'))
    document.getElementById(id).classList.add('show')
    document.querySelectorAll('nav a').forEach(a => a.classList.remove('active'))
    event.target.classList.add('active')
}
```

- `.page { display: none; }` 默认隐藏所有板块，`.page.show { display: block; }` 显示目标板块；
- 点击导航链接时，先移除所有板块的 `show`，再给目标板块加上 `show`；
- 同时移除所有导航的 `active`，再把当前点击的链接设为 `active`；
- 首页默认带 `show` 类，因此打开页面首先看到首页。

---

## 三、使用的技术

### 1. HTML 部分

- 使用 HTML5 文档声明 `<!DOCTYPE html>`，`<html lang="zh-CN">` 设置中文语言；
- `<meta charset="UTF-8">` 使用 UTF-8 编码，保证中文正常显示；
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">` 适配移动端视口；
- 使用 `nav`、`footer`、`h2`、`h3`、`p`、`img`、`input`、`textarea`、`button` 等标签组织内容；
- 图片通过相对路径引用 `img/`、`img2/` 目录下的素材，并使用 `alt` 属性描述图片；
- 页面内使用 `id` 作为板块切换的锚点，使用 `class` 复用样式。

### 2. CSS 部分

#### （1）CSS 重置与盒子模型

```css
* { margin: 0; padding: 0; box-sizing: border-box; font-family: "Microsoft Yahei", sans-serif; }
```

- 通配符 `*` 清除浏览器默认的 `margin`、`padding`；
- `box-sizing: border-box` 让元素的 `width` 包含 `padding` 和 `border`，避免设置宽度后盒子被撑大，这是页面排版不溢出的关键；
- 全局设置字体，所有元素默认继承微软雅黑。

#### （2）弹性布局（Flexbox）

- 导航栏：`nav { display: flex; justify-content: center; gap: 4px; }`，让导航链接水平排列并整体居中，`gap` 控制链接间距；
- 角色介绍：`.role-item { display: flex; gap: 12px; }`，实现“左侧头像 + 右侧文字”的横向图文列表；
- 弹性布局用于一维排列，比 `float` 更简单，也不会出现清除浮动的问题。

#### （3）网格布局（Grid）

```css
.img-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
```

- `repeat(3, 1fr)` 把容器平均分成 3 列，列宽自适应；
- `gap: 12px` 控制图片之间的间距；
- 网格布局用于首页图片区和图片鉴赏页，修改列数即可调整每行图片数量。

#### （4）定位方式说明

- 本项目没有使用 `position: absolute / fixed / relative` 等定位布局；
- 水平居中主要使用 `margin: 0 auto`（如 `.container`、`.login-box`）、`text-align: center`（如登录标题、页脚）和 Flex 的 `justify-content: center`（如导航栏）实现；
- 页面板块切换通过 `display: none / block` 控制显示，不需要用 `position` 进行层叠覆盖。

#### （5）字体与文字样式

- 字体：`font-family: "Microsoft Yahei", sans-serif;`，优先使用微软雅黑，找不到时回退到系统无衬线字体；
- 字号：导航链接和登录按钮使用 `16px`，其余标题、正文使用浏览器默认字号；
- 字重：`h2`、`h3` 保留默认加粗；
- 文字颜色：导航和按钮文字为白色 `#fff`，正文默认黑色，标题使用深粉色 `#d64768`；
- 链接样式：`text-decoration: none` 去掉下划线；
- 文本对齐：页脚和登录标题使用 `text-align: center`。

#### （6）颜色方案

| 用途 | 颜色值 |
| --- | --- |
| 主色调（导航栏、页脚、按钮背景） | `#f46888` 粉色 |
| 强调色（标题文字） | `#d64768` 深粉色 |
| 导航高亮文字、按钮文字 | `#ffffff` 白色 |
| 边框颜色 | `#ddd`、`#ccc`、`#eee` 浅灰色 |
| 卡片/输入框背景 | 默认白色或浏览器默认 |

整个网站统一使用粉色系，主色 `#f46888` 与强调色 `#d64768` 搭配，白色作为底色和文字反色，视觉风格统一。

#### （7）盒子模型与间距

- 容器：`.container { width: 95%; max-width: 1000px; margin: 0 auto; padding: 16px 0; }`，宽度随屏幕变化，最大不超过 1000px，保证大屏不无限拉伸、小屏仍留有边距；
- 卡片：`.anime-card`、`.role-item`、`.login-box` 通过 `padding`、`margin`、`border`、`border-radius` 形成独立盒子；
- 圆角：`border-radius` 分别使用 `12px`、`10px`、`8px`、`6px`、`4px`，用于卡片、图片、输入框和按钮；
- 边框：`border: 1px solid #ddd/#ccc/#eee` 区分卡片、输入框与背景；
- 标题装饰：`h2 { border-left: 4px solid #f46888; padding-left: 8px; }`，用左边框 + 内边距做出标题前的粉色竖条。

#### （8）图片处理

- 所有图片 `width: 100%` 自适应容器宽度；
- `object-fit: cover` 让图片按比例裁剪填满容器，不变形；
- `.img-grid img` 通过 `aspect-ratio: 1/1` 强制为正方形，配合 `object-fit: cover` 得到统一大小的九宫格；
- `.anime-card img` 设置 `max-height: 360px`，避免单张海报过高；
- `.role-item img` 固定为 `120px × 120px` 的圆角头像。

#### （9）表单与按钮样式

- `input`、`textarea` 设置 `width: 100%`、`padding: 10px`、浅灰边框和圆角；
- `textarea` 高度固定为 `180px`；
- 登录按钮和留言按钮使用粉色背景、白色文字、无边框、圆角，`cursor: pointer` 显示手形鼠标指针；
- 输入框使用 `placeholder` 属性给出提示文字（“请输入邮箱”“密码”“写下你的留言...”）。

#### （10）页面切换与状态样式

- `.page { display: none; }` 与 `.page.show { display: block; }` 配合实现板块显示/隐藏；
- `nav a.active` 切换为白底粉字，标识当前板块。

#### （11）响应式处理

- 通过 `viewport` 元标签 + 百分比宽度（`width: 100%` / `95%`）+ `max-width` + Grid 的 `1fr` 单位实现基础的响应式自适应；
- 未使用媒体查询 `@media`，因此登录框（固定 `width: 420px`）在非常窄的屏幕上可能出现横向溢出，属于可优化点。

### 3. JavaScript 部分

- 原生 JavaScript，未引入 jQuery、Vue、React 等任何框架或库；
- 使用 `document.querySelectorAll()` 选择所有 `.page` 和 `nav a` 元素；
- 使用 `forEach()` + ES6 箭头函数批量移除 `active` 类；
- 使用 `document.getElementById()` + `classList.add()` 显示目标板块；
- 使用 `document.querySelectorAll('nav a').forEach(a => a.classList.remove('active'))` 与 `event.target.classList.add('active')` 切换导航高亮；
- 导航链接通过内联 `onclick="switchPage('home')"` 绑定点击事件。

### 4. 未使用的技术

- 没有使用任何前端框架、CSS 预处理器（Less/Sass）或构建工具；
- 没有使用外部 CDN 资源，所有图片都在项目本地的 `img/`、`img2/` 目录中；
- 没有后端接口、数据库、登录注册业务逻辑和留言持久化功能，登录、注册提示、留言提交目前均为静态界面演示。

---

## 四、如何运行

1. 直接双击 `index.html` 或 `DMkL.html`，用浏览器打开即可；
2. 或者在项目根目录启动静态服务器：

   ```bash
   python -m http.server 8000
   ```

   然后访问 `http://localhost:8000/`；
3. 在 VS Code 中安装 Live Server 插件，右键 `DMkL.html` 选择 “Open with Live Server” 也可以预览。

项目不需要安装任何依赖，也不需要编译打包。

---

## 五、已知问题与后续改进方向

- 登录、注册、留言仅为界面展示，登录按钮和提交留言按钮尚未绑定实际业务逻辑，也没有后端或 localStorage 保存数据；
- 横幅图 `img/banner.jpg` 已随项目提供（复用现有宽幅剧照），剧情简介、角色介绍、图片鉴赏三个板块顶部的横幅可以正常显示；后续可以把横幅升级为自动轮播图；
- 导航栏没有鼠标悬停（hover）和过渡动画，可增加 `transition`、`:hover` 效果提升交互体验；
- 登录框固定宽度 420px，可用 `max-width: 420px; width: 100%` 优化移动端显示；
- 页面切换脚本已改为显式传入当前导航链接并更新高亮，代码更健壮；
- 可继续扩展留言列表、图片点击放大（灯箱）、返回顶部等功能。

---

## 六、素材说明

网站中的动漫海报、剧照、角色头像仅用于课程作业与学习展示，版权归原作者及版权方所有。
