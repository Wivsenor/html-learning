# JavaScript 控制语句与函数 · 学习笔记
> **主要内容**：《JavaScript 控制语句》《JavaScript 函数》
>
> **目的**：掌握条件判断 `if / else if / else` 和循环 `for / while`，会用 `break` / `continue`；理解函数的声明、参数、返回值、调用，以及全局 / 局部作用域
---
## 一、知识点总览
| 类别 | 关键字 / 语法 | 作用 | 记忆点 |
|---|---|---|---|
| 条件语句 | `if` | 条件为真时执行代码块 | 条件成立才进 |
| 条件语句 | `else if` | 上一个条件为假时，检查第二个条件 | 可以有多个 |
| 条件语句 | `else` | 前面条件都为假时执行 | 只能有一个 |
| 循环语句 | `for` | 按指定条件重复执行代码块 | 三段表达式 |
| 循环语句 | `while` | 条件为真时重复执行 | 没有迭代器 |
| 循环语句 | `do while` | 先执行一次，再判断条件 | 后续了解 |
| 循环控制 | `break` | 跳出、结束整个循环 | 终止循环 |
| 循环控制 | `continue` | 跳过本次循环，进入下一次 | 跳过本次 |
| 函数 | `function` | 声明一段可重复使用的代码块 | 函数名 + 括号 |
| 函数 | 参数 | 函数接收的输入，多个用逗号隔开 | 括号内填写 |
| 函数 | `return` | 返回函数的输出值 | 无返回值可不写 |
| 作用域 | 全局作用域 | 函数外部声明的变量，内外都能访问 | 全局变量 |
| 作用域 | 局部作用域 | 函数内部声明的变量，外部访问不到 | 局部变量 |
---------------------------------------------------------------------------
## 二、条件语句
条件语句基于不同的条件，执行不同的代码块。JS 中使用 `if`、`else if`、`else` 三个关键字。

### 1. 关键字含义
| 关键字 | 执行时机 |
|---|---|
| `if` | 指定条件（condition）判断为**真**时，执行 `if` 大括号里的代码 |
| `else` | 前面的 `if`（和 `else if`）都为假时，进入 `else` 代码块 |
| `else if` | 上一个 `if` 条件为假时，检查第二个条件；可以有多个 |

> 注意：`if` 和 `else` 只能有一个，`else if` 可以有多个。

### 2. 基本示例：判断成年
```js
let age = 18;

if (age > 18) {
  console.log("你已经成年了");
} else {
  console.log("未成年");
}
```

### 3. 多条件示例：按时段问候
```js
let time = 12;

if (time < 12) {
  alert("上午好");
} else if (time < 18) {
  alert("下午好");
} else {
  alert("晚上好");
}
```

> **理解思路**：从上往下逐个判断，哪个条件先成立就执行哪一段，后面的不再看；全都不成立才走 `else`。

---
## 三、循环语句
循环语句用于**重复执行一段代码**，直到指定的条件不再满足为止。常见的有 `for` 循环、`while` 循环、`do while` 循环。

### 1. `for` 循环
`for` 括号内有**三段表达式**：

| 位置 | 作用 | 示例 |
|---|---|---|
| 第一段 | 初始化表达式：循环变量的初始值 | `let i = 1` |
| 第二段 | 循环条件：满足就执行循环，不满足就跳出 | `i <= 10` |
| 第三段 | 迭代器：每轮循环后计算循环次数 | `i++` |

```js
for (let i = 1; i <= 10; i++) {
  console.log(i);   // 打印 1 到 10
}
```

- `i++` 是 `i = i + 1` 的简写，也可以写成 `i += 1`
- 有限次数的循环一般用 `for`

### 2. `while` 循环
指定条件为**真**时执行代码块。它和 `for` 最大的区别是：**没有迭代器**，循环变量需要写在循环外面。

