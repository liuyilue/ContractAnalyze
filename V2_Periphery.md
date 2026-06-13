
# Uniswap V2 Periphery 项目架构详解

---

## 一、项目概述

### 1.1 项目定位

**Uniswap V2 Periphery** 是 Uniswap V2 去中心化交易所的**周边合约层**，作为用户与核心合约（v2-core）之间的桥梁，提供友好的交互接口和高级功能。

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户/前端应用                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Uniswap V2 Periphery (本项目)                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐    │
│  │  Router02   │  │  Migrator   │  │    Libraries       │    │
│  │ (核心入口)  │  │ (V1迁移)    │  │ (计算工具)         │    │
│  └─────────────┘  └─────────────┘  └─────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Uniswap V2 Core (外部依赖)                     │
│  ┌─────────────┐  ┌─────────────┐                             │
│  │   Factory   │  │    Pair     │                             │
│  │ (创建配对)  │  │ (交易对)    │                             │
│  └─────────────┘  └─────────────┘                             │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 核心依赖关系

| 依赖包 | 版本 | 职责 |
|--------|------|------|
| `@uniswap/v2-core` | 1.0.0 | 提供 Factory 和 Pair 核心合约 |
| `@uniswap/lib` | 4.0.1-alpha | 提供 TransferHelper 等工具函数 |

---

## 二、项目整体架构

### 2.1 架构层次图

```
                              应用层
                                │
           ┌────────────────────┼────────────────────┐
           ▼                    ▼                    ▼
     [Router入口层]       [迁移工具层]        [示例合约层]
     ├─ Router01         ├─ Migrator        ├─ FlashSwap
     └─ Router02         └─ (V1→V2)         ├─ OracleSimple
                                            ├─ SlidingWindowOracle
                                            ├─ SwapToPrice
                                            └─ ComputeLiquidityValue
           │                    │
           └────────────────────┼────────────────────┘
                                ▼
                        [工具库层]
                        ├─ UniswapV2Library
                        ├─ UniswapV2LiquidityMathLibrary
                        ├─ UniswapV2OracleLibrary
                        └─ SafeMath
                                │
                                ▼
                        [接口定义层]
                        ├─ IUniswapV2Router01/02
                        ├─ IUniswapV2Migrator
                        ├─ IERC20 / IWETH
                        └─ V1/ (兼容接口)
                                │
                                ▼
                        [外部核心层]
                        └─ @uniswap/v2-core
```

### 2.2 模块职责划分

| 层级 | 模块 | 职责说明 |
|------|------|----------|
| **入口层** | Router01/Router02 | 用户交互入口，处理流动性和交换请求 |
| **迁移层** | Migrator | V1 流动性迁移到 V2 |
| **工具库层** | Libraries | 价格计算、流动性数学、预言机工具 |
| **接口层** | Interfaces | 定义标准接口，实现合约抽象 |
| **示例层** | Examples | 展示高级用法（闪电交换、预言机等） |

---

## 三、核心业务流程

### 3.1 流程总览

```
┌─────────────────────────────────────────────────────────────────────┐
│                      三大核心业务流程                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────┐    ┌──────────────────┐    ┌───────────────┐ │
│  │  添加流动性       │    │    代币交换      │    │   移除流动性   │ │
│  │  addLiquidity    │    │    swap*         │    │ removeLiquidity│ │
│  └────────┬─────────┘    └────────┬─────────┘    └───────┬───────┘ │
│           │                       │                       │         │
│           ▼                       ▼                       ▼         │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │                      Router 入口                              │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                              │                                     │
│                              ▼                                     │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │              Library 计算 → Factory/Pair 执行                   │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.2 业务流程详解

#### 流程一：添加流动性（addLiquidity）

```
用户调用 addLiquidity()
        │
        ▼
┌─────────────────────────────────┐
│ 1. 检查 Pair 是否存在          │
│    → 不存在则调用 Factory       │
│       → createPair(tokenA,B)   │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│ 2. 获取当前储备量              │
│    → getReserves(tokenA,B)     │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│ 3. 计算最优配比                │
│    → quote(amountA, resA, resB)│
│    → 确保满足 amountAMin/BMin  │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│ 4. 转移代币到 Pair             │
│    → safeTransferFrom()        │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│ 5. 铸造 LP Token               │
│    → pair.mint(to)             │
│    → 返回 liquidity 数量       │
└─────────────────────────────────┘
```

#### 流程二：代币交换（swapExactTokensForTokens）

```
用户调用 swapExactTokensForTokens(amountIn, amountOutMin, path[], to, deadline)
        │
        ▼
