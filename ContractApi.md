**Contract Api Document**

***

# 测试环境
测试Node:  http://81.71.150.100:8888

测试合约账号：

| | 合约 | 账号 | 备注 |
|----|----|----|----|
|YL Token | eosio.token | eosio.token| 同质化资产合约(YL、YLS) |
|Farm | Farm NFT | ylefarm.code | NFT资产合约(Farm, CryptoTree) |
|YLE | yle.core | ylecore.code | 主控合约 |

Token 账号：
| 账号 | 账户用途 |
| --- | --- |
| yle.retain | 蓄水池 |
| yle.stable1 | 稳定基金池 |
| yle.stable2 | 稳定奖金池 |
| yle.liquid | 流动池 |
| yle.dividend | 分发池 |
| yls.acution | YLS 拍卖合约 |


# 合约接口
## token合约
承载YL、YLS发行


接口调用： eosio.token标准化合约接口

获取总发行： get_currency_stats
账户余额： get_currency_balance

## NFT合约
资产列表通过eos的table操作获取

Contract Account： ylecore.code
Account级别table: userasset



## 主合约Table
### stat
| 类型 | 参数名 | 参数释义 |
| --- | --- | --- |
| uint64_t | born_time       | 合约启动时间 |
| uint32_t | epoch           | 当前纪元 |
| uint64_t | total_asset     | 农田数量 |
| uint64_t | valid_asset     | 有效农田数量（已耕种做市） |
| asset    | yl_token_issue  | 已发行YL Token 数量 |
| asset    | yl_token_circulation | 流通中YL Token 数量 |
| asset    | yl_price        | YL Token 实时价格 |
| asset    | yl_stable_price | 当前周期 YL Token 稳定加 |
| asset    | usdt            | 总做市资金USDT |
| asset    | yl_token        | 总做市资金 YL Token |
| asset    | base_total      | 基本田做市资金 |
| asset    | raw_total       | 原始田做市资金 |
| asset    | wild_total      | 野田做市资金 |
| uint64_t | sow_cycles      | 耕种周期数 |
| uint64_t | sow_start       | 当前耕种周期开始时间 |
| double   | apy             | 当前年化收益率 |
| double   | velocity        | 流速 |
| double   | share_value     | 共享值 |
| asset    | swap_amount     | 当前周期兑换交易额度， 动态增长 |
| asset    | swap_amount_last | 当前结算周期（即上一个交易周期）的兑换交易额 |

### userasset（用户拥有的农田NFT资产）
| 类型 | 参数名 | 释义 |
| --- | --- | --- |
| string | farmid | eg: YieldFarm#1 前缀字符串加全局递增的数字编号 |
| uint64_t | assetid | 农田NFT资产对应的全局数字编号， farmid中#后的部分 |
| int64_t | crypt_assetid | 农田栽种的加密树NFT 资产id |
| uint64_t | create_time | 创建时间 |
| uint64_t | update_time | 更新时间 |
| bool | active | 农田是否已在基本田做市激活 |
| uint64_t | ec_value | 肥力值 |
| uint64_t | ec_ratio | 肥力加成 |
| asset | liquidity_usdt_raw | 原始田做市资金(USDT) |
| asset | liquidity_usdt_base | 基本田做市资金(USDT) |
| asset | liquidity_usdt_wild | 野田做市资金(USDT) |
| asset | liquidity_ylt_raw | 原始田做市资金(YL) |
| asset | liquidity_ylt_base | 基本田做市资金(YL) |
| asset | liquidity_ylt_wild | 野田做市资金(YL) |
| asset | lptoken_raw | 原始田流动性凭证 |
| asset | lptoken_base | 基本田流动性凭证 |
| asset | lptoken_wild | 野田流动性凭证 |
| asset | compensation | 剩余赔付额度 |
| uint64_t | sow_start | 耕种时长计算的起点, 为0表示尚未开始耕种 |
| uint64_t | profit_start | 收益时长计算起点， 为0表示未开始计算 |
| bool |  has_inflight_transaction | 表示该农田有尚未完成的做市请求,  </br> startdeposit action触发该值变为true， 做市资金存入完成， 该值reset为false |
| bool | wait_on_usdt |  表示USDT做市资金尚未存入 |
| bool | wait_on_ylt | 做市YL资金尚未存入 |
| asset | inflight_usdt | 尚未完成的做市请求， 其对应做市USDT价值，用于计算需要存入多少YL做市资金 |

