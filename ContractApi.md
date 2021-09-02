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


# 合约接口
## token合约
承载YL、YLS发行

接口调用： eosio.token标准化合约接口

## NFT合约
资产列表通过eos的table操作获取

Contract Account： ylecore.code
Account级别table: userasset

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

### 关联加密树: setcryptotree
| 参数名 | 类型 | 说明 |
|----|----|----|
| user | name | 账户名 |
| farmid | string | 农田编号字符串形式,如 "YieldFarm#10000" |
| ctreeid | string | 加密树资产编号字符串, 如"CryptoTree#1  <br>  编号大于0 代表从钱包中选择的已有加密树 <br>  编号为0代表从YLE生态中栽种加密树 |

### 取回资金: withdraw
| 参数名 | 类型 | 说明 |
|----|----|----|
| user | name | 账户名 |
| farmid | string | 农田编号字符串形式,如 "YieldFarm#10000" |
| quantity | asset | YL Token / USDT Token asset |
| type | int | 地块类型: base(0), raw(1), wild(2) |