┌─────────────────────────────────┐
│ 1. 计算期望输出                │
│    → getAmountsOut(amountIn,   │
│                    path)       │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│ 2. 验证 deadline              │
│    → ensure(deadline)          │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│ 3. 转移输入代币到首个 Pair     │
│    → safeTransferFrom()        │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│ 4. 遍历路径执行交换            │
│    → for each hop in path:     │
│        pair.swap(amountOut,    │
│                  recipient)    │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│ 5. 返回各跳实际数量            │
│    → return amounts[]          │
└─────────────────────────────────┘
```

**路径示例**: `path = [WETH, USDC, DAI]`
- Hop 1: WETH → USDC（在 WETH-USDC Pair）
- Hop 2: USDC → DAI（在 USDC-DAI Pair）

#### 流程三：移除流动性（removeLiquidity）

```
用户调用 removeLiquidity(tokenA, tokenB, liquidity, amountAMin/BMin, to, deadline)
        │
        ▼
┌─────────────────────────────────┐
│ 1. 转移 LP Token 到 Pair       │
│    → safeTransferFrom()        │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│ 2. 销毁 LP Token               │
│    → pair.burn(to)             │
│    → 返回 amountA, amountB     │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│ 3. 验证最小数量                │
│    → require(amountA >= minA)  │
│    → require(amountB >= minB)  │
└─────────────────────────────────┘
```

#### 流程四：ETH 特殊处理

```
ETH 相关操作（addLiquidityETH/swapExactETHForTokens）
        │
        ▼
┌─────────────────────────────────┐
│ 1. 用户发送 ETH                │
│    → msg.value = ETH amount    │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│ 2. 转换为 WETH                 │
│    → WETH.deposit{value: x}()  │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│ 3. 执行标准逻辑                │
│    → 同 ERC20 流程             │
└─────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────┐
│ 4. 退款多余 ETH                │
│    → safeTransferETH()         │
└─────────────────────────────────┘
```

---

## 四、主要模块职责详解

### 4.1 Router 模块（核心入口）

#### UniswapV2Router02

**职责**: 作为用户与 Uniswap V2 交互的统一入口

| 功能分类 | 函数 | 职责说明 |
|----------|------|----------|
| **流动性添加** | `addLiquidity` | ERC20/ERC20 流动性添加 |
| | `addLiquidityETH` | ERC20/ETH 流动性添加 |
| **流动性移除** | `removeLiquidity` | 标准移除 |
| | `removeLiquidityETH` | ETH 对移除 |
| | `removeLiquidityWithPermit` | EIP-712 签名授权移除 |
| **代币交换** | `swapExactTokensForTokens` | 精确输入 |
| | `swapTokensForExactTokens` | 精确输出 |
| | `swapExactETHForTokens` | ETH 买代币 |
| | `swapExactTokensForETH` | 代币卖 ETH |
| **查询** | `getAmountsOut` | 多跳输出计算 |
| | `getAmountsIn` | 多跳输入计算 |
| | `quote` | 等值计算 |

**核心状态变量**:
```solidity
address public immutable factory;  // 指向 v2-core Factory
address public immutable WETH;     // WETH 合约地址
```

**安全机制**:
- `ensure(deadline)`: 过期交易防护
- `amountMin`: 滑点保护
- `TransferHelper`: 安全转账

### 4.2 Library 模块（工具库）

#### UniswapV2Library

**职责**: 核心数学计算和状态查询

| 函数 | 功能说明 |
|------|----------|
| `sortTokens` | 代币地址排序（确保一致性） |
| `pairFor` | CREATE2 计算 Pair 地址 |
| `getReserves` | 获取 Pair 储备量 |
| `quote` | 计算等值代币数量 |
| `getAmountOut` | 单跳输出计算 |
| `getAmountIn` | 单跳输入计算 |
| `getAmountsOut` | 多跳输出计算 |
| `getAmountsIn` | 多跳输入计算 |

**核心公式**:
```solidity
// 交易输出（0.3% 手续费）
amountOut = (amountIn * 997 * reserveOut) / (reserveIn * 1000 + amountIn * 997)

