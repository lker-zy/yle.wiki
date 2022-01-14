# Tables

### yieldstat table: 共享农场全局数据表
| 值类型 | 属性名称 | 属性描述 |
| --- | --- | --- |
| uint64_t | scale | 当前规模（农场数量） |

### yieldlands table: 共享农场属性表，表名： yieldlands
| 值类型 | 属性名称 | 属性描述 |
| --- | --- | --- |
| string | logo | logo URL |
| string | name | 农场名称 |
| string | desc | 农场介绍 |
| uint64_t | yield_no | 农场编号 |
| uint32_t | shard_vlaue_base | 最低准入共享值 |
| uint32_t | fund_dist_ratio | 农场主基金分配比例 |
| asset | fund_balance | 农场主基金余额 |
| uint32_t | capacity | 农场容量 |
| uint32_t | size | 当前农场数量 |
| double| share_value | 共享值 |
| double   | apy             | 年化收益率 |
| double   | velocity        | 流速 |
| uint64_t | ec_value | 肥力值 |



### lease table: 农场租赁合约表
| 值类型 | 属性名称 | 属性描述 |
| --- | --- | --- |
| name | farmer | 农场主账号 |
| string | land_no | 原生农场id |
| uint64_t | yield_no | 农场编号 |
| uint64_t | lease_id | 租约id |
| uint64_t | start_time | 租约开始时间 |
| uint64_t | end_time   | 租约结束时间 |
| bool | signed | 合约已签署 |
| name | tenant | 承租人账号 |

# Contract API
## 共享农场
### 创建共享农场

创建共享农场需要支付120YL费用，故采用transfer + 特定memo方式进行支付即创建

transfer memo: "create_yield_farm,base64(attr_json)"

* create_yield_farm为命令字
* attr table中的属性先json拼装，然后base64编码，作为memo第二字段


### 修改 / 编辑 共享农场(YieldFarm) —— editfarm
| 参数类型 | 参数名 | 参数描述 | 备注 |
| --- | --- | --- | ---
| name | farmer | 农场主 | - |
| string | farmid | 农田资产id | YieldLand#xxx |
| string | data | 编辑数据 | 农场信息打包base64数据, 与创建时候传递的数据模式相同 |

### 批量创建农田 —— batchcreate
| 参数类型 | 参数名 | 参数描述 | 备注 |
| --- | --- | --- | ---
| name | farmer | 农场主 | - |
| int| batchcnt| 创建数量 | - |
| string | farmid| 共享农场id |

### 激活YieldFarm —— activatefarm
| 参数类型 | 参数名 | 参数描述 | 备注 |
| --- | --- | --- | ---
| name | farmer | 农场主 | - |
| string | farmid | 共享农田id | YieldFarm#xxx |

### 共享农场邀约
发布邀约通过transfer触发，通过memo命令字 yield_farm_invite 标识

完整memo： yield_farm_invite,yield_no,ad_time

| 参数名 | 参数描述 | 备注 |
| --- | --- | --- |
| yield_farm_invite| 发布邀约的memo命令字 | yield_farm_invite |
| yield_no | 共享农场id | YieldFarm#xx |
| ad_time | 广告有效期  | - |

### 参与共享农场(通过私人邀约) —— transfer接口
参与私人邀约通过transfer触发，通过memo命令字 yield_farm_private_invite_join标识

完整memo： yield_farm_private_invite_join,yield_no,land_id,private_ad
| 参数类型 | 参数名 | 参数描述 | 备注 |
| --- | --- | --- | ---
| name | user | 农场主 | - |
| uint64_t | yield_no | 共享农场id | - |
| uint64_t | land_id | 待加入的农田id | - |
| string | private_ad | 对应农场private_ad字段 | - |

### 参与共享农场(通过公开邀约) —— joinyield
| 参数类型 | 参数名 | 参数描述 | 备注 |
| --- | --- | --- | ---
| name | user | 农场主 | - |
| string| farmid| 共享农场id | - |
| string | landid | 对应原始田id | - |


### 退出共享农场 - exityield
| 参数类型 | 参数名 | 参数描述 | 备注 |
| --- | --- | --- | ---
| name | user | 农场主 | - |
| string| farmid| 共享农场id | - |
| string | landid | 对应原始田id | - |



### 退出共享农场 - 付费版 - transfer接口
memo命令字 yield_farm_exit_yield_farm标识

完整memo： yield_farm_exit_yield_farm,yield_no,land_id
| 参数类型 | 参数名 | 参数描述 | 备注 |
| --- | --- | --- | ---
| uint64_t | yield_no | 共享农场id | - |
| uint64_t | land_id | 农田id | - |


### 农场主移除农田 - removeland
| 参数类型 | 参数名 | 参数描述 | 备注 |
| --- | --- | --- | ---
| name | farmer| 原始田owner | - |
| string| farmid| 共享农场id | - |
| string | landid | 对应原始田id | - |

## 农田租赁
### 发起租赁: createlease
| 参数类型 | 参数名 | 参数描述 | 备注 |
| --- | --- | --- | ---
| name | farmer | 农场主 | - |
| string | landid | 农田资产id | FamLand#xxx |
| string | contract | 租赁合同 | json参数 base64编码 |

### 参与租赁:  startlease
| 参数类型 | 参数名 | 参数描述 | 备注 |
| --- | --- | --- | ---
| name | tenant | 佃农账号 | - |
| uint64_t | leaseid | 租赁合约ID | 通过租赁合约表list获取 |