### Tables

### Contract API
## 创建共享农场

创建共享农场需要支付120YL费用，故采用transfer + 特定memo方式进行支付即创建

transfer memo:

create_yield_farm,base64(attr_json),batch_count

# attr table
| 属性名称 | 属性描述 |
| --- | --- |
| logo | logo URL |
| name | 农场名称 |
| desc | 农场介绍 |
| yield_no | 农场编号 |
| shard_vlaue_base | 最低准入共享值 |
| fund_dist_ratio | 农场主基金分配比例 |
| capacity | 农场容量 |

1. create_yield_farm为命令字

2. attr table中的属性先json拼装，然后base64编码，作为memo第二字段

3. batch_count 为一次性批量创建的农田数量