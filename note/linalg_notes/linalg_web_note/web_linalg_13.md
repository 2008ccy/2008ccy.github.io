---
title: 线性代数：正交矩阵、线性空间与习题课
description: 整理矩阵秩与线性无关性习题、正交矩阵与标准正交基、线性空间公理与基坐标变换、欧氏空间定义，以及迹与方阵幂秩平稳性证明。
tags: [线性代数, 课程笔记]
pubDatetime: 2026-12-14T09:10:00+08:00
draft: false
featured: false
---

> 来源：Goodnotes《线性代数》原第 81～88 页，对应日期导出 `线性代数12.14.pdf` 第 1～8 页。文末手稿 `note_linalg_13.pdf` 共 8 页，按原页序排列。

## **1. 11.26 习题课：矩阵秩、线性无关与公共解（原第 81～82 页）**

### **例 1（严格对角占优矩阵非奇异）**

设 $n$ 阶方阵 $A = (a_{ij})_n$，若对 $\forall\, 1 \leq i \leq n$ 均有

$$
|a_{ii}| > \sum_{\substack{j=1 \\ j \neq i}}^{n} |a_{ij}|,
$$

求证：$A$ 非奇异（可逆）。

**证明（反证法）：** $A$ 可逆等价于齐次线性方程组 $Ax = 0$ 仅有零解。假设存在非零解 $c = (c_1, \ldots, c_n)^{\mathsf T} \neq 0$，不妨设 $|c_k| = \max_{1 \leq i \leq n} |c_i| > 0$。展开 $Ac = 0$ 的第 $k$ 行得

$$
a_{k1}c_1 + \cdots + a_{kk}c_k + \cdots + a_{kn}c_n = 0,
$$

移项取绝对值并应用三角不等式：

$$
\begin{aligned}
|a_{kk}||c_k|
&= \left|\sum_{\substack{j=1 \\ j \neq k}}^{n} a_{kj}c_j\right|
\leq \sum_{\substack{j=1 \\ j \neq k}}^{n} |a_{kj}||c_j|
\leq |c_k| \sum_{\substack{j=1 \\ j \neq k}}^{n} |a_{kj}|.
\end{aligned}
$$

由于 $|c_k| > 0$，两边消去 $|c_k|$ 得

$$
|a_{kk}| \leq \sum_{\substack{j=1 \\ j \neq k}}^{n} |a_{kj}|,
$$

与严格对角占优条件矛盾。故 $Ax = 0$ 仅有零解，$A$ 非奇异。

---

### **例 2（分块矩阵初等变换证秩等式）**

设 $A \in P^{m \times n}$，$B \in P^{n \times m}$，证明：

$$
r(I_m - AB) + n = r(I_n - BA) + m.
$$

**证明：** 利用分块初等变换不改变矩阵的秩，分别对两个分块对角阵作分块初等变换：

$$
\begin{aligned}
\begin{pmatrix} I_m - AB & 0 \\ 0 & I_n \end{pmatrix}
&\xrightarrow{R_1 + A R_2}
\begin{pmatrix} I_m - AB & A \\ 0 & I_n \end{pmatrix}
\xrightarrow{C_1 + C_2 B}
\begin{pmatrix} I_m & A \\ B & I_n \end{pmatrix}, \\[0.8em]
\begin{pmatrix} I_n - BA & 0 \\ 0 & I_m \end{pmatrix}
&\xrightarrow{R_1 + B R_2}
\begin{pmatrix} I_n - BA & B \\ 0 & I_m \end{pmatrix}
\xrightarrow{C_1 + C_2 A}
\begin{pmatrix} I_n & B \\ A & I_m \end{pmatrix}.
\end{aligned}
$$

再对第一个结果交换两个分块行与两个分块列（$R_{12}$ 与 $C_{12}$），即可化为 $\begin{pmatrix} I_n & B \\ A & I_m \end{pmatrix}$。因此两分块对角阵等秩，即

$$
r(I_m - AB) + n = r(I_n - BA) + m.
$$

---

### **例 3（秩一扰动的秩下界）**

设 $A$ 是 $n$ 阶可逆矩阵，列向量 $\alpha, \beta \in P^n$，证明：$r(A + \alpha\beta^{\mathsf T}) \geq n - 1$。

