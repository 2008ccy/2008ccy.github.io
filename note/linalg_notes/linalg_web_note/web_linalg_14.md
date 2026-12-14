---
title: 线性代数：矩阵特征值理论与相似对角化
description: 系统整理特征值与特征向量的定义、求法、特征子空间与重数性质、Cayley-Hamilton 定理、相似矩阵不变量及相似对角化充要条件。
tags: [线性代数, 课程笔记]
pubDatetime: 2026-12-14T09:11:00+08:00
draft: false
featured: false
---

> 来源：Goodnotes《线性代数》原第 89～92 页，对应日期导出 `线性代数12.14.pdf` 第 9～12 页。文末手稿 `note_linalg_14.pdf` 共 4 页，按原页序排列。

## **1. 特征值与特征向量的定义与求法（原第 89～90 页）**

### **1.1 定义与基本说明**

**定义：** 设 $A \in P^{n \times n}$，若存在数 $\lambda_0 \in P$ 及**非零向量** $\xi \in P^n$ 使得

$$
A\xi = \lambda_0 \xi,
$$

则称 $\lambda_0$ 为 $A$ 在数域 $P$ 中的一个**特征值**，$\xi$ 为 $A$ 在 $P^n$ 中对应于 $\lambda_0$ 的**特征向量**。

**注：**
1. **给定 $A$ 和 $\lambda_0$，特征向量不唯一：** 若 $A\xi = \lambda_0\xi$，则对任意 $k \in P \setminus \{0\}$，有 $A(k\xi) = kA\xi = k\lambda_0\xi = \lambda_0(k\xi)$，故 $k\xi$ 也是对应于 $\lambda_0$ 的特征向量。
2. **给定 $A$ 和特征向量 $\xi$，特征值唯一：** 若 $A\xi = \lambda_0\xi$ 且 $A\xi = \lambda_1\xi$，则 $(\lambda_0 - \lambda_1)\xi = 0$，因 $\xi \neq 0$，必有 $\lambda_0 = \lambda_1$。
3. **求解步骤：** $A\xi = \lambda\xi \iff (\lambda E - A)\xi = 0$（$\xi \neq 0$）。
   - 先解**特征方程** $|\lambda E - A| = 0$ 求出全部特征值 $\lambda$，其中 $f(\lambda) = |\lambda E - A| = \lambda^n + \cdots$ 称为 $A$ 的**特征多项式**（$n$ 次首一多项式）；
   - 对每个特征值 $\lambda$，解齐次线性方程组 $(\lambda E - A)x = 0$，其全部非零解即为属于 $\lambda$ 的特征向量。

**特征子空间：** 记属于特征值 $\lambda$ 的全体特征向量并上零向量为

$$
V_\lambda = \{\xi \in P^n \mid (\lambda E - A)\xi = 0,\ \xi \neq 0\} \cup \{\theta\} = \{x \in P^n \mid (\lambda E - A)x = 0\}.
$$

$V_\lambda$ 是 $P^n$ 的线性子空间，称为对应于 $\lambda$ 的**特征子空间**，其维数为

$$
\dim V_\lambda = n - r(\lambda E - A),
$$

即 $(\lambda E - A)x = 0$ 的基础解系中所含向量的个数。

---

### **1.2 例题计算**

**例 1（原第 89 页）：** 求矩阵 $A = \begin{pmatrix} 6 & 2 & 4 \\ 2 & 3 & 2 \\ 4 & 2 & 6 \end{pmatrix}$ 的特征值及特征向量。

**解：** 计算特征多项式：

$$
|\lambda E - A|
= \begin{vmatrix}
\lambda - 6 & -2 & -4 \\
-2 & \lambda - 3 & -2 \\
-4 & -2 & \lambda - 6
\end{vmatrix}
\xrightarrow{\substack{R_1 - 2R_2 \\ R_3 - 2R_2}}
\begin{vmatrix}
\lambda - 2 & -2\lambda + 4 & 0 \\
-2 & \lambda - 3 & -2 \\
0 & -2\lambda + 4 & \lambda - 2
\end{vmatrix}
= (\lambda - 2)^2(\lambda - 11).
$$

