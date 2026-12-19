---
title: 线性代数：实对称矩阵对角化与二次型基础
description: 整理对合矩阵相似对角化与秩一矩阵特征值、实对称矩阵的正交相似对角化方法与例题、二次型定义与配方法化标准形，以及二次型的实对称矩阵表示。
tags: [线性代数, 课程笔记]
pubDatetime: 2026-12-19T21:36:00+08:00
draft: false
featured: false
---

> 来源：Goodnotes《线性代数》原第 93～95 页，对应日期导出 `线性代数12.19.pdf` 第 1～3 页。文末手稿 `note_linalg_15.pdf` 共 3 页，按原页序排列。

## **1. 相似对角化补充与特殊矩阵特征值（原第 93 页）**

### **例（对合矩阵 $A^2 = E$ 的相似对角化）**

设 $A \in P^{n \times n}$（数域 $P$ 满足 $2 \neq 0$，如 $\mathbb{R}$ 或 $\mathbb{C}$）且 $A^2 = E$，求证：
1. $r(E + A) + r(E - A) = n$；
2. $A$ 与对角矩阵 $\begin{pmatrix} E_s & 0 \\ 0 & -E_t \end{pmatrix}$ 相似，其中 $s = n - r(E - A)$，$t = r(E - A)$。

**证明：**
1. 一方面，由秩的次可加性：

   $$
   r(E + A) + r(E - A) \geq r\big((E + A) + (E - A)\big) = r(2E) = n;
   $$

   另一方面，$(E + A)(E - A) = E - A^2 = O$，由 $XY = O \implies r(X) + r(Y) \leq n$ 得

   $$
   r(E + A) + r(E - A) \leq n.
   $$

   综合两式即得 $r(E + A) + r(E - A) = n$。

2. 设 $\lambda$ 是 $A$ 的特征值、$\xi \neq \theta$ 为对应特征向量，则 $A\xi = \lambda\xi \implies \xi = A^2\xi = \lambda^2\xi \implies \lambda = \pm 1$。设 $\lambda = 1$ 为 $s$ 重根、$\lambda = -1$ 为 $n - s$ 重根（代数重数）。由几何重数不超过代数重数：
   - 对 $\lambda = 1$：$(E - A)x = 0$ 的基础解系个数 $n - r(E - A) \leq s \implies r(E - A) \geq n - s$；
   - 对 $\lambda = -1$：$(-E - A)x = 0$ 的基础解系个数 $n - r(E + A) \leq n - s \implies r(E + A) \geq s$。

   两式相加得 $r(E - A) + r(E + A) \geq n$。结合 (1) 知上式必取等号，从而上述两个不等式均取等号，即

   $$
   n - r(E - A) = s, \qquad n - r(E + A) = n - s = r(E - A) = t.
   $$

   每个特征值的几何重数均等于代数重数，故 $A$ 可相似对角化，且与 $\begin{pmatrix} E_s & 0 \\ 0 & -E_t \end{pmatrix}$ 相似。

---

### **矩阵多项式相似与秩 1 矩阵特征值**

- **矩阵多项式相似：** 若 $P^{-1}AP = B$，则对任意正整数 $k$ 有 $P^{-1}A^k P = B^k$，从而对任意多项式 $g(x)$ 有 $P^{-1}g(A)P = g(B)$。例如 $P^{-1}(A^2 + 3A - E)P = B^2 + 3B - E$；若 $A$ 可对角化（特征值 $\lambda_1, \lambda_2, \lambda_3$），则

  $$
  P^{-1}(A^2 + 3A + 2E)P = \operatorname{diag}\big(\lambda_1^2 + 3\lambda_1 + 2,\ \lambda_2^2 + 3\lambda_2 + 2,\ \lambda_3^2 + 3\lambda_3 + 2\big).
  $$

- **秩 1 矩阵的特征值（重要结论）：** 设 $A \in P^{n \times n}$，则 $r(A) = 1 \iff A = \alpha\beta^{\mathsf T}$（其中 $\alpha, \beta \in P^{n \times 1}$ 均为非零列向量）。此时 $A$ 的特征值为

  $$
  \lambda_1 = \cdots = \lambda_{n-1} = 0, \qquad \lambda_n = \operatorname{tr}(A) = \beta^{\mathsf T}\alpha.
  $$

---

## **2. 实对称矩阵的正交相似对角化（原第 93～94 页）**

