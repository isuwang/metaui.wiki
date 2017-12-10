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