**证明：** 考虑 $(n + 1)$ 阶分块矩阵并作分块初等变换：

$$
\begin{aligned}
&\begin{pmatrix} A + \alpha\beta^{\mathsf T} & 0 \\ 0 & 1 \end{pmatrix}
\xrightarrow{R_1 + \alpha R_2}
\begin{pmatrix} A + \alpha\beta^{\mathsf T} & \alpha \\ 0 & 1 \end{pmatrix}
\xrightarrow{C_1 - C_2 \beta^{\mathsf T}}
\begin{pmatrix} A & \alpha \\ -\beta^{\mathsf T} & 1 \end{pmatrix} \\[0.8em]
&\xrightarrow{R_2 + \beta^{\mathsf T} A^{-1} R_1}
\begin{pmatrix} A & \alpha \\ 0 & 1 + \beta^{\mathsf T} A^{-1} \alpha \end{pmatrix}
\xrightarrow{C_2 - C_1 A^{-1}\alpha}
\begin{pmatrix} A & 0 \\ 0 & 1 + \beta^{\mathsf T} A^{-1} \alpha \end{pmatrix}.
\end{aligned}
$$

比较两端矩阵的秩得

$$
r(A + \alpha\beta^{\mathsf T}) + 1 = r(A) + r(1 + \beta^{\mathsf T} A^{-1}\alpha) \geq r(A) = n,
$$

故 $r(A + \alpha\beta^{\mathsf T}) \geq n - 1$。

---

### **例 4（幂零轨道向量组的线性无关性）**

设 $A \in P^{n \times n}$，$b \in P^{n \times 1}$。证明：若 $A^m b \neq 0$ 且 $A^{m+1} b = 0$，则向量组 $b, Ab, \ldots, A^m b$ 线性无关。

**证明：** 设存在 $k_0, k_1, \ldots, k_m \in P$ 使得

$$
k_0 b + k_1 Ab + \cdots + k_m A^m b = 0.
$$

两边左乘 $A^m$，由 $A^{m+1}b = 0$（从而对任意 $j \geq 1$ 有 $A^{m+j}b = 0$）得

$$
k_0 A^m b + k_1 A^{m+1} b + \cdots + k_m A^{2m} b = k_0 A^m b = 0.
$$

因 $A^m b \neq 0$，故 $k_0 = 0$。将其代回原式后依次左乘 $A^{m-1}, A^{m-2}, \ldots, A, I_n$，同理可得 $k_1 = k_2 = \cdots = k_m = 0$。由定义知 $b, Ab, \ldots, A^m b$ 线性无关。

---

### **例 5（矩阵右逆的列线性无关性）**

设 $A$ 为 $n \times m$ 矩阵，$B$ 为 $m \times n$ 矩阵，且 $AB = I_n$，求证：$B$ 的 $n$ 个列向量线性无关。

**证明：** 记 $B = (\alpha_1, \alpha_2, \ldots, \alpha_n)$，由 $AB = (A\alpha_1, \ldots, A\alpha_n) = I_n$ 知 $A\alpha_i = e_i$（$\forall\, 1 \leq i \leq n$）。设

$$
k_1\alpha_1 + k_2\alpha_2 + \cdots + k_n\alpha_n = 0,
$$

两边左乘 $A$ 得

$$
k_1 A\alpha_1 + \cdots + k_n A\alpha_n = k_1 e_1 + \cdots + k_n e_n = \begin{pmatrix} k_1 \\ \vdots \\ k_n \end{pmatrix} = 0,
$$

故 $k_1 = \cdots = k_n = 0$，从而 $\alpha_1, \ldots, \alpha_n$ 线性无关。

---

### **例 6（两个齐次方程组的非零公共解）**

设关于 $x_1, \ldots, x_n$ 的两个齐次线性方程组 $(\mathrm{I})\ Ax = 0$ 和 $(\mathrm{II})\ Bx = 0$ 的自由未知量个数之和大于 $n$，证明：$(\mathrm{I})$ 和 $(\mathrm{II})$ 必有非零公共解。