### **2.1 核心性质与定理**

- **性质 7：** $n$ 阶实对称矩阵必有 $n$ 个实特征值（重根按重数计算），且特征向量均可取为实向量。
- **性质 8：** 实对称矩阵属于不同特征值的实特征向量必正交。
- **定理 5（实对称矩阵正交相似对角化）：** 任一 $n$ 阶实对称矩阵 $A$ 均可在 $\mathbb{R}$ 上相似对角化，且存在 $n$ 阶**正交矩阵** $U$（满足 $UU^{\mathsf T} = U^{\mathsf T}U = E$，即 $U^{-1} = U^{\mathsf T}$，列向量构成 $\mathbb{R}^n$ 的标准正交基），使得

  $$
  U^{\mathsf T} A U = U^{-1} A U = \Lambda
  $$

  为对角矩阵。

---

### **2.2 求正交矩阵 $U$ 的标准步骤（原第 94 页）**

1. 求 $A$ 的全部互异特征值 $\lambda_1, \ldots, \lambda_s$，对每个 $\lambda_i$ 解齐次方程组 $(\lambda_i E - A)x = 0$，求得基础解系 $\xi_{i1}, \ldots, \xi_{i r_i}$（其中 $r_i = n - r(\lambda_i E - A)$）；
2. 对每一组基础解系 $\xi_{i1}, \ldots, \xi_{i r_i}$ 分别作**施密特正交化**并**单位化**，得到标准正交向量组 $\gamma_{i1}, \ldots, \gamma_{i r_i}$；（不同特征值对应的特征向量天然正交，只需在重根子空间内部正交化；）
3. 将全部标准正交特征向量按列拼成正交矩阵 $U = (\gamma_{11}, \ldots, \gamma_{s r_s})$，同时按对应顺序写出对角阵 $\Lambda = \operatorname{diag}(\lambda_1 E_{r_1}, \ldots, \lambda_s E_{r_s})$，满足 $U^{\mathsf T}AU = \Lambda$（注意**特征向量与特征值的位置必须一一对应**）。

---

### **2.3 典型例题**

**例 6（原第 93 页）：** 设实对称矩阵 $A = \begin{pmatrix} 0 & -1 & 1 \\ -1 & 0 & 1 \\ 1 & 1 & 0 \end{pmatrix}$，求正交矩阵 $U$ 及对角矩阵 $\Lambda$，使得 $U^{\mathsf T}AU = \Lambda$。

**解：**
1. 求特征值：

   $$
   |\lambda E - A| = \begin{vmatrix} \lambda & 1 & -1 \\ 1 & \lambda & -1 \\ -1 & -1 & \lambda \end{vmatrix} = (\lambda - 1)^2(\lambda + 2) = 0,
   $$

   得特征值 $\lambda_1 = \lambda_2 = 1$，$\lambda_3 = -2$。

2. 求特征向量并正交单位化：
   - 对二重根 $\lambda_1 = \lambda_2 = 1$：解 $(E - A)x = 0$ 得 $x_1 + x_2 - x_3 = 0$，取基础解系 $\xi_1 = (-1, 1, 0)^{\mathsf T}$，$\xi_2 = (1, 0, 1)^{\mathsf T}$。对其作施密特正交化：

     $$
     \beta_1 = \xi_1 = \begin{pmatrix} -1 \\ 1 \\ 0 \end{pmatrix}, \qquad
     \beta_2 = \xi_2 - \frac{(\xi_2, \beta_1)}{(\beta_1, \beta_1)}\beta_1
     = \begin{pmatrix} 1 \\ 0 \\ 1 \end{pmatrix} + \frac{1}{2}\begin{pmatrix} -1 \\ 1 \\ 0 \end{pmatrix}
     = \frac{1}{2}\begin{pmatrix} 1 \\ 1 \\ 2 \end{pmatrix},
     $$

     单位化得 $\gamma_1 = \frac{1}{\sqrt{2}}(-1, 1, 0)^{\mathsf T}$，$\gamma_2 = \frac{1}{\sqrt{6}}(1, 1, 2)^{\mathsf T}$。
   - 对单根 $\lambda_3 = -2$：解 $(-2E - A)x = 0$ 得基础解系 $\xi_3 = (-1, -1, 1)^{\mathsf T}$，单位化得 $\gamma_3 = \frac{1}{\sqrt{3}}(-1, -1, 1)^{\mathsf T}$。

