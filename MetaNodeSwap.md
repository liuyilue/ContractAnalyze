# MetaNodeSwap DEX 项目架构详解

---

## 一、项目整体架构

### 1.1 架构总览

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           去中心化交易所 DEX                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                  │
│  │  SwapRouter  │    │PositionManager│   │  PoolManager │                  │
│  │  (交易路由)   │    │   (头寸管理)   │   │   (池管理)    │                  │
│  │  ──────────  │    │  ──────────   │   │  ──────────   │                  │
│  │  exactInput  │    │  mint/burn   │   │  createPool  │                  │
│  │  exactOutput │    │  collect     │   │  getAllPools │                  │
│  │  quote*      │    │  (ERC721)    │   │  getPairs    │                  │
│  └──────┬───────┘    └───────┬──────┘   └───────┬──────┘                  │
│         │                    │                   │                         │
│         ▼                    ▼                   ▼                         │
│  ┌──────────────────────────────────────────────────────────────┐          │
│  │                      Factory (工厂合约)                       │          │
│  │  ──────────────────────────────────────────────────────────  │          │
│  │  • createPool()   • getPool()   • parameters()              │          │
│  │  • CREATE2 部署确保地址可预测                                 │          │
│  └──────────────────────────────────────────────────────────────┘          │
│                              │                                             │
│                              ▼                                             │
│  ┌──────────────────────────────────────────────────────────────┐          │
│  │                       Pool (交易池)                          │          │
│  │  ──────────────────────────────────────────────────────────  │          │
│  │  • 核心 AMM 算法实现                                        │          │
│  │  • 价格范围 [tickLower, tickUpper]                          │          │
│  │  • swap/mint/burn/collect                                   │          │
│  └──────────────────────────────────────────────────────────────┘          │
│                              │                                             │
│          ┌───────────────────┼───────────────────┐                        │
│          ▼                   ▼                   ▼                        │
│  ┌───────────┐      ┌───────────┐      ┌───────────┐                     │
│  │  Token0   │      │  Token1   │      │  Position │                     │
│  │  (ERC20)  │      │  (ERC20)  │      │  (流动性)  │                     │
│  └───────────┘      └───────────┘      └───────────┘                     │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                           数学库层 (Libraries)                              │
│  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐          │
│  │BitMath  │ │FullMath  │ │SwapMath  │ │TickMath │ │SqrtPrice │          │
│  │         │ │          │ │          │ │          │ │   Math   │          │
│  └─────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐                      │
│  │Liquidity │ │FixedPoint│ │SafeCast  │ │Transfer  │                      │
│  │  Math    │ │  96/128  │ │          │ │ Helper   │                      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘                      │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 架构层次说明

| 层级 | 组件 | 职责 |
|------|------|------|
| **应用层** | SwapRouter, PositionManager, PoolManager | 用户直接交互入口 |
| **工厂层** | Factory | 池子创建与管理 |
| **核心层** | Pool | AMM 算法核心实现 |
| **数据层** | Token0, Token1, Position | 资产与状态存储 |
| **工具层** | 12 个数学库 | 高精度计算支持 |

---

## 二、核心业务流程

### 2.1 流程总览

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ 1.创建池子   │ --> │ 2.添加流动性 │ --> │ 3.执行交易   │ --> │ 4.提取手续费 │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

### 2.2 流程一：创建交易池

```
用户                  PoolManager             Factory               Pool
  │                       │                      │                    │
  │ createAndInitialize   │                      │                    │
  │ PoolIfNecessary()     │                      │                    │
  ├──────────────────────>│                      │                    │
  │                       │ getPool()            │                    │
  │                       ├─────────────────────>│                    │
  │                       │<─────────────────────┤                    │
  │                       │ 池子已存在?           │                    │
  │                       │         │            │                    │
  │                       │    否 ──┼── createPool()                  │
  │                       │         ├───────────>│                    │
  │                       │         │<───────────┤                    │
  │                       │         │            │ initialize()       │
  │                       │         ├────────────────────────────────>│
  │                       │         │<────────────────────────────────┤
  │                       │ return poolAddress                         │
  ├<──────────────────────┤                      │                    │
  │                       │                      │                    │
```

**关键参数**：
- `token0` / `token1`: 交易对代币地址（要求 token0 < token1）
- `tickLower` / `tickUpper`: 价格范围
- `fee`: 手续费率（如 3000 = 0.3%）
- `sqrtPriceX96`: 初始价格（X96 定点数格式）

### 2.3 流程二：添加流动性

