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