3. 构造正交矩阵 $U = (\gamma_1, \gamma_2, \gamma_3)$，则

   $$
   U = \begin{pmatrix}
   -\frac{1}{\sqrt{2}} & \frac{1}{\sqrt{6}} & -\frac{1}{\sqrt{3}} \\[0.4em]
   \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{6}} & -\frac{1}{\sqrt{3}} \\[0.4em]
   0 & \frac{2}{\sqrt{6}} & \frac{1}{\sqrt{3}}
   \end{pmatrix}, \qquad
   U^{\mathsf T} A U = U^{-1} A U = \Lambda = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & -2 \end{pmatrix}.
   $$

---

**例（教材 P159 T54，原第 94 页）：** 设 3 阶实对称矩阵 $A$ 满足 $r(A) = 2$，且

$$
A\begin{pmatrix} 1 & 1 \\ 0 & 0 \\ -1 & 1 \end{pmatrix} = \begin{pmatrix} -1 & 1 \\ 0 & 0 \\ 1 & 1 \end{pmatrix},
$$

求 $A$ 的特征值与特征向量（并可进一步反求 $A$）。

**解：** 记 $\alpha_1 = (1, 0, -1)^{\mathsf T},\ \alpha_2 = (1, 0, 1)^{\mathsf T}$，则由题意

$$
A\alpha_1 = -\alpha_1, \qquad A\alpha_2 = \alpha_2,
$$

故 $\lambda_1 = -1$（对应特征向量 $\alpha_1$）、$\lambda_2 = 1$（对应特征向量 $\alpha_2$）。又由 $r(A) = 2 < 3$ 知 $|A| = 0$，故第三个特征值为 $\lambda_3 = 0$。

因 $A$ 为实对称矩阵，$\lambda_3 = 0$ 的特征向量 $\alpha_3 = (x_1, x_2, x_3)^{\mathsf T}$ 必与 $\alpha_1, \alpha_2$ 正交：

$$
(\alpha_1, \alpha_3) = x_1 - x_3 = 0, \qquad (\alpha_2, \alpha_3) = x_1 + x_3 = 0,
$$

解得 $x_1 = x_3 = 0$，取 $\alpha_3 = (0, 1, 0)^{\mathsf T}$。（整理补充：单位化三个正交特征向量得正交阵 $U$，从而可反求 $A = U\operatorname{diag}(-1, 1, 0)U^{\mathsf T} = \begin{pmatrix} 0 & 0 & 1 \\ 0 & 0 & 0 \\ 1 & 0 & 0 \end{pmatrix}$。）

---

## **3. 二次型、配方法与矩阵表示（原第 94～95 页）**

### **3.1 二次型定义与非退化线性替换**

含 $n$ 个变量 $x_1, \ldots, x_n$ 的二次齐次多项式

$$
f(x_1, \ldots, x_n) = a_{11}x_1^2 + \cdots + a_{nn}x_n^2 + 2a_{12}x_1x_2 + \cdots + 2a_{n-1,n}x_{n-1}x_n
$$

称为 **$n$ 元二次型**，其中 $a_{ii}x_i^2$ 为**平方项**，$2a_{ij}x_ix_j$（$i < j$）为**交叉项**。

作**非退化（可逆）线性替换**：

$$
\begin{cases}
x_1 = c_{11}y_1 + \cdots + c_{1n}y_n, \\
\quad \vdots \\
x_n = c_{n1}y_1 + \cdots + c_{nn}y_n,
\end{cases}
\iff X = CY \quad (C \text{ 可逆}),
$$

若替换后二次型仅含平方项、不含交叉项：

$$
f = d_1 y_1^2 + d_2 y_2^2 + \cdots + d_n y_n^2,
$$

则称此形式为二次型的**标准形**。（**定理：** 数域 $P$ 上任意二次型均可经非退化线性替换化为标准形。）

---

### **3.2 配方法化二次型为标准形**

**情形 1：含有平方项（原第 94 页）**

用配方法化 $f(x_1, x_2, x_3) = x_1^2 + 2x_1x_2 + 2x_1x_3 + x_2^2 - 2x_2x_3 - x_3^2$ 为标准形。

**解：** 每次配方将某个变元全部收进完全平方式中（每配一次少一个未知元，从而变换矩阵必为可逆阵）：