// 等值计算
amountB = amountA * reserveB / reserveA
```

#### UniswapV2LiquidityMathLibrary

**职责**: 流动性价值计算（抗三明治攻击）

| 函数 | 功能说明 |
|------|----------|
| `computeProfitMaximizingTrade` | 计算最优套利方向 |
| `getReservesAfterArbitrage` | 获取套利后储备量 |
| `getLiquidityValueAfterArbitrageToPrice` | 抗操纵的流动性估值 |

#### UniswapV2OracleLibrary

**职责**: 价格预言机工具

| 函数 | 功能说明 |
|------|----------|
| `currentCumulativePrices` | 获取累积价格（支持时间推进模拟） |

#### SafeMath

**职责**: 安全数学运算（防止溢出/下溢）

### 4.3 Migrator 模块（V1迁移）

#### UniswapV2Migrator

**职责**: 将 Uniswap V1 流动性迁移到 V2

**迁移流程**:
```
1. 从 V1 Exchange 提取流动性
2. 调用 V2 Router 添加流动性
3. 退还多余代币
```

### 4.4 Example 模块（示例合约）

| 合约 | 功能说明 |
|------|----------|
| `ExampleFlashSwap` | 闪电交换套利示例 |
| `ExampleOracleSimple` | 固定窗口 TWAP 预言机 |
| `ExampleSlidingWindowOracle` | 滑动窗口预言机 |
| `ExampleSwapToPrice` | 按最优价格交换 |
| `ExampleComputeLiquidityValue` | 流动性价值计算演示 |

### 4.5 Interface 模块（接口定义）

| 接口 | 定义内容 |
|------|----------|
| `IUniswapV2Router01` | Router 基础接口 |
| `IUniswapV2Router02` | Router 扩展接口（支持转账费代币） |
| `IUniswapV2Migrator` | 迁移工具接口 |
| `IERC20` | 标准 ERC20 接口 |
| `IWETH` | WETH 接口 |
| `V1/*` | V1 兼容接口 |

---

## 五、数据流分析

### 5.1 添加流动性数据流向

```
用户地址 ──→ Router ──→ Pair ──→ 状态更新
   │              │           │
   ├─ tokenA ────→│           │
   ├─ tokenB ────→│           │
   │              └──→ mint() ─→
   │                          │
   ←──────── liquidity ←───────┘
```

### 5.2 代币交换数据流向

```
用户地址 ──→ Router ──→ Pair1 ──→ Pair2 ──→ ... ──→ 接收地址
   │              │          │          │
   ├─ input ────→│          │          │
   │              └──→ swap()→──→ swap()→──→
   │                                          │
   ←────────────── amounts[] ←────────────────┘
```

### 5.3 预言机数据流向

```
Pair 状态 ──→ OracleLibrary ──→ 累积价格 ──→ 用户查询
     │                              │
     ├─ reserve0                   ├─ price0Cumulative
     ├─ reserve1                   ├─ price1Cumulative
     └─ blockTimestamp             └─ blockTimestampLast
```

---

## 六、关键设计模式

### 6.1 设计模式应用

| 模式 | 应用位置 | 作用 |
|------|----------|------|
| **代理模式** | Router 层 | 统一入口，转发请求到核心合约 |
| **工厂模式** | Factory (v2-core) | 动态创建 Pair 合约 |
| **CREATE2** | `pairFor()` | 确定性地址计算 |
| **EIP-712** | `*WithPermit` | 签名授权，节省 Gas |
| **检查-效果-交互** | 所有外部函数 | 防止重入攻击 |

### 6.2 安全性设计

| 安全机制 | 实现方式 | 防护目标 |
|----------|----------|----------|
| **Deadline** | `ensure()` 修饰器 | 防止过期交易重放 |
| **滑点保护** | `amountMin` 参数 | 防止价格波动损失 |
| **SafeMath** | 数学运算封装 | 防止整数溢出 |
| **安全转账** | TransferHelper | 处理异常代币 |
| **重入防护** | CEI 模式 | 防止递归调用攻击 |

---

## 七、扩展性设计

### 7.1 版本兼容

```
Router02 继承 Router01
        │
        ├─ 保留所有 Router01 功能
        └─ 添加新功能：
           ├─ 支持转账费代币
           └─ 扩展接口
```

### 7.2 模块化架构

```
┌─────────────────────────────────────────┐
│  Router (业务逻辑)                       │
├─────────────────────────────────────────┤
│  Library (纯计算)                        │
├─────────────────────────────────────────┤
│  Interface (抽象接口)                    │
└─────────────────────────────────────────┘
```

### 7.3 跨链兼容

通过接口抽象，可适配不同 EVM 兼容链：
- Ethereum Mainnet
- BSC
- Polygon
- Arbitrum

---

## 八、总结

### 8.1 架构优势

| 维度 | 优势说明 |
|------|----------|
| **易用性** | 统一 Router 入口，简化用户交互 |
| **安全性** | 多重安全机制，经过实战检验 |
| **扩展性** | 模块化设计，易于添加新功能 |
| **效率** | Gas 优化，降低交易成本 |
| **兼容性** | 支持 V1 迁移，向后兼容 |

### 8.2 技术亮点

1. **CREATE2 确定性地址**: 无需部署即可预知 Pair 地址
2. **EIP-712 签名授权**: 节省一次 approve 交易的 Gas
3. **多跳交易支持**: 自动路由最优路径
4. **TransferHelper**: 统一处理 ERC20 转账异常