令 $|\lambda E - A| = 0$，得特征值 $\lambda_1 = \lambda_2 = 2$，$\lambda_3 = 11$。

- **属于 $\lambda_1 = \lambda_2 = 2$ 的特征向量：**

  $$
  2E - A = \begin{pmatrix} -4 & -2 & -4 \\ -2 & -1 & -2 \\ -4 & -2 & -4 \end{pmatrix}
  \xrightarrow{\substack{R_1 - 2R_2 \\ R_3 - 2R_2 \\ -\frac{1}{2}R_2 \\ R_{12}}}
  \begin{pmatrix} 1 & \frac{1}{2} & 1 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix},
  $$

  同解方程为 $x_1 = -\frac{1}{2}x_2 - x_3$，取基础解系 $\xi_1 = \left(-\frac{1}{2}, 1, 0\right)^{\mathsf T}$，$\xi_2 = (-1, 0, 1)^{\mathsf T}$。属于 $\lambda = 2$ 的全体特征向量为 $k_1\xi_1 + k_2\xi_2$（$k_1, k_2$ 不全为 $0$）。

- **属于 $\lambda_3 = 11$ 的特征向量（整理补充）：**

  $$
  11E - A = \begin{pmatrix} 5 & -2 & -4 \\ -2 & 8 & -2 \\ -4 & -2 & 5 \end{pmatrix}
  \xrightarrow{\substack{R_1 + R_3 \\ -\frac{1}{2}R_2 \\ R_3 + 4R_1}}
  \begin{pmatrix} 1 & -4 & 1 \\ 1 & -4 & 1 \\ 0 & -18 & 9 \end{pmatrix}
  \xrightarrow{\substack{R_2 - R_1 \\ -\frac{1}{9}R_3 \\ R_{23} \\ R_1 + 2R_2}}
  \begin{pmatrix} 1 & 0 & -1 \\ 0 & 2 & -1 \\ 0 & 0 & 0 \end{pmatrix},
  $$

  取基础解系 $\xi_3 = (2, 1, 2)^{\mathsf T}$（验证：$A\xi_3 = (22, 11, 22)^{\mathsf T} = 11\xi_3$）。属于 $\lambda = 11$ 的全体特征向量为 $k_3(2, 1, 2)^{\mathsf T}$（$k_3 \neq 0$）。

---

**例 2（原第 90 页）：** 求矩阵 $A = \begin{pmatrix} -1 & 1 & 0 \\ -4 & 3 & 0 \\ 1 & 0 & 2 \end{pmatrix}$ 的特征值及特征向量。

**解：** 计算特征多项式：

$$
|\lambda E - A|
= \begin{vmatrix}
\lambda + 1 & -1 & 0 \\
4 & \lambda - 3 & 0 \\
-1 & 0 & \lambda - 2
\end{vmatrix}
\xrightarrow{C_1 + C_2}
\begin{vmatrix}
\lambda & -1 & 0 \\
\lambda + 1 & \lambda - 3 & 0 \\
-1 & 0 & \lambda - 2
\end{vmatrix}
= (\lambda - 2)\big(\lambda^2 - 3\lambda + \lambda + 1\big)
= (\lambda - 2)(\lambda - 1)^2.
$$

故特征值为 $\lambda_1 = \lambda_2 = 1$，$\lambda_3 = 2$。

- **属于 $\lambda = 1$ 的特征向量：**

  $$
  E - A = \begin{pmatrix} 2 & -1 & 0 \\ 4 & -2 & 0 \\ -1 & 0 & -1 \end{pmatrix}
  \xrightarrow{\substack{R_2 - 2R_1 \\ -R_3 \\ R_{13} \\ R_{23}}}
  \begin{pmatrix} 1 & 0 & 1 \\ 2 & -1 & 0 \\ 0 & 0 & 0 \end{pmatrix},
  $$

  得 $x_3 = -x_1,\ x_2 = 2x_1$，全体特征向量为 $t_1(1, 2, -1)^{\mathsf T}$（$t_1 \neq 0$）。