$$
\begin{aligned}
f(x_1, x_2, x_3)
&= (x_1 + x_2 + x_3)^2 - 4x_2x_3 - 2x_3^2 \\
&= (x_1 + x_2 + x_3)^2 - 2(x_2 + x_3)^2 + 2x_2^2.
\end{aligned}
$$

令非退化线性替换

$$
\begin{cases}
y_1 = x_1 + x_2 + x_3, \\
y_2 = x_2 + x_3, \\
y_3 = x_2,
\end{cases}
\iff
\begin{pmatrix} y_1 \\ y_2 \\ y_3 \end{pmatrix}
= \begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 1 & 0 \end{pmatrix}
\begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix}
\quad (\text{系数矩阵行列式为 } -1 \neq 0),
$$

则二次型化为标准形：

$$
f = y_1^2 - 2y_2^2 + 2y_3^2.
$$

---

**情形 2：平方项系数全为 0（原第 95 页）**

用配方法化 $f(x_1, x_2, x_3) = 2x_1x_2 + 2x_1x_3 - 6x_2x_3$ 为标准形。

**解：** 先构造非退化线性替换产生平方项，令

$$
\begin{cases}
x_1 = y_1 + y_2, \\
x_2 = y_1 - y_2, \\
x_3 = y_3,
\end{cases}
\iff
\begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix}
= \begin{pmatrix} 1 & 1 & 0 \\ 1 & -1 & 0 \\ 0 & 0 & 1 \end{pmatrix}
\begin{pmatrix} y_1 \\ y_2 \\ y_3 \end{pmatrix}.
$$

代入并配方：

$$
\begin{aligned}
f &= 2y_1^2 - 2y_2^2 - 4y_1y_3 + 8y_2y_3 \\
&= 2(y_1 - y_3)^2 - 2(y_2 - 2y_3)^2 + 6y_3^2.
\end{aligned}
$$

再作非退化线性替换

$$
\begin{cases}
z_1 = y_1 - y_3, \\
z_2 = y_2 - 2y_3, \\
z_3 = y_3,
\end{cases}
\iff
\begin{pmatrix} z_1 \\ z_2 \\ z_3 \end{pmatrix}
= \begin{pmatrix} 1 & 0 & -1 \\ 0 & 1 & -2 \\ 0 & 0 & 1 \end{pmatrix}
\begin{pmatrix} y_1 \\ y_2 \\ y_3 \end{pmatrix}
= \begin{pmatrix} 1 & 0 & -1 \\ 0 & 1 & -2 \\ 0 & 0 & 1 \end{pmatrix}
\begin{pmatrix} 1 & 1 & 0 \\ 1 & -1 & 0 \\ 0 & 0 & 1 \end{pmatrix}^{-1}
\begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix},
$$

化得标准形 $f = 2z_1^2 - 2z_2^2 + 6z_3^2$。（整理补充：反解可得 $X = \begin{pmatrix} 1 & 1 & 3 \\ 1 & -1 & -1 \\ 0 & 0 & 1 \end{pmatrix} Z$。）

---

### **3.3 二次型的矩阵表示（原第 95 页）**

取对称矩阵 $A = (a_{ij})_{n \times n}$（满足 $a_{ij} = a_{ji}$），记列向量 $X = (x_1, \ldots, x_n)^{\mathsf T}$，则二次型可唯一表示为

$$
f(x_1, \ldots, x_n) = X^{\mathsf T} A X,
$$

其中 $A$ 称为二次型 $f$ 的矩阵，构造口诀为：**平方项系数放对角线不变，交叉项系数减半对称放入非对角位置**。

**例：** 写出四元二次型 $f(x_1, x_2, x_3, x_4) = 2x_1x_2 - x_1x_3 + x_1x_4 - x_2x_3 + x_2x_4 - 2x_3x_4$ 的矩阵 $A$。

**解：**

$$
A = \begin{pmatrix}
0 & 1 & -\frac{1}{2} & \frac{1}{2} \\[0.4em]
1 & 0 & -\frac{1}{2} & \frac{1}{2} \\[0.4em]
-\frac{1}{2} & -\frac{1}{2} & 0 & -1 \\[0.4em]
\frac{1}{2} & \frac{1}{2} & -1 & 0
\end{pmatrix}.
$$

## **手写原稿**

[在本站阅读手写原稿（对应原第 93～95 页，共 3 页）](/notes/read/linalg_notes/linalg_hand_note/note_linalg_15/)
