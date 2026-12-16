# HP — 高精度运算库（High Precision）

[![License](https://img.shields.io/badge/license-GPLv3-green)]()
[![C++](https://img.shields.io/badge/C++-11%2B-orange)]()
[![Dependency](https://img.shields.io/badge/dependencies-none-blue)]()
[![Version](https://img.shields.io/badge/version-1.5.8-lightgrey)]()

一个用纯 C++ 头文件实现的高精度整数与小数运算库，支持任意长度的四则运算、取模、快速幂、开方、三角函数与常数计算，**零外部依赖**，只需包含头文件即可使用。

当前版本：**v1.5.8**（2026-12-16）

## 简介

传统的 `int`、`long long`、`double` 在处理超大整数或高精度小数时会溢出、丢精度。HP 用逐位存储的方式保存数值，从底层手写了加减乘除、比较、输入输出与高速乘法，解决溢出和精度丢失问题。

- **`HP_int`**：任意精度整数，支持负数、取模、自增自减与大小比较
- **`HP_dec`**：任意精度小数，支持四则运算、四舍五入与全局精度控制
- **数学模块**：快速幂、π、自然常数 e、正弦、余弦、正切、指数、开方
- **激活函数**：`sigmoid` / `tanh` / `relu`，可直接用于神经网络训练
- **高速乘法**：朴素 / Karatsuba / NTT 三级自适应，按位数自动选择

## 目录结构

```
high-precision/
├── HPannex.h    # 总入口（伞式头文件，含整数 ↔ 小数转换）
├── HPint.h      # 高精度整数 HP_int 实现（含 NTT 乘法）
├── HPdec.h      # 高精度小数 HP_dec 实现
├── HPmath.h     # 数学函数：幂、π、e、三角、开方、激活函数
├── update.bat   # Windows 一键更新器
├── update.sh    # Linux / macOS 一键更新器
├── update.md    # 更新日志
├── .gitignore
├── LICENSE      # GPLv3 开源许可证
└── README.md
```

## 编译要求

- C++11 或更高标准
- 无第三方库依赖
- 头文件方式引入，无需单独编译

## 快速开始

### 引入头文件

把所有 `.h` 文件放到项目目录，源文件开头写：

```cpp
#include "HPannex.h"
using namespace std;
```

### 高精度整数

```cpp
#include "HPannex.h"
using namespace std;

int main() {
    HP_int a = create_hp("123456789012345678901234567890");
    HP_int b = create_hp("98765432109876543210");

    cout << a + b << endl;   // 加法
    cout << a - b << endl;   // 减法（支持负数）
    cout << a * b << endl;   // 乘法
    cout << a / b << endl;   // 除法
    cout << a % b << endl;   // 取模

    // 快速幂：2^100
    cout << pow(create_hp("2"), create_hp("100")) << endl;

    HP_int c = 10;           // 也可直接用整数赋值
    c += 5;
    cout << c << endl;       // 15
    return 0;
}
```

### 高精度小数

```cpp
#include "HPannex.h"
using namespace std;

int main() {
    HP_dec d1 = create_hp_dec("5.08320474913");
    HP_dec d2 = create_hp_dec("2.562391563502");

    cout << d1 + d2 << endl;  // 加法
    cout << d1 - d2 << endl;  // 减法
    cout << d1 * d2 << endl;  // 乘法
    cout << d1 / d2 << endl;  // 除法

    cout << hp_round(d1, 10) << endl;  // 保留 10 位小数
    return 0;
}
```

### 数学函数

```cpp
#include "HPannex.h"
using namespace std;

int main() {
    cout << hp_pi(50) << endl;  // 圆周率，取 50 位
    cout << e(30) << endl;      // 自然常数 e，取 30 位

    HP_dec x = create_hp_dec("0.5");
    cout << hp_sin(x) << endl;  // 正弦
    cout << hp_cos(x) << endl;  // 余弦
    cout << tan(x)    << endl;  // 正切
    cout << exp(x)    << endl;  // 指数 e^x
    cout << sqrt(x)   << endl;  // 开方

    cout << sigmoid(x) << endl; // 1 / (1 + e^-x)
    cout << tanh(x)    << endl; // 双曲正切
    cout << relu(x)    << endl; // max(x, 0)
    return 0;
}
```

## API 参考

### HP_int — 高精度整数

| 接口 | 说明 |
|------|------|
| `create_hp(str)` / `create_hp(ll)` | 用字符串或 `long long` 创建整数 |
| `HP_int a = 10;` | 直接用整数赋值 |
| `a + b` / `a - b` / `a * b` / `a / b` / `a % b` | 四则运算与取模 |
| `a += b` / `-=` / `*=` / `/=` / `%=` | 复合赋值 |
| `++a` / `a++` / `--a` / `a--` | 自增自减 |
| `a == b` / `!=` / `<` / `>` / `<=` / `>=` | 大小比较（支持与 `int`、`long long` 混用） |
| `abs(a)` | 绝对值 |
| `hp_div2(a)` | 除以 2（内部快速路径） |
| `is_zero()` / `isOdd()` / `is_valid()` | 判零 / 判奇数 / 校验数据合法性 |
| `trim_zeros()` | 去掉前导零 |
| `to_string()` | 转为十进制字符串 |
| `HI_TO_LL(a)` | 转换为 `long long`（越界抛异常） |
| `cout << a` / `cin >> a` | 输入输出流 |

### HP_dec — 高精度小数

| 接口 | 说明 |
|------|------|
| `create_hp_dec(str)` | 用字符串创建小数 |
| `d1 + d2` / `-` / `*` / `/` | 四则运算 |
| `d1 += d2` / `-=` / `*=` / `/=` | 复合赋值 |
| `++d` / `--d` | 自增自减 |
| `d1 == d2` / `!=` / `<` / `>` / `<=` / `>=` | 大小比较（支持与 `HP_int`、`long long` 混用） |
| `hp_round(d, n)` | 四舍五入到 `n` 位小数 |
| `precision` | 全局精度控制（`HP_int`，默认 `-1` 表示不截断） |
| `trim_tail_frac()` | 去掉末尾多余的 0 |
| `is_zero()` / `is_valid()` / `to_string()` | 判零 / 校验 / 转字符串 |
| `cout << d` / `cin >> d` | 输入输出流 |

### 类型转换

```cpp
HP_dec HPI_to_HPD(const HP_int& x);  // 整数转小数
HP_int HPD_to_HPI(const HP_dec& x);  // 小数转整数（取整）
```

### 数学函数

| 函数 | 说明 |
|------|------|
| `pow(HP_int base, HP_int exp)` | 整数快速幂 |
| `pow(HP_dec base, HP_int exp)` | 小数快速幂（负指数走牛顿倒数） |
| `hp_pi(digits)` | 圆周率，`digits` 为有效位数 |
| `e(digits)` | 自然常数 e |
| `hp_sin(x)` / `hp_cos(x)` / `tan(x)` | 三角函数 |
| `exp(x)` | 指数函数 e^x |
| `sqrt(x)` | 平方根（负数抛异常） |
| `sigmoid(x)` / `tanh(x)` / `relu(x)` | 激活函数 |

## 内部实现

### 存储结构

`HP_int` 用 `vector<int>` 逐位存储十进制数字，最高位在 `v[0]`，符号用独立字段 `PANNI` 表示，不混进数值位。`HP_dec` 在此基础上增加 `frac` 数组存放小数位，小数点位置不占存储空间。

这样设计的取舍：

- **好处**：十进制输入输出是 O(n) 直接搬运，不需要反复除以 10 取余；调试时 `v` 里每个 `int` 就是一个可见的十进制位
- **代价**：同样位宽下 limb 数量多，大数乘除的常数比紧凑打包的实现更大

### 乘法实现

整数乘法按十进制位数自适应选择三种算法：

| 位数 | 算法 | 复杂度 |
|------|------|--------|
| ≤ 64 位 | 朴素竖式乘法 | O(n²) |
| ≤ 1024 位 | Karatsuba 分治乘法 | O(n^1.585) |
| > 1024 位 | NTT 快速数论变换 | O(n log n) |

NTT 参数：模数 `NTT_MOD = 2013265921`（= 15 × 2²⁷ + 1），原根 `NTT_ROOT = 31`，单模数单线程。

> 性能提示：三级算法的切换阈值是按经验设定的，实际最优交叉点随数据分布变化。如果你在自己的负载上发现某一段反而变慢，可以调整 `HPint.h` 中 `operator*` 里的两个阈值常量。

### 除法实现

`HP_int::operator/` 用**牛顿迭代求定点倒数**再相乘，而不是逐位试商：

1. `hp_fixed_inv` 用浮点粗估初值，做 `y ← y · (2 − b·y)` 迭代到收敛
2. 与被除数相乘后截取商的整数部分
3. 用带位移的批量减法完成最后的余数修正，避免逐 1 递减

这套路径让 1000 位除 500 位从早期的数十秒降到毫秒级。

## 一键更新

仓库自带更新器，可自动拉取最新头文件：

- **Windows**：双击运行 `update.bat`
- **Linux / macOS**：终端执行 `bash update.sh`

更新器会先自我更新，再按线上文件清单下载全部头文件。

## 应用场景

- **算法竞赛**：超过 64 位范围的整数处理
- **精确计算**：需要避免浮点误差的小数运算
- **科学计算**：超高精度常数与三角函数
- **手写神经网络**：用 `HP_dec` 做梯度累加、用 `sigmoid` / `tanh` 做激活，避免 double 在极端量级下的精度损失

## 版本

| 版本 | 说明 |
|------|------|
| v1.5.8 | 当前版本：README 与代码对齐，补全 `sqrt` / `sigmoid` / `tanh` / `relu` 与内部接口说明 |
| v1.5.7 | 除法牛顿求逆路径与批量修正 |
| v1.5.6 | √ 与 NTT 修正，负数开方抛异常 |
| v1.5.3 | 线上标签版本 |

历史细节见 `update.md`。

## 许可证

本项目采用 **GPLv3 许可证** 开源，详见 `LICENSE`。

## 仓库地址

- Gitee：<https://gitee.com/High_P/high-precision>
- GitHub 镜像：<https://github.com/High3p/c-high-precision>