**证明：** $(\mathrm{I})$ 与 $(\mathrm{II})$ 的解空间维数（自由未知量个数）分别为 $n - r(A)$ 与 $n - r(B)$。由题意

$$
\big(n - r(A)\big) + \big(n - r(B)\big) > n \implies r(A) + r(B) < n.
$$

公共解满足联立齐次方程组 $\begin{pmatrix} A \\ B \end{pmatrix} x = 0$。注意到

$$
\begin{pmatrix} A & 0 \\ 0 & B \end{pmatrix} \begin{pmatrix} I_n \\ I_n \end{pmatrix} = \begin{pmatrix} A \\ B \end{pmatrix},
$$

故

$$
r\begin{pmatrix} A \\ B \end{pmatrix} \leq r\begin{pmatrix} A & 0 \\ 0 & B \end{pmatrix} = r(A) + r(B) < n.
$$

因此联立方程组 $\begin{pmatrix} A \\ B \end{pmatrix} x = 0$ 存在非零解 $\alpha \neq 0$，即 $(\mathrm{I})$ 与 $(\mathrm{II})$ 必有非零公共解。

---

## **2. 正交矩阵与正交变换（原第 83 页）**

### **2.1 定义与基本性质**

**定义：** 设 $U \in \mathbb{R}^{n \times n}$，若 $UU^{\mathsf T} = U^{\mathsf T}U = E$（即 $U$ 可逆且 $U^{-1} = U^{\mathsf T}$），则称 $U$ 为 **$n$ 阶正交矩阵**。

**性质：**
1. $U$ 正交 $\implies U^{-1} = U^{\mathsf T}$；
2. $|U| = \pm 1$（由 $|U|^2 = |U||U^{\mathsf T}| = |UU^{\mathsf T}| = 1$）；
3. 若 $U$ 正交，则 $U^{-1} = U^{\mathsf T}$ 与伴随矩阵 $U^*$ 均正交。验证 $U^*$：

   $$
   U^*(U^*)^{\mathsf T}
   = (|U| U^{-1})(|U| U^{-1})^{\mathsf T}
   = |U|^2 U^{-1}(U^{-1})^{\mathsf T}
   = 1 \cdot U^{\mathsf T}(U^{\mathsf T})^{\mathsf T}
   = U^{\mathsf T}U = E.
   $$

4. 若 $U$ 正交，则对应的**正交变换** $T(x) = Ux$ 保持内积、长度与夹角不变（刚体变换）：

   $$
   (Ux, Uy) = (Ux)^{\mathsf T}(Uy) = x^{\mathsf T} U^{\mathsf T} U y = x^{\mathsf T} y = (x, y), \qquad \|Tx\| = \|x\|.
   $$

### **2.2 定理 16（正交矩阵与标准正交基）**

**定理 16：** 设 $\alpha_1, \ldots, \alpha_n \in \mathbb{R}^n$，令 $U = (\alpha_1, \ldots, \alpha_n)$，则 $\alpha_1, \ldots, \alpha_n$ 是 $\mathbb{R}^n$ 的一个标准正交基 $\iff U$ 是正交矩阵。

**证明：**

$$
U \text{ 为正交矩阵}
\iff U^{\mathsf T} U = E
\iff \begin{pmatrix} \alpha_1^{\mathsf T} \\ \vdots \\ \alpha_n^{\mathsf T} \end{pmatrix} (\alpha_1, \ldots, \alpha_n)
= \begin{pmatrix}
\alpha_1^{\mathsf T}\alpha_1 & \alpha_1^{\mathsf T}\alpha_2 & \cdots & \alpha_1^{\mathsf T}\alpha_n \\
\alpha_2^{\mathsf T}\alpha_1 & \alpha_2^{\mathsf T}\alpha_2 & \cdots & \alpha_2^{\mathsf T}\alpha_n \\
\vdots & \vdots & \ddots & \vdots \\
\alpha_n^{\mathsf T}\alpha_1 & \alpha_n^{\mathsf T}\alpha_2 & \cdots & \alpha_n^{\mathsf T}\alpha_n
\end{pmatrix} = E,
$$

等价于

