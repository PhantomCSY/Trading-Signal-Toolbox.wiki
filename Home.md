> Trading-Signal-Toolbox 是一个包括交易信号回测、分析与评估功能的工具箱

# 常用工具函数
## 1. back_test - 回测函数: 
调用方法：`back_test(asset_value, position, cost)`
> 输入变量：\
> **asset_value**: 1d-array-like; 交易品种的价格数据，一般为收盘价。\
> **position**: 1d-array-like; 每个交易日（或其它单位交易时间）结束时持有的仓位。目前主要支持0和1两种标记方式，0表示空仓，1表示满仓。举例：[0, 1, 1]表示在第一个交易日结束时空仓，至第二个交易日收盘时调整至满仓，并在第三个交易日继续持仓。\
> **cost**: float; 每笔交易的手续费。
***
> 输出变量：\
> **strategy_value**: list; 策略的每日（或其他单位时间）净值，起始值等于asset_value的起始值。

## 2. position2signal - 仓位-交易信号转换函数：
调用方法：`position2signal(position)`
> 输出变量：\
> **position**: 1d-array-like; 0-1表示的仓位序列。\
***
> 输出变量：\
> **signal**: list; 将position转化为 [-1, 0, 1] 型的交易信号。-1表示卖出，1表示买入，0表示仓位不变。举例：position = [0, 1, 1, 1, 0, 0]，对应的signal = [0, 1, 0, 0, -1, 0]。

## 3. evaluate_signal - 交易信号评价函数：
调用方法：`evaluate_signal(asset_value, strategy_value, signal, position, period)`
> 输出变量：\
> **position**: 1d-array-like; 0-1表示的仓位序列。\
***
> 输出变量：\
> **signal**: list; 将position转化为 [-1, 0, 1] 型的交易信号。-1表示卖出，1表示买入，0表示仓位不变。举例：position = [0, 1, 1, 1, 0, 0]，对应的signal = [0, 1, 0, 0, -1, 0]。