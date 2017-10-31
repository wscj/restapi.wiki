下文均以资源`books`为例

## GET `/books`

查询所有数据

```
http://localhost:3000/api/books
```

**本接口接受以下参数作为过滤条件**

|参数|说明|
|--|--|
|`sortby`|对查询结果进行排序，默认为升序排序|
|`order`|排序方式，仅当参数`sortby`存在时生效，默认值：`asc`，供选择值：升序`asc`，降序`desc`|
|`page`|分页查询的页数，与参数`per_page`同时使用，当参数`page`与`per_page`同时存在时，参数`limit`与`offset`失效|
|`per_page`|分页查询的每页数量，与参数`page`同时使用，当参数`page`与`per_page`同时存在时，参数`limit`与`offset`失效|
|`limit`|查询记录的数量|
|`offset`|查询记录的起始位置|
|其他|除了以上的固定参数，其他的全部为字段匹配参数，当前仅支持相等匹配|

**参数使用示例**

```
# 分页查询，查询第3页，每页有10条记录
http://localhost:3000/api/books?page=3&per_page=10

# 查询字段`name`等于`Restful`的记录，并且按字段`category`降序排序
http://localhost:3000/api/books?name=Restful&sortby=category&order=desc
```

## GET `/books/:id`

根据`id`查询单条数据

```
# 查询`id`为3的数据
http://locahost:3000/api/books/3
```

## POST `/books`

创建一条新数据

```
http://localhost:3000/api/books
```

使用示例

![](https://github.com/wscj/static-resource/blob/master/images/post.png)

## PUT `/books/:id`

根据`id`修改一条记录，本项目没有严格按照`Restful Api`实现该接口，而是以与`PATCH`接口一样的方式来实现

```
http://localhost:3000/api/books/3
```

## PATCH `/books/:id`

根据`id`修改一条记录，仅需提供需要修改的字段

```
http://localhost:3000/api/books/3
```

## DELETE `/books/:id`

根据`id`删除一条记录

```
http://localhost:3000/api/books/3
```