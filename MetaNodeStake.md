
# MetaNodeStake 质押系统 - 架构文档

## 目录
1. [项目概述](#1-项目概述)
2. [整体架构设计](#2-整体架构设计)
3. [核心业务流程](#3-核心业务流程)
4. [模块职责说明](#4-模块职责说明)
5. [数据结构设计](#5-数据结构设计)
6. [安全机制](#6-安全机制)
7. [部署架构](#7-部署架构)

---

## 1. 项目概述

### 1.1 项目定位

MetaNodeStake 是一个基于 **EVM 区块链** 的去中心化质押系统，允许用户质押 ETH 或 ERC20 代币，按区块高度累积奖励，并支持带时间锁定的解除质押机制。

### 1.2 技术栈

| 层级 | 技术 | 版本 |
|------|------|------|
| 智能合约 | Solidity | ^0.8.20 |
| 开发框架 | Hardhat | ^2.19.0 |
| 前端框架 | Next.js | ^14.0.0 |
| 钱包集成 | wagmi / viem | ^1.0.0 |
| 样式 | Tailwind CSS | ^3.0.0 |
| 部署网络 | Sepolia 测试网 | Chain ID: 11155111 |

### 1.3 核心特性

| 特性 | 说明 |
|------|------|
| **多币种质押** | 支持 ETH 和任意 ERC20 代币 |
| **动态权重** | 池权重可调整，影响奖励分配比例 |
| **时间锁机制** | 解质押需等待锁定区块，增强安全性 |
| **可升级设计** | 支持 UUPS 代理升级模式 |
| **暂停机制** | 可独立暂停提现和领取功能 |

---

## 2. 整体架构设计

### 2.1 架构层次图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        用户层 (User Layer)                              │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                    Web3 钱包 (Wallet)                            │  │
│  │  MetaMask / Rainbow / WalletConnect                              │  │
│  └───────────────────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────────────┤
│                        前端层 (Frontend Layer)                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  Next.js + wagmi + viem                                           │  │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────────┐                       │  │
│  │  │  Home   │  │  Claim  │  │  Withdraw   │                       │  │
│  │  │ (质押)  │  │ (领取)  │  │  (提取)     │                       │  │
│  │  └─────────┘  └─────────┘  └─────────────┘                       │  │
│  │  ┌───────────────────────────────────────────────────────────┐    │  │
│  │  │  Hooks: useContract / useRewards / useWalletClient        │    │  │
│  │  │  Utils: contractHelper / viem / wagmi                     │    │  │
│  │  └───────────────────────────────────────────────────────────┘    │  │
│  └───────────────────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────────────┤
│                        合约层 (Contract Layer)                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                     Proxy (UUPS)                                 │  │
│  │          ┌───────────────────────────────────┐                   │  │
│  │          │       MetaNodeStake               │                   │  │
│  │          │  ┌─────────────┐  ┌───────────┐  │                   │  │
│  │          │  │  Pool[]     │  │  User[]   │  │                   │  │
│  │          │  │ (质押池)    │  │ (用户)    │  │                   │  │
│  │          │  └─────────────┘  └───────────┘  │                   │  │
│  │          │  deposit / unstake / withdraw / claim                │  │
│  │          └───────────────────────────────────┘                   │  │
│  │          ┌───────────────────────────────────┐                   │  │
│  │          │       MetaNodeToken (ERC20)       │                   │  │
│  │          └───────────────────────────────────┘                   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────────────┤
│                        区块链层 (Blockchain Layer)                      │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                    Sepolia Testnet                                │  │
│  │  Block Height / Transaction / Event Logs                         │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 模块交互图

```
用户                    前端                      合约                      区块链
  │                       │                        │                          │
  │─── 连接钱包 ──────────>│                        │                          │
  │                       │─── eth_requestAccounts ──>                          │
  │                       │<─── accounts ───────────────────────────────────────│
  │<─── 钱包已连接 ────────│                        │                          │
  │                       │                        │                          │
  │─── 质押 ETH ──────────>│                        │                          │
  │                       │─── depositETH() ────────>│                          │
  │                       │                        │─── 验证 + 存储 ──────────>│
  │                       │                        │<─── txHash ────────────────│
  │                       │<─── Transaction ────────│                          │
  │<─── 质押成功 ──────────│                        │                          │
  │                       │                        │                          │
  │─── 领取奖励 ──────────>│                        │                          │
  │                       │─── claim(pid) ─────────>│                          │
  │                       │                        │─── 转账 + 事件 ──────────>│
  │                       │                        │<─── txHash ────────────────│
  │                       │<─── Transaction ────────│                          │
  │<─── 奖励已到账 ────────│                        │                          │
```

---

## 3. 核心业务流程

### 3.1 质押流程（Staking）

```
用户发起质押
      ↓
授权合约（ERC20）或直接转账（ETH）
      ↓
调用 deposit() / depositETH()
      ↓
合约执行 updatePool(pid)
      ↓
计算用户待领取奖励 (pendingMetaNode)
      ↓
发放待领取奖励（如有）
      ↓
更新用户质押余额 (stAmount)
      ↓
更新用户已领取奖励 (finishedMetaNode)
      ↓
触发 Deposit 事件
```

**核心公式**：待领取奖励计算
```
pending MetaNode = (user.stAmount * pool.accMetaNodePerST) - user.finishedMetaNode
```

### 3.2 解除质押流程（Unstaking）

```
用户发起解除质押请求
      ↓
调用 unstake(pid, amount)
      ↓
验证用户质押余额充足
      ↓
计算解锁区块高度 = 当前区块 + unstakeLockedBlocks
      ↓
创建 UnstakeRequest 记录
      ↓
更新用户质押余额
      ↓
触发 RequestUnstake 事件
      ↓
等待锁定期结束
      ↓
调用 withdraw(pid)
      ↓
验证解锁区块已到达
      ↓
汇总所有可提取请求
      ↓
转账代币给用户
      ↓
触发 Withdraw 事件
```

### 3.3 奖励领取流程（Claim）

```
用户发起领取奖励
      ↓
调用 claim(pid)
      ↓
合约执行 updatePool(pid)
      ↓
计算待领取奖励
      ↓
验证领取未暂停
      ↓
转账 MetaNode 代币给用户
      ↓
更新用户 finishedMetaNode
      ↓
重置用户 pendingMetaNode 为 0
      ↓
触发 Claim 事件
```

### 3.4 奖励计算流程

```
每个区块触发（或用户操作时）
      ↓
计算时间区间 = 当前区块 - lastRewardBlock
      ↓
计算区块奖励 = timeInterval * MetaNodePerBlock
      ↓
计算池奖励 = 区块奖励 * (poolWeight / totalPoolWeight)
      ↓
更新 accMetaNodePerST = accMetaNodePerST + (池奖励 / stTokenAmount)
      ↓
更新 lastRewardBlock = 当前区块
```

---

## 4. 模块职责说明

### 4.1 智能合约模块

| 合约 | 职责 | 核心功能 |
|------|------|---------|
| **MetaNodeStake** | 质押核心逻辑 | 质押、解质押、领取、奖励计算 |
| **MetaNodeToken** | 奖励代币 | ERC20 代币发行、转账、授权 |

#### MetaNodeStake 合约职责细分

| 功能模块 | 职责说明 |
|---------|---------|
| **池管理** | 添加池、更新池配置、设置权重 |
| **质押管理** | 处理 ETH/ERC20 质押 |
| **解质押管理** | 创建解质押请求、时间锁定、提取 |
| **奖励计算** | 按区块累积奖励、分配到用户 |
| **权限控制** | 管理员角色、升级角色 |
| **状态管理** | 暂停/恢复提现和领取 |

### 4.2 前端模块

| 模块 | 文件路径 | 职责 |
|------|---------|------|
| **页面层** | `src/pages/` | 首页、领取页、提取页 |
| **组件层** | `src/components/` | Header、Layout、UI 组件 |
| **数据层** | `src/hooks/` | 合约交互、奖励计算 |
| **工具层** | `src/utils/` | 合约辅助、环境配置、钱包集成 |

#### 前端核心 Hooks

| Hook | 职责 |
|------|------|
| **useContract** | 获取合约实例 |
| **useRewards** | 计算用户待领取奖励 |
| **useWalletClient** | 获取钱包客户端（wagmi） |

#### 前端工具函数

| 工具 | 职责 |
|------|------|
| **contractHelper** | 合约调用封装 |
| **viem.ts** | viem 客户端配置 |
| **wagmi.ts** | wagmi 配置 |
| **env.ts** | 环境变量管理 |

### 4.3 部署与脚本模块

| 脚本 | 职责 |
|------|------|
| **ignition/modules/MetaNode.js** | 部署 MetaNodeToken |
| **scripts/deploy.js** | 部署 MetaNodeStake |
| **scripts/addPool.js** | 添加 ETH 质押池 |
| **scripts/addERC20Pool.js** | 添加 ERC20 质押池 |
| **scripts/tokenInteract.js** | 代币交互（铸造、转账） |

---

## 5. 数据结构设计

### 5.1 合约数据结构

**Pool（质押池）**：
```solidity
struct Pool {
    address stTokenAddress;    // 质押代币地址
    uint256 poolWeight;        // 池权重（影响奖励分配）
    uint256 lastRewardBlock;   // 上次奖励计算区块
    uint256 accMetaNodePerST;  // 每单位质押代币累积的奖励
    uint256 stTokenAmount;     // 池中总质押量
    uint256 minDepositAmount;  // 最小质押金额
    uint256 unstakeLockedBlocks; // 解质押锁定区块数
}
```

**User（用户）**：
```solidity
struct User {
    uint256 stAmount;         // 用户质押数量
    uint256 finishedMetaNode; // 用户已领取奖励
    uint256 pendingMetaNode;  // 用户待领取奖励
    UnstakeRequest[] requests; // 解质押请求列表
}
```

**UnstakeRequest（解质押请求）**：
```solidity
struct UnstakeRequest {
    uint256 amount;      // 请求解质押数量
    uint256 unlockBlocks; // 解锁区块高度
}
```

### 5.2 状态变量

| 变量 | 类型 | 说明 |
|------|------|------|
| **startBlock** | uint256 | 质押开始区块高度 |
| **endBlock** | uint256 | 质押结束区块高度 |
| **MetaNodePerBlock** | uint256 | 每区块奖励数量 |
| **totalPoolWeight** | uint256 | 所有池权重总和 |
| **withdrawPaused** | bool | 提现暂停标志 |
| **claimPaused** | bool | 领取暂停标志 |
| **pool** | Pool[] | 质押池列表 |
| **user** | mapping | 池ID → 用户地址 → 用户信息 |

### 5.3 事件定义

| 事件 | 触发时机 |
|------|---------|
| **Deposit** | 用户质押成功 |
| **RequestUnstake** | 用户发起解质押请求 |
| **Withdraw** | 用户提取已解锁代币 |
| **Claim** | 用户领取奖励 |
| **AddPool** | 管理员添加质押池 |
| **SetPoolWeight** | 管理员设置池权重 |
| **PauseWithdraw** | 管理员暂停提现 |
| **PauseClaim** | 管理员暂停领取 |

---

## 6. 安全机制

### 6.1 访问控制

| 角色 | 权限 |
|------|------|
| **ADMIN_ROLE** | 添加池、更新配置、暂停功能 |
| **UPGRADE_ROLE** | 合约升级 |
| **DEFAULT_ADMIN_ROLE** | 超级管理员 |

### 6.2 暂停机制

```
暂停提现: pauseWithdraw() → withdrawPaused = true
恢复提现: unpauseWithdraw() → withdrawPaused = false

暂停领取: pauseClaim() → claimPaused = true  
恢复领取: unpauseClaim() → claimPaused = false
```

### 6.3 合约升级

采用 **UUPS 代理模式**：
- 代理合约不变，实现合约可替换
- 升级需 UPGRADE_ROLE 权限
- 支持无缝升级，用户数据不丢失

### 6.4 数学安全

使用 OpenZeppelin 的 SafeMath 替代内置运算：
- `tryMul` / `tryDiv` 进行安全乘法/除法
- 防止溢出/下溢

### 6.5 重入攻击防护

使用 **Checks-Effects-Interactions** 模式：
1. 先检查条件（余额、权限）
2. 再更新状态
3. 最后执行外部调用

---

## 7. 部署架构

### 7.1 部署流程

```
1. 部署 MetaNodeToken 代币合约
      ↓
2. 部署 MetaNodeStake 实现合约
      ↓
3. 部署 UUPS 代理合约，指向实现合约
      ↓
4. 调用 initialize() 初始化合约
      ↓
5. 添加 ETH 质押池（PID=0）
      ↓
6. 可选：添加 ERC20 质押池
```

### 7.2 部署配置

| 配置项 | 说明 |
|--------|------|
| **网络** | Sepolia 测试网 (Chain ID: 11155111) |
| **部署地址** | 存储于 `ignition/deployments/chain-11155111/` |
| **环境变量** | `.env` 中配置 RPC_URL、PRIVATE_KEY |

### 7.3 合约地址

部署后地址存储在：
- `stake-contract/ignition/deployments/chain-11155111/deployed_addresses.json`

---

## 总结

### 架构特点

| 特点 | 说明 |
|------|------|
| **模块化设计** | 合约与前端分离，易于维护 |
| **安全性** | 多层次安全防护（权限、暂停、升级） |
| **可扩展性** | 支持多池、可升级 |
| **用户体验** | 时间锁机制保护用户资金 |

### 技术亮点

1. **动态奖励分配**：通过池权重实现灵活的奖励分配
2. **时间锁保护**：防止恶意提取，增强资金安全性
3. **可升级架构**：支持合约迭代而不影响用户数据
4. **暂停机制**：紧急情况下可快速暂停敏感操作