- **属于 $\lambda = 2$ 的特征向量：**

  $$
  2E - A = \begin{pmatrix} 3 & -1 & 0 \\ 4 & -1 & 0 \\ -1 & 0 & 0 \end{pmatrix}
  \xrightarrow{\substack{R_2 - R_1 \\ R_1 - 3R_2 \\ R_3 + R_2 \\ -R_1 \\ R_{12}}}
  \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 0 \end{pmatrix},
  $$

  得 $x_1 = x_2 = 0$，全体特征向量为 $t_2(0, 0, 1)^{\mathsf T}$（$t_2 \neq 0$）。

> **注：** 实矩阵的特征值可以是复数（因此在 $\mathbb{R}$ 上未必有 $n$ 个特征值，但在复数域 $\mathbb{C}$ 上按重数计算恒有 $n$ 个特征值）。

---

## **2. 特征值与特征向量的基本性质（原第 90～91 页）**

### **性质 1（行列式与迹）**

若 $n$ 阶方阵 $A$ 在数域 $P$ 中有 $n$ 个特征值 $\lambda_1, \ldots, \lambda_n$（重特征值按重数计算），则

$$
|A| = \prod_{i=1}^{n} \lambda_i, \qquad \operatorname{tr}(A) = \sum_{i=1}^{n} \lambda_i.
$$

**证明：** 比较特征多项式的两种展开式：

$$
\begin{aligned}
f(\lambda) = |\lambda E - A|
&= \lambda^n - (a_{11} + \cdots + a_{nn})\lambda^{n-1} + \cdots + (-1)^n |A| \\
&= (\lambda - \lambda_1)(\lambda - \lambda_2)\cdots(\lambda - \lambda_n) \\
&= \lambda^n - (\lambda_1 + \cdots + \lambda_n)\lambda^{n-1} + \cdots + (-1)^n \lambda_1\lambda_2\cdots\lambda_n.
\end{aligned}
$$

比较 $\lambda^{n-1}$ 项系数即得 $\operatorname{tr}(A) = \sum_{i=1}^n \lambda_i$；令 $\lambda = 0$（比较常数项）即得 $|A| = \prod_{i=1}^n \lambda_i$。

---

### **性质 2（不同特征值的特征向量线性无关）**

方阵 $A$ 属于两两互异的特征值 $\lambda_1, \ldots, \lambda_s$ 的特征向量 $\xi_1, \ldots, \xi_s$ 线性无关。

**证明（数学归纳法）：**
- 当 $s = 1$ 时，特征向量 $\xi_1 \neq \theta$，单个非零向量线性无关。
- 设对 $s - 1$ 个互异特征值结论成立。对 $s$ 个互异特征值 $\lambda_1, \ldots, \lambda_s$ 及对应特征向量 $\xi_1, \ldots, \xi_s$，假设存在 $c_1, \ldots, c_s \in P$ 使得

  $$
  c_1\xi_1 + c_2\xi_2 + \cdots + c_s\xi_s = \theta. \tag{1}
  $$

  将 $(1)$ 式乘 $\lambda_s$ 得

  $$
  c_1\lambda_s\xi_1 + c_2\lambda_s\xi_2 + \cdots + c_s\lambda_s\xi_s = \theta; \tag{2}
  $$

  将 $(1)$ 式左乘 $A$ 得

  $$
  c_1 A\xi_1 + c_2 A\xi_2 + \cdots + c_s A\xi_s = c_1\lambda_1\xi_1 + c_2\lambda_2\xi_2 + \cdots + c_s\lambda_s\xi_s = \theta. \tag{3}
  $$

  由 $(2) - (3)$ 消去 $\xi_s$：

  $$
  c_1(\lambda_s - \lambda_1)\xi_1 + \cdots + c_{s-1}(\lambda_s - \lambda_{s-1})\xi_{s-1} = \theta.
  $$

  由归纳假设 $\xi_1, \ldots, \xi_{s-1}$ 线性无关，且 $\lambda_s \neq \lambda_i$（$1 \leq i \leq s - 1$），得 $c_1 = \cdots = c_{s-1} = 0$。代回 $(1)$ 式得 $c_s\xi_s = \theta$，因 $\xi_s \neq \theta$ 故 $c_s = 0$。从而 $\xi_1, \ldots, \xi_s$ 线性无关。