$$
(\alpha_i, \alpha_j) = \alpha_i^{\mathsf T}\alpha_j = \begin{cases} 1, & i = j, \\ 0, & i \neq j, \end{cases}
$$

即 $\alpha_1, \ldots, \alpha_n$ 为 $\mathbb{R}^n$ 的标准正交基。

---

## **3. 线性空间、常用基与子空间（原第 84～86 页）**

### **3.1 线性空间的定义与基本例子**

**定义：** 设 $P$ 是一个数域，$V$ 是一个非空集合。若在 $V$ 上定义了二元加法运算“$+$”与数域 $P$ 上的数乘运算，满足以下八条公理：

1. 加法交换律：$\alpha + \beta = \beta + \alpha$（$\forall\, \alpha, \beta \in V$）；
2. 加法结合律：$(\alpha + \beta) + \gamma = \alpha + (\beta + \gamma)$（$\forall\, \alpha, \beta, \gamma \in V$）；
3. 零元素存在性：$\exists\, \theta \in V$，使得 $\alpha + \theta = \alpha$（$\forall\, \alpha \in V$），称 $\theta$ 为 $V$ 的**零元素**；
4. 负元素存在性：$\forall\, \alpha \in V$，$\exists\, \beta \in V$，使得 $\alpha + \beta = \theta$，称 $\beta$ 为 $\alpha$ 的**负元素**，记作 $-\alpha$；
5. 数乘单位元：$1\alpha = \alpha$（$\forall\, \alpha \in V$）；
6. 数乘结合律：$(c_1 c_2)\alpha = c_1(c_2\alpha)$（$\forall\, \alpha \in V,\ c_1, c_2 \in P$）；
7. 数乘对数加法的分配律：$(c_1 + c_2)\alpha = c_1\alpha + c_2\alpha$（$\forall\, \alpha \in V,\ c_1, c_2 \in P$）；
8. 数乘对向量加法的分配律：$c(\alpha + \beta) = c\alpha + c\beta$（$\forall\, \alpha, \beta \in V,\ c \in P$）；

则称 $V$ 关于所给加法与数乘构成数域 $P$ 上的一个**线性空间**（linear space，简称 L.S.）。

**常见例子：**
1. 矩阵空间 $P^{m \times n} = \left\{\begin{pmatrix} a_{11} & \cdots & a_{1n} \\ \vdots & \ddots & \vdots \\ a_{m1} & \cdots & a_{mn} \end{pmatrix} \;\middle|\; a_{ij} \in P\right\}$ 关于矩阵加法和数乘构成 $P$ 上的线性空间（包含方阵空间 $P^{n \times n}$ 与列向量空间 $P^{n \times 1}$）。
2. 多项式空间 $P[x]_n = \{a_0 + a_1 x + \cdots + a_{n-1} x^{n-1} \mid a_i \in P\}$（亦记作 $P_n[x]$）关于多项式加法和数乘构成 $P$ 上的线性空间：若 $f(x), g(x) \in P[x]_n$、$k \in P$，则

   $$
   f(x) + g(x) = (a_0 + b_0) + (a_1 + b_1)x + \cdots + (a_{n-1} + b_{n-1})x^{n-1} \in P[x]_n, \qquad
   kf(x) = ka_0 + \cdots + ka_{n-1}x^{n-1} \in P[x]_n.
   $$

### **3.2 基本性质与线性相关性**

**定理 1：**
1. $V$ 中零元素 $\theta$ 唯一；
2. 对每个 $\alpha \in V$，其负元素 $-\alpha$ 唯一；
3. $0\alpha = \theta$，$c\theta = \theta$（$\forall\, \alpha \in V,\ c \in P$）；
4. $-\alpha = (-1)\alpha$（$\forall\, \alpha \in V$）；
5. 对 $\alpha \in V,\ c \in P$，若 $c\alpha = \theta$，则 $c = 0$ 或 $\alpha = \theta$。

**定理 2：** 向量组 $\alpha_1, \ldots, \alpha_s$（$s \geq 2$）线性相关 $\iff$ 其中至少有一个向量可由其余向量线性表示。（其余线性相关性结论与 $P^n$ 情形平行。）

### **3.3 常用基、维数与例题（原第 85～86 页）**

