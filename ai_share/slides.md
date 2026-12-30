---
# try also 'default' to start simple
theme: default
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: 欢迎观看我的AI开发使用分享
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# duration of the presentation
duration: 35min
---

# AI 开发使用分享

秦凯

<div @click="$slidev.nav.next" class="mt-12 py-1" hover:bg="white op-10">
  下一页 <carbon:arrow-right />
</div>

<div class="abs-br m-6 text-xl">
  <button @click="$slidev.nav.openInEditor()" title="Open in Editor" class="slidev-icon-btn">
    <carbon:edit />
  </button>
  <a href="https://github.com/slidevjs/slidev" target="_blank" class="slidev-icon-btn">
    <carbon:logo-github />
  </a>
</div>

---
transition: fade-out
---

# 主要分享的是什么

<div mb-3>
<Link to="3">开发工具：Trae</Link>
</div>

<div mb-3>
<Link to="4">积分获取与积分消耗</Link>
</div>

<div mb-3>
<Link to="5">AI开发场景举例</Link>
</div>

<div mb-3>
<Link to="6">AI开发后道心是否稳固？</Link>
</div>

  



<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #2B90B6 10%, #2B90B6 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

<!--
Here is another comment.
-->

---
transition: slide-up
level: 3
---

# 开发工具: Trae


### 为什么使用它？
<v-click>

`免费 ❗`

</v-click>

<v-click>

`安装️友好☺️`

</v-click>


<v-click>

<div text-sm color-red >通过注册手机号获取积分</div> 

</v-click>


---
transition: slide-up
level: 4
---

# 积分获取与积分消耗

<v-clicks>

- Trae 的积分获取方式
  - 新用户注册送 `2000`
  - 邀请新人自己得`500`
  - 每日签到得`50`

- 邀请家人帮忙注册，拿到验证码

- 每轮跑的任务
  - 消耗大约在`100` ~ `150`之间
  
</v-clicks>


---
transition: fade
level: 5
layout: two-cols
---

# AI开发场景举例

<v-clicks w-85 >

- 建立自己代码模块结构，让 `模型` ``了解``代码风格

- 拿到设计图

- 进行 <span color-blue>模块拆分</span> 截图，不全塞给大模型
  
- 生成项目中风格代码，严格要求模型生成代码时必须 <span color-blue>声明注释</span>， 及头部文件说明在该文件中增加了什么功能

</v-clicks>


<style>
.slidev-vclick-hidden {
display: none;
}
</style>

<template v-slot:right >
 <img src="/img/cut.jpg" v-click="[3, 4]" />
<v-switch>
  <template #1>

##### 基类 ``BaseVueComponent``

```js {maxHeight:'300px'}
class BaseVueComponent {
  constructor() {}
  parse(obj) {
    // return JSON.parse(JSON.stringify(obj));
    return obj;
  }

static new(ops) {
return new this(ops);
}

// vue 的 template 模板 要 return 出去， 继承子类可覆盖直接编写改方法
baseHtml() {}

// vue 的配置项 可自行编辑 覆盖 父类方法原始构造
baseConfig() {
return {};
}

// 生成该组件的 vue 配置项例如 methods props data 等
baseOpt() {
let t = this.baseHtml();
let opt = {
template: t,
mixins: [this.baseConfig()],
};

    return opt;
}

// 得到最后符合 vue 规范的组件配置进行 dom 挂载
create() {
return this.baseOpt();
}
}

window.BaseVueComponent = BaseVueComponent;
window.BaseVueComonent = BaseVueComponent;

```    
  </template>

<template  #2>

##### 使用 ``BaseVueComponent``

```js {maxHeight:'300px'}
class GdsWriter extends BaseVueComponent {
  constructor() { super() }
  
  baseHtml() {
    return `
      <div class='gds_writer'>
        do somthing...
      </div>
    `
  }
}
// 暴露到全局
window.ui = window.ui || {}
window.ui.GdsWriter = GdsWriter

```

  </template>

<template  #3>

##### 在具体的页面使用 ``GdsWriter``

```js {maxHeight:'300px'}
class App  {
  constructor() {  }
  
  init() {
    new Vue({
      el: document.querySelector('.app'),
      components: {
        'gds-writer': window.ui.GdsWriter.new().create()
      },
    }) 
  }
  
  getHtml() {
    
    return `
      <div class='app'>
        <gds-writer></gds-writer>  
      </div>
    `
  }
}
// 暴露到全局
window.ui = window.ui || {}
window.ui.GdsWriter = GdsWriter

```

  </template>

  

</v-switch>

</template>


---
transition: fade
level: 6
---
# AI开发后道心是否稳固 🤔？

<v-clicks>

- <div text-sm color-gray> 生成页面后是否有对照设计图看对应 <span color="red" font-bold >细节</span> 地方?</div>
- <div text-sm color-gray> 生成风格代码后，生成的方法有没有很<span color="red" font-bold >啰嗦</span></div>
- <div text-sm color-gray> 是否真的<span color="green" font-bold >理解</span>代码意思</div>

</v-clicks>

---
transition: fade
level: 6
---

# 写在最后

<Msg />