---

### **性质 3 与性质 4（几何重数、代数重数与特征子空间合并）**

- **性质 4（重数关系）：** 称 $\dim V_{\lambda_0} = n - r(\lambda_0 E - A)$ 为特征值 $\lambda_0$ 的**几何重数**，$\lambda_0$ 作为特征多项式根的重数为其**代数重数**。恒有

  $$
  1 \leq \text{几何重数} \leq \text{代数重数}.
  $$

- **性质 3（不同特征子空间的无关组合并）：** 设 $\lambda_1, \lambda_2, \ldots, \lambda_s$ 为 $A$ 在 $P$ 中两两互异的特征值，对每个 $i$，$\xi_{i1}, \xi_{i2}, \ldots, \xi_{i t_i}$ 为 $V_{\lambda_i}$ 中的线性无关向量组（$0 < t_i \leq \dim V_{\lambda_i}$），则合并后的向量组

  $$
  \xi_{11}, \ldots, \xi_{1 t_1},\ \xi_{21}, \ldots, \xi_{2 t_2},\ \ldots,\ \xi_{s1}, \ldots, \xi_{s t_s}
  $$

  在 $P^n$ 中线性无关。（特别地，将各特征子空间的基础解系拼在一起仍然线性无关。）

---

## **3. Cayley-Hamilton 定理与矩阵多项式的特征值（原第 91 页）**

### **定理 1（Hamilton-Cayley 定理）**

设 $A$ 为数域 $P$ 上的 $n$ 阶方阵，$f(\lambda) = |\lambda E - A|$ 为其特征多项式，则

$$
f(A) = O \quad (\text{零矩阵}).
$$

例如，若 $f(\lambda) = \lambda^3 + 2\lambda^2 - 1$，则代入矩阵时常数项乘单位阵 $E$：$f(A) = A^3 + 2A^2 - E = O$。

---

### **定理 2（多项式、逆矩阵与伴随矩阵的特征向量）**

设 $A\xi = \lambda\xi$，其中 $A \in P^{n \times n}$，$\lambda \in P$，$\xi \in P^n$ 且 $\xi \neq \theta$，则：
1. 若 $g(x)$ 是 $P$ 上的多项式，则 $g(A)\xi = g(\lambda)\xi$（由 $A^2\xi = A(A\xi) = A(\lambda\xi) = \lambda^2\xi$ 及数学归纳法推广至 $A^k\xi = \lambda^k\xi$ 后线性组合即得）；
2. 若 $A$ 可逆，则 $\lambda \neq 0$，且

   $$
   A^{-1}\xi = \frac{1}{\lambda}\xi, \qquad A^*\xi = \frac{|A|}{\lambda}\xi.
   $$

   （由 $A^{-1}A\xi = A^{-1}(\lambda\xi) \implies \xi = \lambda A^{-1}\xi \implies A^{-1}\xi = \frac{1}{\lambda}\xi$；再结合 $A^* = |A|A^{-1}$ 得 $A^*\xi = \frac{|A|}{\lambda}\xi$。）

---

### **定理 3（矩阵多项式的全体特征值）**

设 $A \in \mathbb{C}^{n \times n}$，$g(x)$ 是复系数多项式。若 $A$ 的所有特征值（计重数）为 $\lambda_1, \ldots, \lambda_n$，则矩阵 $g(A)$ 的所有特征值（计重数）为

$$
g(\lambda_1), g(\lambda_2), \ldots, g(\lambda_n).
$$

---

## **4. 相似矩阵与相似对角化（原第 91～92 页）**

### **4.1 相似矩阵的定义与不变量**

**定义：** 对 $n$ 阶方阵 $A, B \in P^{n \times n}$，若存在 $n$ 阶可逆矩阵 $P \in P^{n \times n}$ 使得 $P^{-1}AP = B$，则称 $A$ 与 $B$ **相似**（记作 $A \sim B$）。

