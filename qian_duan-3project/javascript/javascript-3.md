# JavaScript 事件与 DOM · 学习笔记
> **主要内容**：《JavaScript 事件》《JavaScript DOM》
>
> **目的**：认识常见事件和三种绑定方式；理解 DOM 文档树与节点，掌握获取元素、修改文本 / 样式，以及用 DOM 属性和 `addEventListener` 绑定事件
---
## 一、知识点总览
| 类别 | 语法 / 方法 | 作用 | 记忆点 |
|---|---|---|---|
| 事件 | `onclick` | 点击事件 | 鼠标点击 |
| 事件 | `onmouseover` / `onmouseout` | 鼠标经过 / 移出 | 鼠标悬停 |
| 事件 | `onchange` | 文本改变事件 | 内容变化 |
| 事件 | `onselect` | 文本框选中 | 选中文字 |
| 事件 | `onfocus` | 光标聚焦（获得焦点） | 进入输入框 |
| 事件 | `onblur` | 失去焦点（移开光标） | 离开输入框 |
| 绑定方式 | HTML 属性 | 在标签上写事件属性，值为函数名 | 本节课重点 |
| 绑定方式 | DOM 属性 | 先获取元素，再给 `onclick` 赋函数值 | 后续讲解 |
| 绑定方式 | `addEventListener()` | 传入事件名和触发函数 | 后续讲解 |
| DOM | `document` | 整个文档的根节点对象 | 文档对象 |
| 获取元素 | `getElementById()` | 通过 id 获取，返回单个元素 | id 唯一 |
| 获取元素 | `getElementsByClassName()` | 通过类名获取，返回集合（数组） | 复数 elements |
| 获取元素 | `getElementsByName()` | 通过 name 属性获取，返回集合 | 复数 elements |
| 获取元素 | `getElementsByTagName()` | 通过标签名获取，返回集合 | 复数 elements |
| 修改内容 | `innerHTML` | 元素内容，会解析 HTML 标记 | 属性，不加括号 |
| 修改内容 | `innerText` | 纯文本，忽略 HTML 标记 | 属性，不加括号 |
| 修改样式 | `元素.style.属性` | 修改行内样式，如 `style.color` | 驼峰命名 |
---------------------------------------------------------------------------
## 二、事件
### 1. 什么是事件
事件处理是前端开发中至关重要的一部分，它允许你对用户的交互做出响应。通过事件，可以把 HTML、CSS 与 JS 建立起关系。

**事件**就是文档或浏览器窗口中发生的特定瞬间，比如用户点击、键盘按下、页面加载等。事件本质上是**函数触发的条件**：当事件发生时，相关联的函数就会被调用。

### 2. 常见事件
| 事件属性 | 触发时机 |
|---|---|
| `onclick` | 元素被点击 |
| `onmouseover` | 鼠标经过元素 |
| `onmouseout` | 鼠标移出元素 |
| `onchange` | 文本内容改变 |
| `onselect` | 文本框中的文字被选中 |
| `onfocus` | 光标聚焦（获得焦点） |
| `onblur` | 失去焦点（光标移开） |

### 3. 三种绑定方式
在 HTML 中可以通过三种方法添加事件：

| 方式 | 说明 |
|---|---|
| HTML 属性 | 在 HTML 标签中添加事件属性，属性值写函数名 |
| DOM 属性 | 先获取元素对象，再给事件属性赋函数值 |
| `addEventListener()` | 调用元素的事件监听方法，传入事件名和函数 |

> 后两种与 DOM 相关，学完 DOM 后再讲；本节课先用 HTML 属性绑定。

### 4. HTML 属性绑定示例
一个标签可以绑定不止一个事件属性。事件属性后面对应的属性值就是函数名，**不要忘记加括号**。

```html
<button onclick="clickFn()">这是一个点击事件按钮</button>

<input type="text" onfocus="focusFn()" onblur="blurFn()">

<script>
  function clickFn() {
    alert("点击事件触发了");
  }
  function focusFn() {
    console.log("获得焦点");
  }
  function blurFn() {
    console.log("失去焦点");
  }
</script>
```

> **理解思路**：标签上写"什么时候触发"（事件），`<script>` 里写"触发后做什么"（函数），两者靠函数名对应起来。

---
## 三、DOM 基础
### 1. 什么是 DOM
网页被加载时，浏览器会创建页面的**文档对象模型**，即 **DOM**，全称 **Document Object Model**。

- 它允许开发者通过 JS 与 HTML 文档交互，动态改变文档的结构、样式和内容
- 每个 HTML（或 XML）文档都可以视为一棵**文档树（DOM 树）**：每个节点都有父节点、子节点、同级节点；文档节点 `document` 是整棵树的根节点
- DOM 提供编程接口（DOM API），开发者通过 JS 操作这棵树状结构

