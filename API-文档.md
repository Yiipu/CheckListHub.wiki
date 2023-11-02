## 全局错误时返回参数

|键|值类型|说明|
|--|--|--|
|errcode|number|错误码|
|errmsg|string|错误信息|

## 清单

### checklist

获取清单

|方法|路径|
|--|--|
|GET|checklist|

#### 请求参数

|键|值类型|说明|
|--|--|--|
|id|number|清单的id|

#### 返回参数

|键|值类型|说明|
|--|--|--|
|data|json|清单，示例见 [CheckList](数据结构#checklist)|

### collection

获取一个清单的列表

|方法|路径|
|--|--|
|GET|collection|

#### 请求参数

|键|值类型|说明|
|--|--|--|
|id|number|列表的id|

#### 返回参数

|键|值类型|说明|
|--|--|--|
|data|json|清单的列表，示例见 [CheckListCollection](数据结构#checklistcollection)|


 
