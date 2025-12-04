# Web3 EDU - 去中心化教育平台

基于区块链的 Web3 大学 MVP，实现课程创建、购买和 DeFi 收益功能。

## 项目结构

```
web3EDU/
├── contracts/        # Solidity 智能合约（Hardhat）
├── frontend/         # Next.js 14 前端应用
├── subgraph/         # The Graph 数据索引
├── scripts/          # 部署和工具脚本
└── README.md
```

## 技术栈

### 智能合约
- Solidity 0.8.20
- OpenZeppelin Contracts (Upgradeable)
- Hardhat
- AAVE V3 Protocol

### 前端
- Next.js 14 (App Router)
- ConnectKit (钱包连接)
- shadcn/ui (UI 组件)
- Wagmi + Viem (Web3)
- Apollo Client (The Graph)

### 部署
- **合约**: Sepolia 测试网 → Ethereum 主网
- **前端**: Cloudflare Pages
- **数据库**: Cloudflare D1 (SQLite)
- **存储**: Cloudflare R2 + IPFS (Pinata)
- **索引**: The Graph

## 核心功能

### 阶段 1: 核心功能
- [x] ERC-20 代币 $YD（可升级）
- [x] 水龙头（支持白名单）
- [x] 课程创建和购买
- [x] 动态手续费配置
- [x] The Graph 数据索引

### 阶段 2: DeFi + 用户中心
- [ ] AAVE V3 集成（收益质押）
- [ ] 用户资料管理（昵称、头像）
- [ ] MetaMask 签名认证

## 快速开始

### 1. 安装依赖

```bash
# 智能合约
cd contracts
npm install

# 前端
cd ../frontend
npm install

# The Graph
cd ../subgraph
npm install -g @graphprotocol/graph-cli
```

### 2. 本地开发

```bash
# 启动 Hardhat 本地网络
cd contracts
npx hardhat node

# 部署合约到本地
npx hardhat run scripts/deploy.ts --network localhost

# 启动前端
cd ../frontend
npm run dev
```

### 3. 部署到测试网

```bash
# 部署合约到 Sepolia
cd contracts
npx hardhat run scripts/deploy.ts --network sepolia

# 部署 Subgraph
cd ../subgraph
graph deploy --studio web3edu

# 配置 Cloudflare D1
npx wrangler d1 create web3edu-db
npx wrangler d1 execute web3edu-db --file=./schema.sql

# 部署前端到 Cloudflare Pages
cd ../frontend
npx wrangler pages deploy
```

## 环境变量

### 合约部署
```env
SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/YOUR_KEY
PRIVATE_KEY=your_private_key_here
ETHERSCAN_API_KEY=your_etherscan_key
```

### 前端
```env
NEXT_PUBLIC_CHAIN_ID=11155111
NEXT_PUBLIC_YD_TOKEN=0x...
NEXT_PUBLIC_COURSE_MANAGER=0x...
NEXT_PUBLIC_AAVE_VAULT=0x...
NEXT_PUBLIC_FAUCET=0x...
NEXT_PUBLIC_GRAPH_URL=https://api.studio.thegraph.com/query/...
NEXT_PUBLIC_WC_PROJECT_ID=your_walletconnect_id

JWT_SECRET=your_random_secret
PINATA_JWT=your_pinata_token
R2_ACCESS_KEY_ID=your_r2_key
R2_SECRET_ACCESS_KEY=your_r2_secret
CF_ACCOUNT_ID=your_cloudflare_account
```

## 许可证

MIT
