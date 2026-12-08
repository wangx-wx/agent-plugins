---
table: xiaole_black_user
database: lyy_infor
domain: 洗水
dbDictId: 10376
description: 小乐生活黑名单用户
use_cases:
  - 查不跳转app用户黑名单
---

# xiaole_black_user

## 字段

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 待补充 |
| black_type | integer | 黑名单类型 |
| telephone | character varying(20) | 手机号 |
| create_time | timestamp without time zone | 待补充 |
| created_by | character varying(20) | 待补充 |
| update_time | timestamp without time zone | 待补充 |
| updated_by | character varying(20) | 待补充 |
| deleted | boolean | 待补充 |

## 查询规则

- 常用过滤字段：`black_type`

## 参考 SQL

### 查不跳转app用户黑名单

```sql
select * from xiaole_black_user where black_type = 4
```

## 索引

- PK: id