CryptoTree table:
| type | 字段 | 备注 |
| --- | --- | --- |
| int64_t| farmid | eg: YieldFarm#1 取#后面的数字部分，标识栽种的农田 |
| string | treeid| eg： CryptoTree#111 |
| uint64_t | assetid | CryptoTree#111中#后面的部分 |
| uint64_t | create_time | 创建时间 |
| uint64_t | update_time | 更新时间 |

## 农场主控合约
### 创建农田: createfarm
| 参数名 | 类型 | 说明 |
|----|----|----|
| user | name | 账户名， 填写创建者自己的账号名（密钥匹配）  <br> 类型name： 符合eos账户名规则的字符串：12以内[a-z.1-9] |

### 更换耕种农田: switchfarm
| 参数名 | 类型 | 说明 |
|----|----|----|
| user | name | |
| farmid | string | 农田编号字符串形式,如 "10000" |

### 关联加密树: setcrypttree
| 参数名 | 类型 | 说明 |
|----|----|----|
| user | name | 账户名 |
| farmid | string | 农田编号字符串形式,如 "YieldFarm#10000" |
| ctreeid | string | 加密树资产编号字符串, 如"CryptoTree#1  <br>  编号大于0 代表从钱包中选择的已有加密树 <br>  编号为0代表从YLE生态中栽种加密树 |

### 申请做市: startdeposit
| 参数名 | 类型 | 说明 |
|----|----|----|
| user | name | 账户名 |
| farmid | string | 农田编号字符串形式,如 "YieldFarm#10000" |
| quantity | asset | USDT Token asset, 代表要做市的资金USDT数量 |
| type | int | 地块类型: base(0), wild(2)， raw(1)无需调用此接口，调用也不会执行任何动作 |

### 取回资金: withdraw
| 参数名 | 类型 | 说明 |
|----|----|----|
| user | name | 账户名 |
| farmid | string | 农田编号字符串形式,如 "YieldFarm#10000" |
| quantity | asset | YLULP - 流动性凭证Token 数量 |
| type | int | 地块类型: base(0), raw(1), wild(2) |

### SWAP
swap 逻辑核心依赖transfer来触发， 通过memo区分不同操作
| memo 示例 | 操作 | action | hash | price |
| --- | --- | --- | --- | --- |
| swap_usdt,0x111111111111,100.0000 USDT | 转账YL，从流动池兑换USDT | swap_usdt | 随机hash，用于计算无常滑点随机值 | 100.0000 USDT |
| swap_ylt,0x2222222222222,100.0000 YL    | 转账USDT, 从流动池兑换YL | swap_ylt | 随机hash，用于计算无常滑点随机值 | 100.0000 YL |

### 农田、加密树交易
农田、加密树交易通过transfer触发， 因为挂单用户需要支付手续费，购买成交用户需要支付报价及手续费

通过transfer的memo参数区分四种不同动作：
| memo 示例 | 操作 | action | asset_id | price |
| --- | --- | --- | --- | --- |
| put_farm_order,YieldFarm#1,100.0000 YL | 出售农田挂单 | put_farm_order | YieldFarm#1 | 100.0000 YL |
| buy_farm,YieldFarm#1 | 购买农田 | buy_farm | YieldFarm#1 | 无 |
| put_ctree_order,CryptoTree#1,100.0000 YL | 出售加密树挂单 | put_ctree_order | CryptoTree#1 | 100.0000 YL |
| buy_ctree,CryptoTree#1 | 购买加密树 | buy_ctree | CryptoTree#1 | 无 |

查询订单薄中的农田（挂单出售中）:

农田订单薄： farmorders

加密树订单薄： cptorders

订单薄的scope均为农场主控合约账号，测试环境为: ylecore.code

订单薄字段：
| 字段名 | 解释 |
| --- | --- |
| assetid | 如 YieldFarm#1、 CryptoTree#1 |
| price | 出售方挂单价 如 100.0000 YL |
| timestamp | 挂单时间戳 |

### 取消订单： delfarmorder
| 参数名 | 类型 | 说明 |
|----|----|----|
| user | name | 账户名 |
| farmid | string | 农田编号字符串形式,如 "YieldFarm#10000" |

### 取消订单： delcptorder
| 参数名 | 类型 | 说明 |
|----|----|----|
| user | name | 账户名 |
| cptid | string | 加密树编号字符串形式,如 "CtyptoTree#10000" |

