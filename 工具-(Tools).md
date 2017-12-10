### 结合``isuwang-soa``
> 各位看官已经见识到单独使用``MetaUI``的威力，但是随着开发的界面越来越多，很多重复性的配置难免会带来一些枯燥感。接下来，我们结合 [isuwang-soa](https://github.com/isuwang/isuwang-soa )，江湖人称``dapeng框架``，以及[meta-constructor](https://www.webcomponents.org/element/isuwang/metaui/elements/meta-constructor)，带来更快速的开发体验。
&nbsp;
``isuwang-soa``是一个SOA框架，具体的使用不在这里介绍，请移步 ``https://github.com/isuwang/isuwang-soa``。

接下来，我们开始编写IDL（接口定义语言），这个过程我们通过编写Thrift文件来完成。
先看一个简单的例子：

```java
  TaskAdminService {
    /**
     * 根据条件查询任务
     */
    task_domain.TTaskResponse findTasks(task_domain.TTaskRequest request)
    (m.form.url="/task/taskadmin/findTasks.do")

    /**
     * 新建任务
     */
    void createTask(task_domain.TCreateTaskRequest request)
    (m.form.url="/task/taskadmin/createTask.do",m.type="domain-action",m.id="task_add",
         m.name="新增任务", m.operType="2", m.form.title="新增任务")
    /**
     * 修改任务
     */
    void updateTask(task_domain.TUpdateTaskRequest request)
    (m.form.url="/task/taskadmin/updateTask.do",m.type="entity-action",m.id="task_update",
     m.name="编辑任务", m.operType="2", m.form.title="编辑任务")
    
    /**
     * 删除任务
     */
    void deleteTask(i32 id)
    (m.form.url="/task/taskadmin/deleteTask.do",m.type="entity-action",m.id="task_delete",
     m.name="删除", m.operType="1", m.form.title="删除",m.form.confirm="确定删除？",m.form.sendAsSearchParams = "true")
  }
```
> ``dapeng``内嵌了对thrift文件的解析，通过``dapeng-code-generator插件``可以基于thrift文件生成接口以及实体的代码，另外还会生成一组描述每个服务以及服务相关实体元信息的xml文件，诸如``(m.form.url="/task/taskadmin/findTasks.do")``这类的注释也会解析到xml文件中。这个xml文件，将会是MetaUI的数据来源，我们稍后会介绍。

现在先来介绍一下对thrift注释所做的扩展：

|注释key|对应元数据字段|取值|描述
|:----|:----|:---|:----|
|m.type||domain-action, entity-action|domain-action：domain作用域的操作，比如添加记录，entity-action：实体作用域的操作，比如删除或修改一个记录|
| m.id |ActionMeta.actionId|默认值：方法名称|操作id，建议跟权限名相同
| m.name |ActionMeta.actionName||操作名称
|m.operType|ActionMeta.operType|"1" 或 "2" |"1"：直接表单提交，"2"：弹窗
|m.modelSrc|ActionMeta.modelSrc||
|m.group|ActionMeta.group||操作分组
|m.form.confirm|FormMeta.confirm||表单提交前的确认提示|
| m.form.title |FormMeta.title||表单页面的标题|
| m.form.url |FormMeta.url||表单提交的url，与前端controller对应|
|m.form.hideSubmitBtn|Form.hideSubmitBtn|"true" or "false"，缺省值："false"|表单中是否隐藏默认的保存按钮
|m.form.sendAsSearchParams|FormMeta.sendAsSearchParams|"true" or "false"，缺省值："false"|请求是否以 URLSearchParams 格式发送

看一个Struct上添加注释的例子：
```java
struct TTaskRequest {
    1: base_model.TPageRequest pageRequest

    2: optional string taskNo (m.label="任务编号", ... ),
    
    3: optional i32 taskId (m.srcKey="id", m.visible="false",...)
    
    4: ...
}    
```
> 在实体字段上配置的注释，key跟FieleMeta上的字段是完全一致的。

你也可以直接在接口入参后面添加注释，下面是一个简单的例子，但是这个例子有点为了举例而举例的嫌疑，因为直接把参数名改为 ``id`` 就可以避免 ``m.srcKey="id"`` 的配置了。
```java
TaskAdminService {
  // ... 
  void deleteTask(i32 taskId (m.srcKey="id"))
  (m.form.url="...", ...)
  // ...
}
```

> 刚才我们讲到服务的元数据会解析到一个xml文件中，该文件以 ``服务的namespace+名字`` 命名，如 ``com.isuwang.soa.task.service.TaskAdminService.xml`` 。

我们依稀记得MetaUI元数据的配置字段可远不止这些，但是先不着急，通过下图，我希望能够让你对MetaUI跟Thrift配置的关系有一个更清晰的认识。
![图在这]()

实体(Struct)的每个字段对应的是一个``<m2-field/>``，FieldMeta的信息会在数据库中配置。
```sql
DROP DATABASE IF EXISTS metadb;
CREATE DATABASE IF NOT EXISTS metadb DEFAULT CHARSET utf8 COLLATE utf8_general_ci;

DROP TABLE IF EXISTS `metadb`.`fields`;

CREATE TABLE `fields` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `struct_name` varchar(200) NOT NULL COMMENT '实体名',
  `name` varchar(50) NOT NULL COMMENT '字段名，如"orderNo"',
  `element` varchar(50) DEFAULT NULL COMMENT '替换元素，如 "paper-input" ',
  `label` varchar(50) NOT NULL COMMENT '字段名，如"订单号"',
  `required` smallint(1) NOT NULL DEFAULT '0' COMMENT '是否必填 1: 是 0：否',
  `multi` smallint(1) NOT NULL DEFAULT '0' COMMENT '是否多选  1: 是 0：否',
  `format` varchar(50) DEFAULT NULL COMMENT '显示格式，用于日期显示，如“yyyy-MM-dd”',
  `editable` smallint(1) NOT NULL DEFAULT '0' COMMENT '是否可编辑  1: 是 0：否',
  `validate` smallint(1) NOT NULL DEFAULT '0' COMMENT '前是否需要校验， 1: 是 0：否',
  `length` int(11) DEFAULT NULL COMMENT '字符允许长度',
  `max_length` int(11) DEFAULT NULL COMMENT '允许最大长度',
  `min_length` int(11) DEFAULT NULL COMMENT '允许最小长度',
  `regexp` varchar(50) DEFAULT NULL COMMENT '正则匹配',
  `prompt` varchar(50) DEFAULT NULL COMMENT '校验失败时的提示语，如“请输入备注”',
  `min` int(11) DEFAULT NULL COMMENT '数字最小值',
  `max` int(11) DEFAULT NULL COMMENT '数字最大值',
  `candidates` varchar(1000) DEFAULT NULL COMMENT '下拉选项中的值，json串，如 [{value:1,label:"男"},{value:2,label:"女"}]',
  `candidate_label` varchar(50) DEFAULT NULL COMMENT '组件显示字段名，针对下拉组件、radio-group组件等，“label”',
  `candidate_value` varchar(50) DEFAULT NULL COMMENT '组件值字段名，针对下拉组件、radio-group组件等，“value”',
  `placeholder` varchar(50) DEFAULT NULL COMMENT 'placeholder',
  `src_key` varchar(50) DEFAULT NULL COMMENT '源字段名',
  `visible` smallint(1) NOT NULL DEFAULT '1' COMMENT '界面是否可见 1: 是 0：否',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) DEFAULT NULL,
  `updated_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `updated_by` int(11) DEFAULT NULL,
  `disabled` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `field_unique` (`struct_name`,`name`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='字段元数据';
```
看一个插入语句的例子：
```sql
INSERT INTO metadb.fields (struct_name, name, element, label, required, multi, format, editable, validate, length, max_length, min_length, `regexp`, prompt, min, max, candidates, candidate_label, candidate_value, placeholder, src_key, visible, created_at, created_by, updated_at, updated_by, disabled) VALUES ('com.isuwang.soa.task.domain.TTaskRequest', 'taskNo', 'm2-task-picker', '任务编号', 0, 0, null, 1, 0, null, null, null, null, null, null, null, null, null, null, null, null, 1, '2017-11-09 17:51:03', null, '2017-11-23 18:08:04', null, null);
```
> 你应该注意到了，thrift文件和数据库中都可以配置FieldMeta字段的值，比如在上面例子中taskId配置了 `` m.visible="false"`` ，同时 ``metadb.fields表`` 中的 ``name="taskId"`` 的记录中 ``visible`` 字段的值是1 (会转换成true)，那么谁的优先级更高呢？这取决于你如何解析他们。MetaUI提供了一个工具，在utils目录下的 ``<meta-constructor />``，它把thrift跟数据库中定义的元数据，组装成MetaUI组件认识的结构。__``<meta-constructor />``处理元数据时，thrift上定义的FieldMeta字段值优先级更高__。待会会详细介绍 ``<meta-constructor />`` 。

### 依赖``dapeng-metaui-servlet`` 来部署元数据查询服务
> ``dapeng-metaui-servlet`` 是一个简单的servlet，servlet会从请求参数中读取 ``serviceName`` 和 ``version`` ，然后通过反射的方式查找到服务元数据的xml文件，解析xml文件，从中获取到跟改service相关的实体信息，到 ``metadb.fields表`` 中查询相关的元数据记录，xml会装换成json，跟元数据记录一并返回。

#### 1. 在前端工程中添加maven依赖（有点理所当然，我默认了你的是maven工程）
```xml
<dependency>
    <groupId>com.isuwang</groupId>
    <artifactId>dapeng-metaui-servlet</artifactId>
    <version>1.0.2</version>
</dependency>
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>5.1.25</version>
</dependency>
```
#### 2. 前端服务 ``web.xml`` 中配置servlet
```xml
<servlet>
    <servlet-name>metadataServlet</servlet-name>
    <servlet-class>com.isuwang.dapeng.metadata.servlet.MetadataServlet</servlet-class>
    <init-param>
        <param-name>driverClassName</param-name>
        <param-value>com.mysql.jdbc.Driver</param-value>
    </init-param>
</servlet>
<servlet-mapping>
    <servlet-name>metadataServlet</servlet-name>
    <url-pattern>/dapeng/metadata</url-pattern>
</servlet-mapping>
```
#### 3. 在resource目录下添加 ``init.properties`` 配置文件，写入以下内容并修改数据库配置
```
DB_METADB_URL=jdbc:mysql://127.0.0.1:3306/metadb?useUnicode=true&characterEncoding=utf8
DB_METADB_USER=your-db-username
DB_METADB_PASSWD=your-db-password
```
> 也可以设置系统的环境变量，如：
![此处输入图片的描述](https://ws2.sinaimg.cn/large/006tKfTcgy1fkwxtqlzpvj30ir033q3e.jpg)
设置环境变量后，会优先读取环境变量的值。

这里是一个请求的例子：
```javascript
fetch("/dapeng/metadata?serviceName=com.isuwang.soa.task.service.TaskAdminService&version=1.0.0", {method:"POST",credentials:"include"})
```
返回的结果：
```javascript
{ 
  fieldsInStruct: {
    com.isuwang.soa.task.domain.TTaskRequest: [...],
    ...
  },
  serviceMeta: {
    enumDefinitions: [],
    meta: {version: "1.0.0", timeout: 30000},
    methods: [...],
    name: "TaskAdminService",
    namespace: "com.isuwang.soa.task.service",
    structDefinitions: [...]
  }
}
```

### ``<meta-constructor />`` 
> ``<meta-constructor>`` 是一个工具组件，它会自动请求 ``dapeng/metadata`` 获取元数据，并把返回的数据进行重新组装成 ``<m2-* />`` 组件能读懂的结构，然后通过 ``metadata`` 字段返回。看下面的例子：
```html
<link rel="import" href="../bower_components/polymer/polymer-element.html">
<link rel="import" href="../bower_components/metaui/utils/meta-constructor.html">
<link rel="import" href="../bower_components/metaui/m2-crud.html">

<dom-module id="task-admin-index">
  <template>
    <meta-constructor src="/dapeng/metadata"
                      metadata="{{ metadata }}"
                      option="[[ option ]]"
                      on-return="[[ onReturn() ]]"></meta-constructor>
    <m2-crud class="main"
             id="crud"
             metadata="[[ metadata ]]"
             key-for-page-result="pageResponse.results"
             result-decorator="[[ _getResultChangeHandler() ]]"></m2-crud>
  </template>
  <script>
    class TaskAdminIndex extends Polymer.Element {
        static get is() {
            return "task-admin-index";
        }
        static get properties() {
            return {
                metadata: {
                    type: Object
                },
                option: {
                    type: Object,
                    value: function () {
                      return {
                        serviceName: "com.isuwang.soa.task.service.TaskAdminService",
                        version: "1.0.0",
                        methodName: "findTasks"
                      };
                    }
                }
            };
        }
        _getResultChangeHandler() {
            return (result) => {
                // do something with result
                return result;
          }
        }

        onReturn() {
            return (metadata) => {
                // do something with metadata
                return metadata;
            }
        }
    }
    window.customElements.define(TaskAdminIndex.is, TaskAdminIndex);
  </script>
</dom-module>
```

### 元数据增删改查工具
### 使用mock来模拟数据