```js
let count = 1;

while (count <= 10) {
  console.log(count);
  count++;          // 每轮循环后计数 +1
}
```

> ⚠️ 注意：如果漏写 `count++`，计数一直不变，条件永远成立，就会变成**无限循环**，页面直接卡死。无限循环场景一般用 `while`，具体看语境。

### 3. `break` 与 `continue`
| 关键字 | 作用 |
|---|---|
| `break` | 跳出循环，结束整个循环的执行 |
| `continue` | 跳过本次循环，执行下一次；只跳过当前循环剩余的代码，它之前的代码仍会执行 |

示例：
```js
for (let i = 0; i < 7; i++) {
  if (i === 2) {
    continue;      // 跳过 2
  }
  if (i === 4) {
    break;         // 到 4 结束整个循环
  }
  console.log(i);  // 输出 0、1、3
}
```

> **理解思路**：`continue` 是"这一轮跳过，下一轮继续"；`break` 是"整个循环到此为止"。

---
## 四、函数
### 1. 什么是函数
函数是一段**可重复使用的代码块**：接收输入（参数），执行特定任务，并返回输出。

### 2. 声明语法
```js
function 函数名(参数1, 参数2, 参数3) {
  // 函数体：要执行的一段代码集合
  return 返回值;
}
```

- `function` 关键字开头，后面跟函数名
- 括号里填参数，多个参数用逗号隔开；没有参数可以不写
- 大括号里是函数体
- `return` 表示返回值；函数没有返回值时可以不写 `return`

### 3. 四种写法示例
#### （1）无参数、无返回值
```js
function hello() {
  console.log("Hello World");
}

hello();   // 必须调用函数才会执行
```

> 函数写完不会自动执行，需要用"函数名 + 括号"调用。

#### （2）有返回值
```js
function helloWithReturn() {
  return "Hello World";
}

// 返回的是字符串，不会直接打印；需要用变量接收，或直接打印
let a = helloWithReturn();
console.log(a);
// 也可以直接：console.log(helloWithReturn());
```

#### （3）有参数
```js
function helloWithParams(name) {
  console.log("Hello " + name);
}

helloWithParams("如花");   // 传入字符串 → Hello 如花
```

#### （4）有参数、有返回值
可以在上面基础上把 `console.log` 换成 `return`，自行练习。

---
## 五、作用域
作用域分为**全局作用域**和**局部作用域**。

| 作用域 | 变量声明位置 | 访问范围 |
|---|---|---|
| 全局作用域 | 函数外部声明的变量（全局变量） | 函数内外都能访问 |
| 局部作用域（函数作用域） | 函数内部声明的变量（局部变量） | 只能在函数内部访问，外部访问不到 |

示例：
```js
let globalVar = "全局变量";

function localVar() {
  let localVar = "局部变量";
  console.log(globalVar);   // 函数内可以访问全局变量
  console.log(localVar);    // 函数内访问局部变量
}

localVar();

console.log(globalVar);     // 正常：全局变量
// console.log(localVar);   // 报错：localVar is not defined，外部访问不到局部变量
```

> **理解思路**：函数像一个封闭房间，里面的变量只有房间里能看见；外面的全局变量，房间里也能拿得到。

---
## 六、所有来一个举例，可运行的哦
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>控制语句与函数练习</title>
</head>
<body>
  <script>
    // 条件判断
    let age = 19;
    if (age > 18) {
      console.log("已成年");
    } else {
      console.log("未成年");
    }

    // for 循环：打印 1 到 5
    for (let i = 1; i <= 5; i++) {
      console.log(i);
    }

    // 函数：带参数和返回值
    function greet(name) {
      return "Hello " + name;
    }
    console.log(greet("爱丽丝"));

    // 循环控制：遇到 3 跳过，遇到 5 结束
    for (let i = 1; i <= 7; i++) {
      if (i === 3) continue;
      if (i === 5) break;
      console.log(i);
    }
  </script>
</body>
</html>
```