## YLS竞拍合约

### Table： info (描述竞拍合约总体情况）
| 类型 | 参数名 | 释义 |
| --- | --- | --- |
| int | period | 当前竞拍期数 ｜
| int | periods | 竞拍总期数（初始化确定） |
| asset | quantity_base | 每期新增竞拍YLS Token数量（初始化确定） |
| asset | total_supply | 竞拍总token数量（初始化时确定） |

### Table： acution (描述每一期竞拍）
| 类型 | 参数名 | 释义 |
| --- | --- | --- |
| int | periods | 竞拍期数 |
| asset | quantity | 竞拍YLS Token数量 |
| asset | starting_price | 起拍价 |
| asset | bid_amount | 报价总数（总资金数，非人数） |
| asset | low | 最低报价 |
| asset | high | 最高报价 |
| uint32_t | bid_cnt | 报价次数(人次) |
| uint64_t | start_time | 该期启动时间 |
| uint64_t | limit_time | 该期竞拍最大时长 |

* info表只有一条记录， acution随着竞拍期数增加，会对应增加记录条数，每期一条记录，通过periods来识别（acution.periods是期数编号）
* 获取当前竞拍详情时，先通过stat.period 读取当前竞拍期数编号，然后从acution表中读取对应acution.periods == info.period的记录，得到比如报价数量、最低最高价等数据

### Table: offer （定义每一个报价）
| 类型 | 参数名 | 释义 |
| --- | --- | --- |
| name | bidder | 报价用户 |
| asset | offer_usdt | 竞拍报价 |
| asset | offer_quantity | 竞拍数量 YLS |
| uint64_t | offer_time | 报价时间 |

### 参与竞拍
参与当前周期的竞拍， 通过transfer USDT 到yle.acution合约账号触发，通过memo参数指定报价相关参数

memo格式： acution,quantity,price ， 举例： acution,100,100

代表： 参与报价， 竞拍100YLS，出价100USDT每个YLS Token， 此时transfer的USDT 的quantity参数应为10000.0000 USDT

### 竞拍列表
获取每一期的报价列表， 通过读取offer表

不同期的offer表，通过9个虚拟用户来区分，也就是get table的scope参数，使用9个虚拟用户的账户名

例如： 第1期的所有报价表， 通过读取scope为 acution.1 的offer表得到


## 稳定池奖金
### Table bonus：scope为用户账号， 记录每个用户的奖金相关数据（交易额、奖金结算等）
| 类型 | 参数名 | 释义 |
| --- | --- | --- |
| name | user | user |
| asset | amount | 当前周期交易数量 |
| int64_t | count_no | 当前所处周期标识 |
| int64_t | settle_no | 上一个结算周期的标识 |
| int64_t | settled_no | 上一个完成奖金提取的周期标识 |
| asset | bonus_usdt| 可提取的USDT奖金数额(已结算完成未提取，非当前周期预估奖金) |
| asset | bonus_ylt| 可提取的YL奖金数额(已结算完成未提取，非当前周期预估奖金) |

### 常规奖金计算（预估当前周期奖金）
所有奖金区分USDT和YL两种Token

#### 计算公式： 
- USDT预估奖金： 该用户当前周期闪兑交易额（U价值） * 当前周期常规奖金池USDT余额 / （上一个周期总兑换YL数量 * 3）
- YL  预估奖金： 该用户当前周期闪兑交易额（U价值） * 当前周期常规奖金池YL余额 / （上一个周期总兑换YL数量 * 3）

#### 共享奖金计算（预估）
- 用户当前YLS持有量（通过get_balance接口获取）， 除以100万，作为用户从共享奖金池分得奖金的比例
- 共享奖金也分为USDT和YL
- 共享奖金池内奖金通过共享奖金池账号调用get_balance获取USDT和YL余额，用于分别计算两种共享奖金

#### 奖金池账号： 
- 常规奖金池： regbonus.yle
- 随机奖金池： sndbonus.yle
- 共享奖金池:  srebonus.yle

### 其他解释
- 用户交易额: bonus.amount
- 上一个周期总兑换YL数量: stat.swap_amount_last
- 当前周期常规奖金池余额: 通过get balance接口获取

* 前端使用时需要兼容上一个周期兑换YL数量为0的情形

### settlebonus(name user) 结算该用户本周期常规奖金（如果有随机奖金， 一并结算）
### sharebonus(name user): 结算该用户本周期共享奖金