**基本性质：**
1. **自反性：** $A$ 与 $A$ 相似；
2. **对称性：** $A$ 与 $B$ 相似 $\implies B$ 与 $A$ 相似；
3. **传递性：** $A \sim B$ 且 $B \sim C \implies A \sim C$；
4. **相似不变量：** 若 $A$ 与 $B$ 相似，则 $A$ 与 $B$ 有相同的特征多项式，从而有相同的特征值，且

   $$
   |A| = |B|, \qquad \operatorname{tr}(A) = \operatorname{tr}(B), \qquad r(A) = r(B).
   $$

   **证明（特征多项式相同）：** 由 $B = P^{-1}AP$ 得

   $$
   |\lambda E - B| = |\lambda E - P^{-1}AP| = |P^{-1}(\lambda E)P - P^{-1}AP| = |P^{-1}||\lambda E - A||P| = |\lambda E - A|.
   $$

---

### **4.2 性质 6（相似矩阵的矩阵多项式与特征子空间）**

设 $A, B, P \in P^{n \times n}$，$P$ 可逆且 $B = P^{-1}AP$，则：
1. $A, B$ 有相同的特征多项式，从而有相同的特征值；
2. 对任意多项式 $g(x)$，有 $P^{-1} g(A) P = g(B)$，即相应的矩阵多项式也相似；
3. 设 $\lambda$ 为 $A$ 与 $B$ 的特征值，$V_\lambda^A$ 与 $V_\lambda^B$ 分别表示 $A$ 与 $B$ 属于 $\lambda$ 的特征子空间，则

   $$
   V_\lambda^A = P V_\lambda^B = \{P\xi \mid \xi \in V_\lambda^B\}.
   $$

   （验证：$B\xi = \lambda\xi \iff P^{-1}AP\xi = \lambda\xi \iff A(P\xi) = \lambda(P\xi)$。故相似矩阵特征值相同，而特征向量一般不同，相差左乘可逆阵 $P$。）

---

### **4.3 矩阵相似对角化（原第 92 页）**

若存在可逆矩阵 $P$ 使得

$$
P^{-1} A P = \operatorname{diag}(\lambda_1, \ldots, \lambda_n),
$$

则称 $A$ **可相似对角化**（简称可对角化）。

**充分条件（$n$ 个互异特征值）：** 若 $A$ 在 $P$ 中有 $n$ 个两两互异的特征值 $\lambda_1, \ldots, \lambda_n$，取对应的特征向量 $\xi_1, \ldots, \xi_n$，由性质 2 知它们线性无关，故令 $P = (\xi_1, \ldots, \xi_n)$ 时 $r(P) = n$，$P$ 可逆。由 $A\xi_i = \lambda_i\xi_i$（$i = 1, \ldots, n$）拼成矩阵等式：

$$
AP = (A\xi_1, \ldots, A\xi_n) = (\lambda_1\xi_1, \ldots, \lambda_n\xi_n) = (\xi_1, \ldots, \xi_n)\operatorname{diag}(\lambda_1, \ldots, \lambda_n) = P\operatorname{diag}(\lambda_1, \ldots, \lambda_n),
$$

左乘 $P^{-1}$ 即得 $P^{-1} A P = \operatorname{diag}(\lambda_1, \ldots, \lambda_n)$。因此，**$n$ 阶方阵若有 $n$ 个互异特征值，则一定可以相似对角化**。

**定理 4（相似对角化的充要条件）：** 设 $A \in P^{n \times n}$，以下五个命题等价：
1. $A$ 与数域 $P$ 上某个对角矩阵相似；
2. $A$ 在 $P^n$ 中有 $n$ 个线性无关的特征向量；
3. $P^n$ 中存在一个由 $A$ 的特征向量组成的基；
4. $A$ 在 $P^n$ 中所有两两互异特征值对应的特征子空间的维数之和等于 $n$；
5. $A$ 在 $P$ 中有 $n$ 个特征值（计重数），且对每个特征值 $\lambda_i$，均有 $\dim V_{\lambda_i}$ 等于 $\lambda_i$ 的代数重数（即几何重数等于代数重数）。

## **手写原稿**

[在本站阅读手写原稿（对应原第 89～92 页，共 4 页）](/notes/read/linalg_notes/linalg_hand_note/note_linalg_14/)
