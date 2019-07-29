## json,jsonb区别
json和jsonb，而两者唯一的区别在于效率,json是对输入的完整拷贝，使用时再去解析，所以它会保留输入的空格，重复键以及顺序等。而jsonb是解析输入后保存的二进制，它在解析时会删除不必要的空格和重复的键，顺序和输入可能也不相同。使用时不用再次解析。两者对重复键的处理都是保留最后一个键值对。效率的差别：json类型存储快，查询慢，jsonb类型存储稍慢，查询较快(支持许多额外的操作符)。

## json和jsonb共同操作符
| 操作符| 返回类型 | 数组[1,2,3] | {"a":1,"b":2,"c":3} |  {"a":{“b":{"c":1}},"d":[4,5,6]}|
|:-----:|:-------:|:-----------:|:------------------:|:------------------------------:|
| -> | json | select ‘[1,2,3]’::jsonb ->2 = 3 |select ‘{“a”:1,”b”:2,”c”:3}’::jsonb-> ‘a’=1 | select ‘{“a”:{“b”:{“c”:1}},”d”:[4,5,6]}’::jsonb ->’a’={“b”: {“c”: 1}}|
| ->> | text | select ‘[1,2,3]’::jsonb ->>2 = 3 | select ‘{“a”:1,”b”:2,”c”:3}’::jsonb->> ‘a’=1 |  select ‘{“a”:{“b”:{“c”:1}},”d”:[4,5,6]}’::jsonb ->>’a’={“b”: {“c”: 1}}|
| #> | json |   |   | 	select ‘{“a”:{“b”:{“c”:1}},”d”:[4,5,6]}’::jsonb #> ‘{a,b}’ ={“c”: 1}|
| #>> | text |   |   | select ‘{“a”:{“b”:{“c”:1}},”d”:[4,5,6]}’::jsonb #> ‘{a,b}’ ={“c”: 1}|

## jsonb额外操作符
|操作符| 右操作数类型 |描述|例子|
|:-:|:-:|:-:|:-:|
|@>|jsonb|左边的JSON值是否包含顶层右边JSON路径/值项?|‘{“a”:1,“b”:2}’::jsonb@>‘{“b”:2}’::jsonb|
|<@|jsonb|左边的JSON路径/值是否包含在顶层右边JSON值中？|‘{“b”:2}’::jsonb<@‘{“a”:1,“b”:2}’::jsonb|
|?|text|字符串是否作为顶层键值存在于JSON值中？|‘{“a”:1,“b”:2}’::jsonb?‘b’|
|?\| |text[]|这些数组字符串中的任何一个是否作为顶层键值存在？|‘{“a”:1,“b”:2,“c”:3}’::jsonb?|array[‘b’,c’]|
|?&|text[]|这些数组字符串是否作为顶层键值存在？|‘[“a”,“b”]’::jsonb?&array[‘a’,‘b’]|
|\|\||jsonb|连接两个jsonb值到新的jsonb值|‘[“a”,“b”]’::jsonb|‘[“c”,“d”]’::jsonb|
|-|text|从左操作数中删除键/值对或字符串元素。基于键值匹配键/值对。|‘{“a”:“b”}’::jsonb-‘a’|
|-|integer|删除指定索引的数组元素（负整数结尾）。如果顶层容器不是一个数组，那么抛出错误。|‘[“a”,“b”]’::jsonb-1|
|#-|text[]|删除指定路径的域或元素（JSON数组，负整数结尾）|‘[“a”,{“b”:1}]’::jsonb#-‘{1,b}’|

## jsonb增删改
### 建表
```sql
create table test_jsonb(c_bh char(32),j_jsonb jsonb);
```
### 插入数据
```sql
INSERT INTO test_jsonb (c_bh, j_jsonb)
VALUES
	(
		REPLACE (
			uuid_generate_v4 () :: TEXT,
			'-',
			''
		),
		'{"c_xm":"张三","c_mx":{"c_ssdw":"一大队","c_dwbm":"11"}}'
	);
```
### 查看数据
```sql
select * from test_jsonb where j_jsonb @> '{"c_xm":"张三","c_mx":{"c_ssdw":"一大队","c_dwbm":"11"}}';
```
### 操作符
||可用于添加元素，添加元素'{"c_id":"111"}'

### 更新元素
1. 如果jsonb中有相同的元素则覆盖,使用'||'将'{"c_id":"111"}'更新为112
```sql
update test_jsonb set j_jsonb = j_jsonb ||'{"c_id":"112"}'::jsonb  where c_bh = 'c217c624152943ab93f502117514f432';
```
1. 使用jsonb_set，将"c_id": "112"更新为123
```sql
UPDATE test_jsonb
SET j_jsonb = jsonb_set (
	j_jsonb,
	'{c_id}',
	'"123"' :: jsonb,
	FALSE
)
WHERE c_bh = 'c217c624152943ab93f502117514f432';
```
### 更新嵌套元素
使用jsonb_set（pg9.5以上才支持），更新c_ssdw为二大队
```sql
UPDATE test_jsonb
SET j_jsonb = jsonb_set (
	j_jsonb,
	'{c_mx,c_ssdw}',
	'"二大队"' :: jsonb,
	FALSE
)
WHERE c_bh = 'c217c624152943ab93f502117514f432';
```

### 删除元素，删除c_id元素
```sql
update test_jsonb set  j_jsonb = j_jsonb-'c_id' where c_bh = 'c217c624152943ab93f502117514f432' ;
```

## 结语
1.在json和jsonb选择上，json更加适合用于存储，jsonb更加适用于检索。

2.可以对整个jsonb字段创建gin索引，同时也可以对jsonb中某个元素创建gin索引，或者btree。btree效率最高。

3.(j_jsonb ->> ‘kxhbsl’)返回的是一个text类型，所以可以在该属性上创建对应类型的索引，比如btree，gin索引。

4.对于元素值的模糊匹配可以创建单个元素的gin索引，也可以创建整个jsonb字段的gin索引，前者效率较高，后者适用所有元素





