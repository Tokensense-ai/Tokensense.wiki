# 创建我的APIKey
点击跳转至官网创建V5APIKey的页面 [创建我的APIKey](https://my.okx.com/account/my-api)

# 生成APIKey
在对任何请求进行签名之前，您必须通过交易网站创建一个APIKey。创建APIKey后，您将获得3个必须记住的信息：

APIKey
SecretKey
Passphrase
APIKey和SecretKey将由平台随机生成和提供，Passphrase将由您提供以确保API访问的安全性。平台将存储Passphrase加密后的哈希值进行验证，但如果您忘记Passphrase，则无法恢复，请您通过交易网站重新生成新的APIKey。


API key 有如下3种权限，一个 API key 可以有一个或多个权限。

读取 ：查询账单和历史记录等 读权限
提现 ：可以进行提币
交易 ：可以下单和撤单，转账，调整配置 等写权限
 每个API key最多可绑定20个IP地址

__未绑定IP且拥有交易或提币权限的APIKey，将在闲置14天之后自动删除。(模拟盘的 API key 不会被删除)