```
用户                PositionManager               Pool                Token
  │                       │                       │                    │
  │ mint()               │                       │                    │
  ├──────────────────────>│                       │                    │
  │                       │ 计算所需代币数量       │                    │
  │                       │                       │                    │
  │                       │ Pool.mint()           │                    │
  │                       ├──────────────────────>│                    │
  │                       │                       │ 计算 amount0/amount1│
  │                       │                       │<───────────────────┤
  │                       │                       │                    │
  │                       │ IMintCallback         │                    │
  │                       │<──────────────────────│                    │
  │                       │                       │                    │
  │                       │ transferFrom()        │                    │
  │                       ├───────────────────────────────────────────>│
  │                       │                       │                    │
  │                       │ ERC721._mint()        │                    │
  │                       │ (铸造 NFT 头寸)        │                    │
  ├<──────────────────────┤                       │                    │
  │                       │                       │                    │
```

**流动性计算公式**（当前价格在区间内）：
```
amount0 = L * (1/sqrt(price) - 1/sqrt(upper))
amount1 = L * (sqrt(price) - sqrt(lower))
```

### 2.4 流程三：执行交易

```
用户                  SwapRouter                   Pool                Token
  │                       │                       │                    │
  │ exactInput()          │                       │                    │
  ├──────────────────────>│                       │                    │
  │                       │ 遍历 indexPath        │                    │
  │                       │                       │                    │
  │                       │ Pool.swap()           │                    │
  │                       ├──────────────────────>│                    │
  │                       │                       │                    │
  │                       │                       │ 计算交易数量        │
  │                       │                       │ SwapMath.computeSwapStep│
  │                       │                       │                    │
  │                       │                       │ 更新价格 tick       │
  │                       │                       │                    │
  │                       │                       │ 计算手续费          │
  │                       │                       │                    │
  │                       │ ISwapCallback         │                    │
  │                       │<──────────────────────│                    │
  │                       │                       │                    │
  │                       │ transferFrom()        │                    │
  │                       ├───────────────────────────────────────────>│
  │                       │                       │                    │
  │                       │                       │ transfer()         │
  │                       │                       ├───────────────────>│
  │                       │                       │                    │
  ├<──────────────────────┤                       │                    │
  │                       │                       │                    │
```

**交易核心公式**（基于恒定乘积 AMM）：
```
x * y = k
Δy = y - k / (x + Δx * (1 - fee))
```

### 2.5 流程四：提取手续费

```
用户                PositionManager               Pool                Token
  │                       │                       │                    │
  │ collect()            │                       │                    │
  ├──────────────────────>│                       │                    │
  │                       │ 计算应得手续费         │                    │
  │                       │                       │                    │
  │                       │ Pool.collect()        │                    │
  │                       ├──────────────────────>│                    │
  │                       │                       │                    │
  │                       │                       │ transfer()         │
  │                       │                       ├───────────────────>│
  │                       │                       │                    │
  ├<──────────────────────┤                       │                    │
  │                       │                       │                    │
```

**手续费计算公式**：
```
feeGrowth = feeGrowthGlobal - feeGrowthInsideLast
tokensOwed = feeGrowth * liquidity / Q128
```

---

## 三、主要模块职责

### 3.1 模块职责矩阵

| 模块 | 职责 | 核心方法 | 关键状态 |
|------|------|----------|----------|
| **PoolManager** | 池子管理入口 | `createAndInitializePoolIfNecessary()`, `getAllPools()`, `getPairs()` | pools[], pairs[] |
| **PositionManager** | 头寸 NFT 管理 | `mint()`, `burn()`, `collect()`, `getPositionInfo()` | positions[tokenId] |
| **SwapRouter** | 交易路由 | `exactInput()`, `exactOutput()`, `quoteExactInput()`, `quoteExactOutput()` | - |
| **Factory** | 池子工厂 | `createPool()`, `getPool()`, `parameters()` | getPool[token0][token1][index] |
| **Pool** | AMM 核心 | `swap()`, `mint()`, `burn()`, `collect()`, `initialize()` | sqrtPriceX96, tick, liquidity |

### 3.2 PoolManager - 池子管理器

**职责**：
- 作为用户创建池子的统一入口
- 维护所有池子的索引和元数据
- 提供池子查询接口

**继承关系**：`PoolManager` → `Factory`

**核心数据结构**：
```solidity
struct PoolInfo {
    address token0;      // 代币0地址
    address token1;      // 代币1地址
    uint32 index;        // 池子序号
    int24 fee;           // 手续费率
    int24 tickLower;     // 价格下限
    int24 tickUpper;     // 价格上限
    int24 tick;          // 当前tick
    uint160 sqrtPriceX96; // 当前价格
    uint128 liquidity;   // 流动性
}
```

