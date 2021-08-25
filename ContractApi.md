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
资产列表通过get_table调用获取

Account级别table: assets

## 农场主控合约
### createfarm(yle.core)
| 参数名 | 类型 | 说明 |
|----|----|----|