> 不理解"对象"也没关系：对象的作用是把函数和变量联系起来——对象里的**属性就是变量**，**方法就是函数**；调用时要在属性 / 方法前加上对象名。

### 2. 节点类型
DOM 中的一切都是节点：

| 节点类型 | 说明 | 例子 |
|---|---|---|
| 文档节点 | 整个文档本身 | `document` |
| 元素节点 | HTML 文档中的标签元素 | `html`、`head`、`body`、`h1`、`div`、`a` 等 |
| 属性节点 | 元素身上的属性 | `class`、`id` 等 |
| 文本节点 | 元素的文本内容 | 标签里的文字 |

### 3. 获取元素节点
通过 `document` 提供的方法获取文档中的元素：

| 方法 | 通过什么获取 | 返回值 |
|---|---|---|
| `getElementById("id名")` | id | 唯一的一个元素（单数 element） |
| `getElementsByClassName("类名")` | 类名 | 元素集合（复数 elements，数组），需取索引 |
| `getElementsByName("name")` | name 属性 | 元素集合，需取索引 |
| `getElementsByTagName("标签名")` | 标签名 | 元素集合，需取索引 |

> 注意：id 通常唯一，所以拿到的是单个元素；类名、name、标签名都可能不唯一，拿到的是集合（数组），取其中某一个要给**索引值**，如 `[0]`。

示例：
```js
let elementId = document.getElementById("box1");
let elementClass = document.getElementsByClassName("box2")[0];
let elementTag = document.getElementsByTagName("div")[2];
```

### 4. 修改文本内容
| 属性 | 特点 |
|---|---|
| `innerHTML` | 不仅返回纯文本，还会**解析 HTML 标记**，可以写入标签（如超链接 `<a>`） |
| `innerText` | **忽略 HTML 标记**，把内容当做纯文本处理，不解析 |

```js
elementId.innerHTML = "修改 id 选择器标签文本内容";
elementClass.innerText = "修改后的类选择器文本";
```

> ⚠️ `innerHTML`、`innerText` 是**属性**，不是函数，赋值时直接用 `=`，不要加括号。

### 5. 修改样式
通过 `元素.style.属性名` 修改行内样式，多个单词的属性用**驼峰命名**：

```js
tagElement.style.color = "red";
tagElement.style.fontSize = "20px";
```

---
## 四、用 DOM 绑定事件
### 1. DOM 属性绑定
先获取元素对象，再给它的事件属性赋一个函数值。这里函数可以写成**匿名函数**（没有函数名，因为不需要在其他地方调用）。

```js
let btn = document.getElementsByTagName("button")[0];

btn.onclick = function () {
  alert("DOM 属性按键触发");
};
```

### 2. `addEventListener()` 方法
元素对象的 `addEventListener` 方法需要传**两个参数**：
1. 触发方式（事件名），如 `"click"`
2. 触发事件后执行的程序（函数，匿名或命名都可以）

```js
// 匿名函数
btn.addEventListener("click", function () {
  console.log("通过 addEventListener 触发按键");
});

// 也可以先写好命名函数，再传入
function clickEvent() {
  console.log("点击触发");
}
btn.addEventListener("click", clickEvent);
```

> **理解思路**：DOM 属性绑定是"给元素的 `onclick` 属性塞一个函数"；`addEventListener` 是"给元素登记一个监听器，等事件来了就执行"。

### 3. DOM 其他能力
除了获取元素、修改内容和样式，DOM 还可以对子节点进行增删改查，创建属性节点、元素节点、文本节点，以及设置和获取指定属性值等。更多属性和方法可以等到实际用到时再查。

---
## 五、所有来一个举例，可运行的哦
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>事件与 DOM 练习</title>
</head>
<body>
  <div id="box1">id 选择器标签</div>
  <div class="box2">类选择器标签</div>
  <div>普通 div 标签</div>

  <button id="btn">点我试试</button>

  <script>
    // 获取元素
    let box1 = document.getElementById("box1");
    let box2 = document.getElementsByClassName("box2")[0];
    let btn = document.getElementById("btn");

    // 修改文本与样式
    box1.innerHTML = "id 内容已修改";
    box2.innerText = "类内容已修改";
    box1.style.color = "red";
    box1.style.fontSize = "20px";

    // DOM 属性绑定事件
    btn.onclick = function () {
      alert("DOM 属性触发");
    };

    // addEventListener 绑定事件
    btn.addEventListener("click", function () {
      console.log("addEventListener 触发");
    });
  </script>
</body>
</html>
```