### 3.3 PositionManager - 头寸管理器

**职责**：
- 将流动性头寸表示为 ERC721 NFT
- 管理用户的流动性增减
- 处理手续费提取

**核心数据结构**：
```solidity
struct PositionInfo {
    address owner;        // 头寸所有者
    address token0;       // 代币0
    address token1;       // 代币1
    uint32 index;         // 池子序号
    uint24 fee;          // 手续费率
    uint128 liquidity;    // 流动性数量
    int24 tickLower;      // 价格下限
    int24 tickUpper;      // 价格上限
    uint256 tokensOwed0; // 可提取 token0
    uint256 tokensOwed1; // 可提取 token1
}
```

### 3.4 SwapRouter - 交易路由器

**职责**：
- 支持多池子路径交易
- 提供价格预估功能
- 处理交易的路由选择

**路由逻辑**：
```
indexPath = [0, 1, 2]  // 按顺序通过三个池子
对于每个池子:
    计算可交易数量
    如果达到用户要求 → 结束
    如果触及价格限制 → 切换下一个池子
```

### 3.5 Factory - 工厂合约

**职责**：
- 使用 CREATE2 部署 Pool 合约
- 维护池子地址映射
- 提供参数传递机制

**地址计算**：
```
poolAddress = CREATE2(factory, salt, bytecode)
salt = hash(token0, token1, index)
```

### 3.6 Pool - 核心交易池

**职责**：
- 实现 AMM 核心算法
- 管理价格和流动性状态
- 处理 swap/mint/burn/collect 操作

**核心状态变量**：
| 变量 | 类型 | 说明 |
|------|------|------|
| `sqrtPriceX96` | uint160 | 当前价格（X96 格式） |
| `tick` | int24 | 当前价格对应的 tick |
| `liquidity` | uint128 | 总流动性 |
| `feeGrowthGlobal0X128` | uint256 | token0 累计手续费 |
| `feeGrowthGlobal1X128` | uint256 | token1 累计手续费 |

**Position 结构**（每个地址一个）：
```solidity
struct Position {
    uint128 liquidity;              // 该地址的流动性
    uint128 tokensOwed0;            // 待提取 token0
    uint128 tokensOwed1;            // 待提取 token1
    uint256 feeGrowthInside0LastX128; // 上次手续费快照
    uint256 feeGrowthInside1LastX128;
}
```

---

## 四、价格机制详解

### 4.1 Tick 与价格的关系

```
价格 P = 1.0001^tick
tick = log1.0001(P)

例如:
tick = 0    → P = 1
tick = 100  → P ≈ 1.01
tick = 10000 → P ≈ 2.718 (自然常数 e)
```

### 4.2 X96 定点数格式

```
sqrtPriceX96 = sqrt(P) * 2^96

例如:
P = 10000
sqrt(P) = 100
sqrtPriceX96 = 100 * 2^96
```

### 4.3 价格范围限制

```
Pool 初始化时必须满足:
tickLower ≤ tick < tickUpper

交易时价格不能超出此范围，否则交易会停止或部分成交。
```

---

## 五、数据流向图

```
用户操作                  合约调用                    状态变更
─────────────────────────────────────────────────────────────────
创建池子   ──> PoolManager.create() ──> Factory.createPool() ──> Pool 部署
                                          └─> Pool.initialize()

添加流动性 ──> PositionManager.mint() ──> Pool.mint() ──> liquidity++
                                                          tokensOwed 更新

执行交易   ──> SwapRouter.exactInput() ──> Pool.swap() ──> sqrtPriceX96 更新
                                                          feeGrowthGlobal 更新

提取手续费 ──> PositionManager.collect() ──> Pool.collect() ──> tokensOwed 清零
                                                                 Token 转账
```

---

## 六、总结

### 6.1 架构特点

| 特点 | 说明 |
|------|------|
| **分层设计** | 应用层 → 工厂层 → 核心层 → 数据层 |
| **职责分离** | 每个合约职责单一，易于维护 |
| **可扩展性** | 支持多池子、多费率、多价格区间 |
| **安全性** | 回调机制确保代币安全转入 |

### 6.2 核心创新

1. **价格范围限制**：每个池子定义明确的交易价格区间
2. **多池子支持**：相同交易对可创建多个不同参数的池子
3. **简化手续费**：按流动性贡献直接分配
