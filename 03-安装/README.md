### 一键安装 (macos)
1.  curl --proto '=https' --tlsv1.2 -sSfL https://solana-install.solana.workers.dev | bash
    1.  该命令会一次性安装Rust,Solana CLI, Anchor, Node, Yarn
---
### 分步安装 (macos)
```
执行安装命令默认自动配置export, 下述每个步骤明确手动配置步骤可不做
```
1. 确认Shell, 用于后续的环境变量配置
   1. echo $SHELL
      1. 输出 /bin/zsh → Zsh → 主配置文件：~/.zshrc
      2. 输出 /bin/bash → Bash → 主配置文件：~/.bash_profile
   2. 变量生效 (与1.1对应即可)
      1. 执行source ~/.bash_profile
      2. 执行source ~/.zshrc
2. 安装Rust
   1. curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
      1. 配置 export CARGO=$HOME/.cargo/env
      2. 配置 export PATH=$PATH:CARGO
      3. source之后使用 rustc --version 验证
3. 安装Solana CLI: 构建和部署 Solana 程序所需的全部工具
   1. sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"
      1. 配置 export SOLANA_CLI=安装路径
      2. 配置 export PATH=$PATH:CARGO:SOLANA_CLI/bin
      3. source之后使用 solana --version 验证
4. 安装Anchor CLI
   1. 前提需安装Node和Yarn(此处不提供操作步骤,可参考官网)
   2. 安装avm
      1. cargo install --git https://github.com/solana-foundation/anchor avm --force
      2. 验证 avm --version
   3. 使用avm安装Anchor CLI
      1. avm install latest
      2. avm use latest
   4. 验证 anchor --version
5. 安装Surfpool CLI
   1. curl -sL https://run.surfpool.run/ | bash
   2. 验证 surfpool --version
   3. 如果网络不行
      1. git clone https://github.com/txtx/surfpool.git
      2. cd surfpool
      3. cargo surfpool-install