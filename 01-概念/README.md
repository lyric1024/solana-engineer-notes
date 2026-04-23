### solana 核心概念

1. 主网 Mainnet
   1. Solana 的正式生产网络，链上是真实资产和真实业务数据。
   2. 这里的 SOL 和 SPL Token（Solana 标准代币）都具有真实价值，所有 Program（程序，类似 EVM 的智能合约）也都运行在真实环境中。
2. 开发网 devnet(Ethereum 的 Sepolia 测试网)
   1. 供开发人员测试开发使用
3. 测试网 testnet
   1. 主要用于链开发人员测试区块链性能
   2. 用于 Solana 官方和基础设施开发者测试网络升级、共识机制和性能稳定性
   3. 更偏向 链本身的测试环境，而不是普通 DApp 开发环境
4. lampors
   1. SOL的最小计量单位 1sol = 10^9 lampors，相当于 ETH 的 wei
5. 账户租金
    1. Solana 上所有数据都必须存储在 Account（账户）里，而链上存储不是免费的
    2. 所以只要创建账户并占用链上存储空间，就需要预存一定数量的 SOL 作为租金。
6. 免租
    1. 如果账户在创建时一次性存入达到最低门槛的 SOL，就可以永久免租，不会被持续扣费。
    2. 最低金额通常约等于 两年租金成本。
    3. 如果关闭账户，这笔钱还能退回。
7. PDA 账户
   1. 由 Program（程序）通过特定规则计算出来的地址，没有私钥，不能由外部钱包直接控制。
   2. 可以理解为合约控制的系统账户地址
   3. 常见用途
      1. 存业务状态 & 存订单信息 & 存借贷仓位 & 作为程序签名者
8. Mint Account(铸币账户)
   1. 某一种 Token 的“根账户”，表示该代币本身的定义。
   2. 类似ERC20: 记录总供应量,精度, 铸币权限, 冻结权限
9. Token Account(代币账户)
   1. 用于记录某个地址持有某种 Token 的余额。
   2. solana中每个用户、每种 Token 都有一个独立账户来存余额
   3. 记录owner(拥有者), mint(对应哪种币), amount(余额)
10. 关联代币账户(ATA)
    1. 某用户针对某种 Token 的标准默认余额账户。
    2. 你的钱包地址 + USDC Mint会唯一确定一个 ATA 地址。前端和协议都知道：USDC默认余额账户就是它
11. Token 2022
    1. SPL Token（Solana 标准代币）的增强版本。
    2. 增加功能(转账收学费,计息,转账钩子,隐私转账)
12. 优先费
    1.  支付给验证节点一定数量的 Sol，获得更快的上链速度
13. CPI(跨程序调用)
    1.  使用智能合约调用智能合约10
14. 其它
    1. Solana账户的代码与数据是分离的，这也是Solana与ETH的最大差别之一，提高了扩展性，但也加大了开发难度
    2. 创建 Solana 上的 Token 常见有两种方式
       1. 通过 spl-token CLI 在终端直接调用 SPL Token Program 创建
       2. 通过 JavaScript / TypeScript SDK 程序化创建 
       3. 其中 Metaplex.js 是主流方案之一，尤其适合同时创建 Metadata（名称、图标、URI）。
    3. Solana令牌有两个权限，冻结权限、增发权限。默认由创建者控制, 后续可以转移权限(多签,DAO), 也可以永久撤销
15. 工具
    1. 免费 RPC
       1. helius：https://www.helius.dev/
       2. publicNode：https://solana.publicnode.com/