**例 12：** 在 $P_4[x]$ 中，判断下列四个多项式线性相关还是线性无关：

$$
f_1(x) = 1 + x, \qquad f_2(x) = 2x + x^2, \qquad f_3(x) = 2x^2 - 2x^3, \qquad f_4(x) = x - x^3.
$$

**解（含完整核算补充）：** 设 $k_1 f_1(x) + k_2 f_2(x) + k_3 f_3(x) + k_4 f_4(x) = 0$。在常用基 $1, x, x^2, x^3$ 下，四个多项式的坐标列构成系数矩阵

$$
A = \begin{pmatrix}
1 & 0 & 0 & 0 \\
1 & 2 & 0 & 1 \\
0 & 1 & 2 & 0 \\
0 & 0 & -2 & -1
\end{pmatrix}.
$$

计算行列式（按第一行展开）：

$$
|A| = \begin{vmatrix}
2 & 0 & 1 \\
1 & 2 & 0 \\
0 & -2 & -1
\end{vmatrix}
= 2(-2) + 1(-2) = -6 \neq 0,
$$

故 $r(A) = 4$，齐次方程组仅有零解，因此 $f_1, f_2, f_3, f_4$ **线性无关**。

---

**常用基与维数：**
1. **$P^{m \times n}$ 的常用基：** 令 $e_{ij}$ 表示第 $i$ 行第 $j$ 列元素为 $1$、其余元素均为 $0$ 的 $m \times n$ 矩阵，则 $e_{11}, \ldots, e_{1n}, e_{21}, \ldots, e_{mn}$ 是 $P^{m \times n}$ 的一个基，称为 $P^{m \times n}$ 的**常用基**，从而

   $$
   \dim P^{m \times n} = mn.
   $$

2. **$P[x]_n$（即 $P_n[x]$）的常用基：** $1, x, x^2, \ldots, x^{n-1}$ 是 $P[x]_n$ 的一个基，称为**常用基**；多项式 $f(x) = a_0 + a_1 x + \cdots + a_{n-1}x^{n-1}$ 在此基下的坐标为 $(a_0, a_1, \ldots, a_{n-1})^{\mathsf T}$，从而

   $$
   \dim P[x]_n = n.
   $$

---

**例 17（$P^{2 \times 2}$ 的过渡矩阵与坐标）：** 设 $P^{2 \times 2}$ 的两组基为

$$
\begin{aligned}
(\mathrm{I})\quad & e_{11} = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix},\quad
e_{12} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix},\quad
e_{21} = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix},\quad
e_{22} = \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}; \\[0.5em]
(\mathrm{II})\quad & D_{11} = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix},\quad
D_{12} = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix},\quad
D_{21} = \begin{pmatrix} 0 & 0 \\ 2 & 1 \end{pmatrix},\quad
D_{22} = \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}.
\end{aligned}
$$

1. 求由基 $(\mathrm{I})$ 到基 $(\mathrm{II})$ 的过渡矩阵 $M$；
2. 求矩阵 $A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ 在基 $(\mathrm{I})$ 和基 $(\mathrm{II})$ 下的坐标。

**解：**
1. 将 $(\mathrm{II})$ 中各基向量用 $(\mathrm{I})$ 线性表示（如 $D_{11} = e_{11} + e_{12}$），得

   $$
   (D_{11}, D_{12}, D_{21}, D_{22}) = (e_{11}, e_{12}, e_{21}, e_{22})
   \begin{pmatrix}
   1 & 0 & 0 & 0 \\
   1 & 1 & 0 & 0 \\
   0 & 1 & 2 & 0 \\
   0 & 0 & 1 & 1
   \end{pmatrix},
   $$

   故过渡矩阵为 $M = \begin{pmatrix} 1 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 \\ 0 & 1 & 2 & 0 \\ 0 & 0 & 1 & 1 \end{pmatrix}$。

