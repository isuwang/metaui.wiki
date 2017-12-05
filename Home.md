## MetaUI介绍 ( Introduce )
> 
- 是什么？—— MetaUI是一个基于元数据的前端框架，它是在Polymer2.0之上开发， 能够通过配置元数据，快速开发前端页面。
- 为什么？—— 曾经无数次给公司的运营系统开发不同的数据页面。但是这些界面大部分无外乎一个查询条件栏，接着是查询和重置条件的按钮，接下来是查询结果（以表格显示），然后每一行数据都会定义有不同的操作按钮，对应不同的操作，点击按钮，要么是弹窗对数据进行编辑保存操作，要么直接提交表单。来来回回都是做这些的重复性的工作，更重要是耗时。那么为什么不能设计出一个框架，通过配置元数据的形式，自动就把这种类型的页面自动完成呢？然后把剩下的时间放在差异点的实现上。甚至如果使用足够简单的话，即使是非开发人员也能通过培训，迅速搭建出界面原型，岂不很有意思？
- 怎么样？—— 且继续往下看。

## MetaUI安装  ( Install ) 
- 安装bower See: https://github.com/bower/bower
- 安装MetaUI
```
bower install metaui
```
或者
```
bower install git://github.com/isuwang/metaui.git
```
## 开始使用MetaUI （Get Started）
> MetaUI是一个基于Polymer的框架，所以你读到这里的时候，我已经默许你了解过[Polymer](https://www.polymer-project.org)，并且也知道[``polymer-cli``](https://www.polymer-project.org/2.0/docs/tools/polymer-cli)如何使用。

那么接下来，我们通过polymer-cli脚手架快速搭建一个polymer工程，并开始使用MetaUI。

#### 1. 首先创建一个目录，目录名叫``metaui-demo``
```bash
mkdir metaui-demo && cd metaui-demo
```
#### 2. 初始化Polymer工程
```
polymer init
```
选择``polymer-2-application``选项，然后按照提示输入。
如图： 
![IMAGE](https://ws4.sinaimg.cn/large/006tNc79gy1fludehbpt4j30fi0860tp.jpg)

#### 3. 安装metaui
```
bower install --save git://github.com/isuwang/metaui.git
```
#### 4. 启动应用
```
polymer serve
```
然后复制输出的url到浏览器打开，我这里的url是``http://127.0.0.1:8081/components/metaui-demo/``。

如图：
![x](https://ws4.sinaimg.cn/large/006tNc79gy1flufuolf39j30es02c0t0.jpg)

你的浏览器中能看到``Hello metaui-demo!``吗？看不到的话，别问我为什么。

#### 5. 接下来划重点（敲黑板）
```
vi src/metaui-demo/metaui-demo.html
```
引入metaui中的m2-crud组件
```
<link rel="import" href="../../bower_components/metaui/m2-crud.html">
```
在``<template>``中声明``<m2-crud>``
```
<m2-crud metadata="{{metadata}}"></m2-crud>
```
初始化metadata属性
```js
static get properties() {
        return {
          metadata: {
            type: Object,
            value: {
              query: {
                formUrl: "/query.do",
                fields: [ { name: "username", label: "用户名", editable: true, visible: true } ]
              },
              result: {
                grids: [
                  { name: "username", label: "用户名" },
                  { name: "phone", label: "联系电话" },
                  { name: "address", label: "联系地址" },
                  { metaType: {type: "ACTION"}, name: "actions", label: "操作" }
                ]
              }
            }
          }
        };
      }
```
刷新一下网页，duang! duang! duang! 
![xxx](https://ws2.sinaimg.cn/large/006tKfTcgy1flvhmiafaaj30wl0eo75i.jpg)
> Opps！看到了错误警告（我开始慌了~，是不是我又~做错了什么？）--不要慌，弹出层的错误提示暂时无需搭理，因为组件加载后会自动根据metadata中配置的``query.formUrl``进行查询，但是你懂的，我们*还没有提供接口服务支持*。
#### 6. 到此，一个简单的元数据组件已经跑起来了。


## 元数据到界面的来龙去脉 （How it works）
先来两张图来窥探一下MetaUI的结构：

主页：
![xx](https://ws3.sinaimg.cn/large/006tKfTcgy1flve4wdelzj30rs08bgnj.jpg)

弹窗：
![bb](https://ws2.sinaimg.cn/large/006tKfTcgy1flvf1l1burj30va0i6tb5.jpg)

> MetaUI的结构还是比较简单的，看蓝字上可以找到每个元数据配置对应的界面元素。

## 元数据的详细定义 (Metadata Definitions)
> MetaUI中提供了 ``<m2-crud>``、``<m2-grid>``、``<m2-crud-query>``、``<m2-action>``、``<m2-form>``、``<m2-field>`` 6个基础元数据组件。


### ``<m2-crud>`` => DomainMeta/CrudMeta
[Demo & API Doc](https://www.webcomponents.org/element/isuwang/metaui/elements/m2-crud)
Simple demo： 
```javascript
<m2-crud metadata="{{metadata}}"></m2-crud>

metadata = {
  query: {
    formUrl: "/query.do",
      fields: [
        {
          name: "username",
          label: "用户名",
          editable: true,
          visible: true
        }
      ]
  },
  actions: {
    "record-edit": {
      actionId: "record-edit",
      actionName: "Edit",
      operType: 1,
      formMeta: {
        formUrl: "/url-to-send-form",
        confirm: "Sure to submit?",
        fields: [
          {
            name: "name",
            label: "Name"
          },
          {
            name: "phone",
            label: "Phone"
          },
        ],
      }
    }
  },
  result: {
    grids: [
     {
        name: "username",
        label: "用户名"
      },
      {
        name: "phone",
        label: "联系电话"
      }
    ]
  }  
}
```
|字段名|类型|Required|描述|
|:--|:--|:--|:--|
|query|FormMeta|是|表格数据请求表单的元数据|
|actions|``array.<ActionMeta>``|是|针对domain上的操作元数据
|result|GridMeta|是|表格的元数据|

### ``<m2-grid>`` =>  GridMeta
[Demo & API Doc](https://www.webcomponents.org/element/isuwang/metaui/elements/m2-grid)
```javascript
<m2-grid metadata="{{metadata}}" value="{{value}}"></m2-crud>

metadata = {
  title: "I am the title!",
    grids: [
      { name: "name", label: "Name" },
      { name: "phone", label: "Phone" },
      { metaType: {type: "ACTION"}, name: "actions", label: "Actions", }
    ],
    actions: {
      "action-1": {
        actionId: "action-1",
        actionName: "Action1",
        group:"GROUP",
        operType: 1,
        formMeta: {
          formUrl: "/url-to-send-form",
          confirm: "Sure to submit?",
          fields: [
            { name: "name", label: "Name" },
            { name: "phone", label: "Phone" },
          ]
        }
      },
      "action-2": {
        actionId: "action-2",
        actionName: "Action2",
        group:"GROUP",
        operType: 2,
        formMeta: {
          title: "Dialog Title",
          formUrl: "/url-to-send-form",
          confirm: "Sure to submit?",
          fields: [
            { name: "name", label: "Name", visible: true, editable: true },
            { name: "phone", label: "Phone", visible: true, editable: true },
          ]
        }
      }
    },
    style: `
        .grid-column {font-size: 16px;}
      `
};
value = [
  {
    name: "foo",
    phone: "10086",
    actions: ["action-1", "action-2"]
  },
  {
    name: "foo1",
    phone: "10086",
    actions: ["action-1"]
  }
];
```
|字段名|类型|Required|描述|
|:--|:--|:--|:--|
|grids|``array.<FieldMeta>``|是|表格单元格元数据|
|actions|``map.<string, ActionMeta>``|是|操作集|
|title|string|否|表格标题|
|editable|boolean|否|是否可编辑|

### ``<m2-action>`` => ActionMeta
[Demo & API Doc](https://www.webcomponents.org/element/isuwang/metaui/elements/m2-action)
Simple demo:
```javascript
<m2-action metadata="{{metadata}}" context="{{context}}"></m2-action>

metadata = {
  actionId: "record-add",
  actionName: "添加记录",
  operType: 1,
  formMeta: {
    formUrl: "/url-to-send-form",
    confirm: "Sure to submit?",
    fields: [
      {
        name: "name",
        label:"Name"
      },
      {
        name: "phone",
        label:"Phone"
      }
    ]
  }
};
context = {
  name: "foo",
  phone: "10086"
}
```

|字段名|类型|Required|描述|
|:--|:--|:--|:--|
|actionId|string|是|操作的唯一标识|
|actionName|string|是|操作名，如 “收货”
|group|string|否|操作组，如 “更多”
|operType|number|是|操作类型，1：表单，2.弹窗
|formMeta|FormMeta|是|表单meta
|modelSrc|string|否|弹窗的model请求url
|modelQueryParams|``array.<string>``|否|弹窗的model请求参数字段名，如 ["id", "name"]
|customAction|Function|否|自定义按钮动作，声明了该字段后，会忽略默认的按钮动作

### ``<m2-form>`` => FormMeta
[Demo & API Doc](https://www.webcomponents.org/element/isuwang/metaui/elements/m2-form)
Simple demo:
```javascript
<m2-form metadata="{{metadata}}" context="{{context}}"></m2-form>

metadata = {
  formUrl: "/url-to-send-form",
  title: "我是标题",
  confirm: "Sure to submit?",
  fields: [
    {
      name: "name",
      label: "姓名",
      required: true,
      editable: true,
      visible: true
    },
    {
      name: "phone",
      label: "电话",
      required: true,
      editable: true,
      visible: true
    }
  ],
  style: `
    .container {
       grid-column-gap: 4%;
       grid-template-columns: 48% 48%;
    }
    .container__item {
       border: 1px dashed
     }
  `,
};
context = {
  name: "foo",
  phone: "10086"
}
```
|字段名|类型|Required|描述|
|:--|:--|:--|:--|
|title|string|是|表单头|
|formUrl|string|是|表单提交的url|
|fields|array.<FieldMeta>|是|字段元数据|
|confirm|string|否|表单提交前确认提示|
|hideSubmitBtn|boolean|否|是否禁用提交按钮|
|responseHandleAs|string|否|请求返回实体处理：text,json,blob,arrayBuffer, formData|
|sendAsSearchParams|boolean|否|请求是否以 URLSearchParams 格式发送
|style|string|否|组件自定义样式|

### ``<m2-crud-query>`` => 阉割的FormMeta 
[Demo & API Doc](https://www.webcomponents.org/element/isuwang/metaui/elements/m2-crud-query)
```javascript
<m2-crud-query metadata="{{metadata}}" query-after-reset></m2-crud-query>

metadata = {
  formUrl: "/url-to-send-form",
  fields: [
    {
      name: "name",
      label: "姓名",
      required: true,
      editable: true,
      visible: true
    },
    {
      name: "phone",
      label: "电话",
      required: true,
      editable: true,
      visible: true
    }
  ],
  noPaging: true
}
```
|字段名|类型|Required|描述|
|:--|:--|:--|:--|
|fields|array.<FieldMeta>|是|字段元数据|
|noPaging|boolean|否|是否取消分页|
### ``<m2-field>`` => FieldMeta
[Demo & API Doc](https://www.webcomponents.org/element/isuwang/metaui/elements/m2-field)
```javascript
<m2-field metadata="{{metadata}}" context="{{context}}"></m2-field>

metadata = {
  name: "sex",
  label: "Please select your sex: ",
  element: "m2-select-list",
  required: true,
  candidates: [
    { label: "Male", value: "1" },
    { label: "Female", value: "2" }
  ],
  candidateLabel: "label",
  candidateValue: "value",
  render: (model) => `<div style="color:blue">${model.name}</div>`
};
context = {
  name: "foo",
  phone: "10086",
  sex: 1
}
```

|字段名|类型|Required|描述|
|:--|:--|:--|:--|
|name|string|是|字段名，如“orderNo”
|label|string|是|字段名，如“订单号”，缺省值：name字段的值
|require|boolean|否|是否必填，缺省值：false
|mutil|boolean|否|是否多选，缺省值：false
|editable|boolean|否| 是否可编辑，缺省值：false
|validate| boolean|否| 是否需要校验，缺省值：false
|visible| boolean|否| 界面是否可见，仅对表单中的字段有效，缺省值：false
|disabled|boolean|否|是否禁用组件，缺省值：false
|element|string|否|ui元素，缺省时，提供默认ui：m2-text
|format|string|否| 显示格式，用于日期显示，如“yyyy-MM-dd”
|length|number|否 | 字符长度
|maxLength|number|否| string允许的最大长度
|minLength|number|否 | string允许的最小长度
|regexp|string|否|正则匹配
|prompt|string|否|校验失败时的提示语，如“请输入备注”
|min|number|否|数字最小值
|max|number|否|数字最大值
|placeholder|string|否| placeholder
|candidates|string|否| 候选值，下拉选项中的值，json串，如 "[{value: 1,label: '男'}, {value: 2,label: '女'}]"
|candidateLabel|string|否|组件显示字段名，针对下拉组件、radio-group组件等，“label”
|candidateValue|string|否| 组件值字段名，针对下拉组件、radio-group组件等，“value”
|srcKey|string|否|当一个字段的值是来源于另外一个字段，则通过srcKey配置值来源字段的字段名，如 "id"
|metaType|MetaType或string|否|元数据类型，如果缺少metaType，默认渲染的组件是<m2-text>；在表格元数据中定义操作列时，可以省略操作的元数据，如 metaType:"ACTION" [See h2-grid](#/elements/h2-grid)|
|render|Function(Closure)|否|只读模式下会执行此闭包生成显示内容

MetaType定义
|字段名|类型|Required|描述|
|:--|:--|:--|:--|
|type|string|是|数据类型：BOOLEAN、BYTE、SHORT、INTEGER、LONG、DOUBLE、STRING、LIST、MAP、SET、STRUCT、ACTION|
|metadata|object|是| 如果type是list，map，set中的一种，则metadata是这些嵌套类型的元数据|
## 扩展点 (Extensions)
### 1. 样式扩展
> ``<m2-form>`` 以及``<m2-crud-query>``中提供了样式扩展能力，你可以通过配置metadata.style属性了传入自定义的样式。

例如：
```javascript
metadata.stype = `
  .container {
     grid-column-gap: 4%;
     grid-template-columns: 48% 48%;
  }
  .container__item {
     border: 1px dashed
   }
`;
```
> 这些组件默认使用Css Grid Layout布局，你可以根据需要在``.container``类选择器中修改。你可以通过选择器，对``<m2-form>`` 和``<m2-crud-query>``的shadow dom中的任何元素进行样式修改。

### 2. m2-field显示扩展
> ``<m2-field>``组件在只读模式下，会查找metadata.render，如果该字段有值且是一个函数，组件内部会执行这个函数并传入组件的``context``属性值作为参数，并把函数返回值作为显示内容，渲染到shadow dom中。
例如：
```javascript
metadata.render = ({name}) =>  `<div style="color:blue">${name}</div>`;
```

### 3. m2-action 自定义点击操作扩展
> ``<m2-action> ``默认的点击操作是弹窗或者提交表单，但是你可以metadata.customAction字段传入函数来覆盖默认的行为。customAction函数执行时会传入当前``m2-action``中的``context``属性值作为参数。
```javascript
metadata.customAction = (context) => {
  console.log(context.name);
}
```

### 4. 扩展查询条件
> ``m2-crud-query``组件中定义了一个slot插槽，允许你通过light dom的形式定义额外的查询条件。
```javascript
<m2-crud-query metadata="{{metadata}}">
  <div slot="ext-condition">
    <o-status-select label="状态" on-status-selected="onStatusSelect"></o-status-select>
  </div>
</m2-crud-query>

onStatusSelect(e) {
  e.target.dispatchEvent(
    new CustomEvent('query-domain', 
      {
       // e.detail的值是组件中返回的状态值，比如 {status: 1}
        detail: e.detail,  
        composed: true, 
        bubbles: true
      }
    )
  );
}
```
> ``<m2-crud-query>``内部监听了``query-domain``事件，并且会把通过e.detail传递过来的字段作为请求参数的一部分，发起查询请求。另外需要注意dispatch事件的元素必须是绑定到slot中的元素（上例中可以是``div[slot=ext-condition]``或``o-status-select``）。

### 5. 组件扩展
> ``m2-field``组件只是一个壳，内部会首先判断 ``metadata.element``是否指定了组件名，如果有，创建改组件，并添加到shadow dom 中，否则判断metadata.metaType的值: 
```javascript
switch (metaType) {
  case "ACTION":
    return "m2-action";
  case "FORM":
    return "m2-form";
  case "GRID":
    return "m2-grid";
  default:
    return "m2-text";
}
```
> 匹配不上时默认渲染出``<m2-text>``。

你可以定义你的组件，并在metadata.element中指定该组件名。
自定义组件时，你需要遵循以下规定：
1. 组件需要提供value属性，来指定组件的值。而且value属性需要声明``notify: true``。
2. 组件需要提供validate()方法，返回一个布尔值，用来检测组件中的值是否合法。
3. 你可以直接继承 ``M2WidgetBase父类``（/bower_components/metaui/widgets/m2-widget-base.html， M2WidgetBase提供了value的定义以及validate()的默认实现。

参考例子：
```html
<link rel="import" href="../bower_components/metaui/widgets/m2-widget-base.html">
<link rel="import" href="../bower_components/paper-input/paper-input.html">
<dom-module id="your-widget-name">
  <template>
    <paper-input
      id="input"
      always-float-label
      value="{{ value }}"
      label="[[ metadata.label ]]"
      auto-validate
      required="[[ metadata.required]]"
      error-message="[[ metadata.prompt ]]"
      min="[[ metadata.min ]]"
      minlength="[[ metadata.minLength ]]"
      max="[[ metadata.max ]]"
      maxlength="[[ metadata.maxLength ]]"
      pattern="[[ metadata.regexp ]]"
      readonly="[[ !metadata.editable ]]">
      </paper-input>
  </template>
  <script>
  class YourWidget extends M2WidgetBase {
    static get is() {
      return "your-widget-name";
    }
    /**
     * Before a form being submitted, validate() will be called automatically to check if the value is legal.
     * You can override it if needed.
     */
    validate() {
      // return this.$.input.validate();
      return true;
    }
    // more methods here
  }
  window.customElements.define(YourWidget.is, YourWidget);
  </script>
</dom-module>
```
>  ``m2-field``中的 ``context`` 属性值也会自动绑定到自定义组件内部。

### 6. 数据相互感知能力
> 在``m2-form``组件像是一个``m2-field``容器，所有的``m2-field``会共享``m2-form``中context属性值，任何一个m2-field中的value发生变化，会同步到context属性上，而且在任何一个``m2-field``中你可以监听另外一个``m2-field``值的变化。看下面例子：

```javascript
metadata = {
  formUrl: "/url-to-send-form",
  title: "Form Title",
  confirm: "Sure to submit?",
  fields: [
    {
      name: "bar",
      label: "bar",
      required: true,
      editable: true,
      visible: true
    },
    {
      name: "foo",
      label: "foo",
      required: true,
      editable: true,
      visible: true,
      onAttached: (fieldEle, formEle) => {
        formEle.watch(['bar'], ({bar}, whoChange) => {
          console.log(whoChange);
          fieldEle.style = bar.length > 4 ?
              'background:red;' : 'background:green;'
  
        });
      }
    }
  ]
}
```
重点看看``metadata.fields[1].onAttached``：
```javascript
onAttached: (fieldEle, formEle) => {
  /**
   * ['bar'] 订阅bar字段的变化
   * ({bar}, whoChange) => {...}  回调函数，入参是m2-field对应的context， 以及值发生变化的字段名。
   */
  formEle.watch(['bar'], ({bar}, whoChange) => {
    console.log(whoChange);   // "bar"
    fieldEle.style = bar.length > 4 ?
        'background:red;' : 'background:green;'
  });
  
}
```
> 这里在 ``foo`` 的字段上，订阅了``bar``字段值的变化。当foo字段对应的 ``m2-field`` 被依附到m2-form的shadow dom时，``onAttached`` 函数会被调用来初始化订阅，通过m2-form内部的 ``watch()`` 方法来完成订阅。``bar`` 字段的值一旦变化，传入 ``watch()`` 方法的回调就会执行。因此在此回调函数里面，你可以定义实现一些功能，比如根据bar值来调整foo字段所在的 ``m2-field`` 的样式，等等。

### 元数据开发介绍
通过前文介绍，相信你已经初步了解如何使用元数据快速搭建一个界面，接下来，我们进一步了解一些使用技巧与要点。
![](http://upload.ouliu.net/i/201712051014178cl6o.png)
#### 一、如何快速生成上图所示界面？
```
<m2-crud metadata="{{metadata}}"></m2-crud>
metadata = {
  query: {
    formUrl: "/query.do",
      fields: [
        {
          name: "taskNo",
          label: "任务编号",
          editable: true,
          visible: true
        }，
       {
          name: "comapnyName",
          label: "公司",
          editable: true,
          visible: true
        }
       {
          name: "type",
          label: "任务类型",
          editable: true,
          visible: true
        }，
            ...
      ]
  },
  actions: {
    "record-edit": {
      actionId: "record-add",
      actionName: "新增任务",
      operType: 1,
      formMeta: {
        formUrl: "/url-to-send-form",
        confirm: "Sure to submit?",
        fields: [
          {
            name: "name",
            label: "Name"
          },
          {
            name: "phone",
            label: "Phone"
          },
        ],
      }
    }
  },
  result: {
    actions:{
      actionId: "record-edit",
      actionName: "编辑",
      operType: 1,
      formMeta: {
        formUrl: "/url-to-send-form",
        confirm: "Sure to submit?",
        fields: [
          {
            name: "name",
            label: "Name"
          },
          {
            name: "phone",
            label: "Phone"
          },
        ],
      }
    }
  }
    grids: [
     {
        name: "taskNo",
        label: "任务编号"
      },
      {
        name: "conmanyName",
        label: "公司名称"
      }，
      {
        name:"subject",
        label:"主题"
      },
      ...
    ]
  } 
}
```
duang!duang!!duang!!!一个具有查询、新增、编辑、翻页功能的CRUD页面就生成了。是不是很简单？
#### 二、生成功能按钮注意项
查看上图界面可知，页面上功能按钮可分为三类：
1、查询/重置。
这一类按钮自动生成，无需另外配置。
2、form-button
如“新增任务”按钮，这一类按钮排版在grid表格外边，需额外配置才会生成。
配置方式：
```
actions: {
    "record-edit": {
      actionId: "record-add",
      actionName: "新增任务",
      operType: 1,
      formMeta: {
        formUrl: "/url-to-send-form",
        confirm: "Sure to submit?",
        fields: [
          {
            name: "name",
            label: "Name"
          },
          {
            name: "phone",
            label: "Phone"
          },
        ],
      }
    }
  }
```
3、grid-button
如“编辑”按钮，这一类按钮排版在grid表格里面，分别对应着grid表格的每一行数据。这一类按钮同样需要额外配置才会生成，配置方式同from-button。
**注：**
grid-button与form-button虽然配置方式一样，但配置的位置不同。from-button配置的actions，与query、result为同一层级；grid-button配置的actions则必须配置在result的下一个层级里面；actionId在一个页面中唯一存在，切记不要命名相同。

#### 三、页面样式调整
元数据生成的页面都会有默认布局样式，但你也可以根据需要，另外使用样式调整。下面提供两样式调整demo以供参考:

调整查询条件（注1）样式：
```
metadata.query.style = `
    .conditions {
        grid-row-gap: 10px;
        grid-column-gap: 30px;
        grid-template-columns: 19% 19% 19% 19% auto;
    }
    #m2-crud-query-comapnyName-editor {
         grid-row-start: 2;
         grid-column-start: 1
    }
`
```
调整“编辑”弹出框页面样式：
```
metadata.result.actions['record-add'].formMeta.style =
    `
        .container {
                grid-template-columns: 30% 30%;
                grid-template-rows: 25% 25% 25% auto;
                grid-column-gap: 10%;
                grid-row-gap: 30px;
        }
        
    `;
```
#### 四、grid表格数据预处理
grid表格只是对服务返回数据的显示，但有时候却需要先对数据进行预处理再做显示。如标注3，服务返回123这样的数据，直接显示在grid表格中并不符合需求，需要对它做一个预处理（转换）后再显示（如标注2）。元数据提供一个render属性支持函数传入对数据进行预处理。
```
metadata.result.grids.forEach(item => {
  if (item.name == "status") {
    item.render = (model) => {
      switch (model.status) {
        case 1:
          return "待处理";
          break;
        case 2:
          return "处理中";
          break;
        case 3:
          return "已处理";
          break;
        case 4:
          return "无需处理";
          break;
      }
    }
  }
})
```

## 工具 (Tools)
### 结合``isuwang-soa``
### 依赖``dapeng-metaui-servlet``来部署元数据查询服务
### 元数据增删改查工具
### 使用mock来模拟数据