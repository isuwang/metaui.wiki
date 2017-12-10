### 1. 样式扩展
> ``<m2-form>`` 以及``<m2-crud-query>``中提供了样式扩展能力，你可以通过配置metadata.style属性了传入自定义的样式。

例如：
```javascript
metadata.style = `
  .container {
     grid-column-gap: 4%;
     grid-template-columns: 48% 48%;
  }
  .container__item {
     border: 1px dashed
   }
`;
```
> 这些组件默认使用CSS Grid Layout布局，你可以根据需要在``.container``类选择器中修改。你可以通过选择器，对``<m2-form>`` 和``<m2-crud-query>``的shadow dom中的任何元素进行样式修改。

### 2. m2-field显示扩展
> ``<m2-field>``组件在只读模式下，会查找metadata.render，如果该字段有值且是一个函数，组件内部会执行这个函数并传入组件的``context``属性值作为参数，并把函数返回值作为显示内容，渲染到shadow dom中。render函数除了返回字符串，也可以返回一个HTMLElement。
例如：
```javascript
// return string
metadata.render = ({name}) =>  `<div style="color:blue">${name}</div>`;

// return HTMLElement
metadata.render = ({id, taskNo}) => {
  const aTag = document.createElement("a");
  aTag.href = "javascript:void(0)";
  aTag.onclick = (e) => {
    // do something here
  };
  aTag.innerHTML = taskNo;
  return aTag;
}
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