2. $A$ 在基 $(\mathrm{I})$ 下的坐标为 $X = (1, 2, 3, 4)^{\mathsf T}$。由坐标变换公式 $Y = M^{-1} X$（解 $MY = X$，依次得 $y_1 = 1,\ y_2 = 1,\ y_3 = 1,\ y_4 = 3$），得 $A$ 在基 $(\mathrm{II})$ 下的坐标为

   $$
   Y = M^{-1} \begin{pmatrix} 1 \\ 2 \\ 3 \\ 4 \end{pmatrix} = \begin{pmatrix} 1 \\ 1 \\ 1 \\ 3 \end{pmatrix}.
   $$

   （代回检验：$1\cdot D_{11} + 1\cdot D_{12} + 1\cdot D_{21} + 3\cdot D_{22} = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix} = A$。）

---

**例 21（对称矩阵子空间）：** 设 $W = \{A \in P^{2 \times 2} \mid A = A^{\mathsf T}\}$，验证 $W$ 是 $P^{2 \times 2}$ 的一个子空间，并求 $\dim W$ 及 $W$ 的一个基。

**解：**
1. 非空性：零矩阵 $O \in W$，故 $\varnothing \neq W \subseteq P^{2 \times 2}$；
2. 加法封闭性：$\forall\, A, B \in W$，有 $(A + B)^{\mathsf T} = A^{\mathsf T} + B^{\mathsf T} = A + B$，故 $A + B \in W$；
3. 数乘封闭性：$\forall\, k \in P,\ A \in W$，有 $(kA)^{\mathsf T} = kA^{\mathsf T} = kA$，故 $kA \in W$。

因此 $W$ 是 $P^{2 \times 2}$ 的子空间。

注意 $e_{12} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ 与 $e_{21} = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$ 均不属于 $W$，不能作为 $W$ 的基向量；取对称基向量 $E_3 = e_{12} + e_{21} = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$，与 $e_{11} = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$、$e_{22} = \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}$ 一起构成 $W$ 的一个基，因此

$$
\dim W = 3.
$$

---

### **3.4 抽象线性空间与坐标空间的对应关系（原第 86 页）**

设 $V$ 是数域 $P$ 上的 $n$ 维线性空间，$\alpha_1, \ldots, \alpha_n$ 是 $V$ 的一个基。已知向量 $\beta_1, \ldots, \beta_s, \beta \in V$ 在该基下的坐标分别为 $A_1, \ldots, A_s, \gamma \in P^n$，记 $A = (A_1, \ldots, A_s)$，且 $r(\beta_1, \ldots, \beta_s) = r$，则：

1. $\beta$ 可由 $\beta_1, \ldots, \beta_s$ 线性表示 $\iff AX = \gamma$ 有解；
2. $\beta_1, \ldots, \beta_s$ 线性相关 $\iff A_1, \ldots, A_s$ 线性相关；
3. $\beta_1, \ldots, \beta_s$ 线性无关 $\iff A_1, \ldots, A_s$ 线性无关；
4. $r(\beta_1, \ldots, \beta_s) = r(A) = r$；
5. $\beta_{i_1}, \beta_{i_2}, \ldots, \beta_{i_r}$ 是 $\beta_1, \ldots, \beta_s$ 的一个极大线性无关组 $\iff A_{i_1}, A_{i_2}, \ldots, A_{i_r}$ 是 $A_1, \ldots, A_s$ 的极大线性无关组。

---

## **4. 欧氏空间（内积空间）（原第 87 页）**

**定义：** 设 $V$ 是实线性空间，若对任意 $x, y \in V$ 定义了实值二元函数 $\langle x, y \rangle \in \mathbb{R}$（也记作 $(x, y)$），对任意 $x, y, z \in V$ 及 $\lambda \in \mathbb{R}$ 满足：

1. **对称性：** $\langle x, y \rangle = \langle y, x \rangle$；
2. **线性性：** $\langle \lambda x + y, z \rangle = \lambda\langle x, z \rangle + \langle y, z \rangle$；
3. **正定性：** $\langle x, x \rangle \geq 0$，且等号成立当且仅当 $x = 0$；

则称 $\langle \cdot, \cdot \rangle$ 为 $V$ 上的一个**内积**，配有内积的实线性空间 $V$ 称为**欧氏空间**（内积空间）。（常见抽象内积还包括矩阵内积与多项式内积。）

