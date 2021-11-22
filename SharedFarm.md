# Tables

### attr table: 共享农场属性表
| 值类型 | 属性名称 | 属性描述 |
| --- | --- | --- |
| string | logo | logo URL |
| string | name | 农场名称 |
| string | desc | 农场介绍 |
| uint64_t | yield_no | 农场编号 |
| uint64_t | shard_vlaue_base | 最低准入共享值 |
| uint64_t | fund_dist_ratio | 农场主基金分配比例 |
| uint64_t | capacity | 农场容量 |

# Contract API
## 共享农场
### 创建共享农场

创建共享农场需要支付120YL费用，故采用transfer + 特定memo方式进行支付即创建

transfer memo:

create_yield_farm,base64(attr_json),batch_count

* 1. create_yield_farm为命令字
* 2. attr table中的属性先json拼装，然后base64编码，作为memo第二字段
* 3. batch_count 为一次性批量创建的农田数量

### 参与共享农场

### 退出共享农场

## 农田租赁
### 发起租赁: createlease
| 参数类型 | 参数名 | 参数描述 | 备注 |
| --- | --- | --- | ---
| name | farmer | 农场主 | - |
| string | farmid | 农田资产id | FamLand#xxx |
| string | contract | 租赁合同 | json参数 base64编码 |

### 发起租赁:  startlease
| 参数类型 | 参数名 | 参数描述 | 备注 |
| --- | --- | --- | ---
| name | tenant | 佃农账号 | - |
| uint64_t | leaseid | 租赁合约ID | 通过租赁合约表list获取 |