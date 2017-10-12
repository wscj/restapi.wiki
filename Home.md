## GET

**本接口接受以下参数作为过滤条件**

|参数|说明|
|--|--|
|`sortby`|对查询结果进行排序，默认为升序排序|
|`order`|排序方式，仅当参数`sortby`存在时生效，默认值：`asc`，供选择值：升序`asc`，降序`desc`|
|`page`|分页查询的页数，与参数`per_page`同时使用，当参数`page`与`per_page`同时存在时，参数`limit`与`offset`失效|
|`per_page`|分页查询的每页数量，与参数`page`同时使用，当参数`page`与`per_page`同时存在时，参数`limit`与`offset`失效|
|`limit`|查询记录的数量|
|`offset`|查询记录的起始位置|

**参数使用示例**

```
# 分页查询，查询第3页，每页有10条记录
http://localhost:3000/api/books?page=3&per_page=10
```