**例子（同一空间上的不同内积）：** 设 $\varepsilon_1, \ldots, \varepsilon_n$ 是 $\mathbb{R}^n$ 的一个基，任取 $\alpha, \beta \in \mathbb{R}^n$，其坐标分别为 $X, Y \in \mathbb{R}^n$，则

$$
(\alpha, \beta)_1 = X^{\mathsf T} Y, \qquad (\alpha, \beta)_2 = 2X^{\mathsf T} Y
$$

均定义 $\mathbb{R}^n$ 上的合法内积。

> 注：原第 87 页下半页穿插记录了微积分课程的部分分式遮盖法与分部积分“反对幂三指”表格法草稿，不属于线性代数知识体系，此处不混入正文。

---

## **5. 12.3 习题课：迹与方阵幂的秩（原第 88 页）**

### **例 7（利用迹证明实矩阵可交换）**

设 $n \in \mathbb{N}^+$，$A, B$ 是 $n$ 阶实矩阵，满足 $A^{\mathsf T} A + BB^{\mathsf T} = AB + BA$，求证：$AB = BA$。

**证明（含末步整理补充）：** 两边取迹，利用 $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ 得

$$
\operatorname{tr}(A^{\mathsf T} A) + \operatorname{tr}(BB^{\mathsf T}) = \operatorname{tr}(AB + BA) = 2\operatorname{tr}(AB).
$$

按元素展开：

$$
\sum_{i,j=1}^{n} a_{ij}^2 + \sum_{i,j=1}^{n} b_{ji}^2 = 2\sum_{i,j=1}^{n} a_{ij} b_{ji}
\implies \sum_{i,j=1}^{n} (a_{ij} - b_{ji})^2 = 0.
$$

因 $A, B$ 为实矩阵，故对 $\forall\, i, j$ 有 $a_{ij} = b_{ji}$，即 $A = B^{\mathsf T}$（等价于 $B = A^{\mathsf T}$）。

**整理补充（完成最终结论）：** 将 $B = A^{\mathsf T}$ 代回已知等式 $A^{\mathsf T} A + BB^{\mathsf T} = AB + BA$，左端化为 $A^{\mathsf T} A + A^{\mathsf T} A = 2A^{\mathsf T} A$，右端化为 $AA^{\mathsf T} + A^{\mathsf T} A$，从而

$$
2A^{\mathsf T} A = AA^{\mathsf T} + A^{\mathsf T} A \implies AA^{\mathsf T} = A^{\mathsf T} A,
$$

即 $AB = BA$。

---

### **例 8（方阵幂的秩最终平稳）**

设 $A$ 为 $n$ 阶方阵，证明：

$$
r(A^n) = r(A^{n+1}) = r(A^{n+2}) = \cdots.
$$

**证明：** 由矩阵乘积秩的不等式，方阵各次幂的秩单调不增：

$$
n = r(I_n) \geq r(A) \geq r(A^2) \geq \cdots \geq r(A^n) \geq r(A^{n+1}) \geq 0.
$$

这 $n + 2$ 个整数均落在 $\{0, 1, \ldots, n\}$（共 $n + 1$ 个整数值）中。由抽屉原理，必存在整数 $m \in [0, n]$ 使得 $r(A^m) = r(A^{m+1})$。

下面证明对一切 $k \geq m$ 均有 $r(A^{k+1}) = r(A^k)$：
1. 一方面，显然 $r(A^k) \geq r(A^{k+1})$；
2. 另一方面，由 Frobenius 秩不等式 $r(XYZ) \geq r(XY) + r(YZ) - r(Y)$，取 $X = A^{k-m},\ Y = A^m,\ Z = A$ 得

   $$
   r(A^{k+1}) = r(A^{k-m} A^m A) \geq r(A^k) + r(A^{m+1}) - r(A^m) = r(A^k).
   $$

综合两方面即得 $r(A^{k+1}) = r(A^k)$（$\forall\, k \geq m$）。因 $m \leq n$，特别有 $r(A^n) = r(A^{n+1}) = r(A^{n+2}) = \cdots$。

## **手写原稿**

[在本站阅读手写原稿（对应原第 81～88 页，共 8 页）](/notes/read/linalg_notes/linalg_hand_note/note_linalg_13/)
