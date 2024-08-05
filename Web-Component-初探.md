> Web Component


## 什么是 Web Component？
基于 HTML、CSS、JavaScript 来封装组件

## Web Component 三个重要的概念

- Custom elements
- Shadow DOM
- HTML template

## 创建一个 Web Component

### 1. 创建一个 HTML template

```
<template id="custom-component-template">
  <style>
      .custom-form {
      box-shadow: inset;
      }
  </style>
  <div class="custom-form">
      <slot name="name"></slot>
      <slot name="id"></slot>
  </div>
</template>
```

### 2. 自定义元素 + shadow dom
  
```
class CustomComponent extends HTMLElement {
  constructor() {
    super();
    const template = document.getElementById("custom-component-template");
    const content = template.content;

    const shadowRoot = this.attachShadow({ mode: "open" });
    shadowRoot.appendChild(content.cloneNode(true));

    shadowRoot.querySelector(".custom-form").addEventListener("click", () => {
      console.log("click");
    })
  }

  connectedCallback() {
    // 元素被添加到页面后调用
    console.log("connected");
  }

  handleClick = (e) => {
    console.log("click::", e)
  }
}

customElements.define("custom-component", CustomComponent);
```

#### - 自定义元素 API

生命周期

- constructor。需要调用 super()
- connectedCallback。自定义元素添加到页面后调用
- disconnectedCallback。自定义元素从页面删除后调用
- adoptedCallback。自定义元素移动到新的地方后调用
- attributeChangedCallback。自定义元素属性发生变化后调用

注册：
```
customElements.define("custom-component", CustomComponent);
```

或者指定在某个元素中使用：
```
customElements.define("custom-component", CustomComponent, { extends: "p" });
```

在 HTML 中

```
<p is="custom-component"></p>

```


> ps: 定义自定义元素要在引用自定义元素之前

#### - this.attachShadow
  
创建一个内部的 shadow dom。将自定义元素的 DOM 树附加到元素上，并且对页面中运行的 Javascript 和 CSS 因此其内部结构。

一些术语：

- Shadow host。Shadow DOM 附加的 DOM，即常规的 DOM 元素
- Shadow tree。Shadow 树
- Shadow boundary。Shadow 树结束的地方，也是常规 dom 开始地方
- Shadow root。Shadow 树的根节点

浏览器已经实现了一些 shadow dom，比如我们的 input、video 等。

创建一个 shadow dom:

```
const shadow = host.attachShadow({ mode: "open" });
const span = document.createElement("span");
span.textContent = "I'm in the shadow DOM";
shadow.appendChild(span)
```

### 3. 使用

```
<custom-component id="custom-form">
  <p slot="name">name</p>
  <p slot="id">id</p>
</custom-component>
```


## 整体代码

```
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Web Components</title>
</head>

<body>

  <template id="custom-component-template">
    <style>
      .custom-form {
        box-shadow: inset;
      }
    </style>
    <div class="custom-form">
      <slot name="name"></slot>
      <slot name="id"></slot>
    </div>
  </template>

  <script src="./customComponents.js"></script>

  <custom-component id="custom-form">
    <p slot="name">name</p>
    <p slot="id">id</p>
  </custom-component>
</body>

</html>
```

customComponents.js 代码

```
class CustomComponent extends HTMLElement {
  constructor() {
    super();
    const template = document.getElementById("custom-component-template");
    const content = template.content;

    const shadowRoot = this.attachShadow({ mode: "open" });
    shadowRoot.appendChild(content.cloneNode(true));

    shadowRoot.querySelector(".custom-form").addEventListener("click", () => {
      console.log("click");
    })
  }

  connectedCallback() {
    // 元素被添加到页面后调用
    console.log("connected");
  }

  handleClick = (e) => {
    console.log("click::", e)
  }
}

customElements.define("custom-component", CustomComponent);
```