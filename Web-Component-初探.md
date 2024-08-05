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
  
创建一个内部的 shadow dom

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